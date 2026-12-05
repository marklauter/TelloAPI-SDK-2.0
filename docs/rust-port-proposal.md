# Rust port proposal

Rewrite the Tello SDK 2.0 core in Rust, wrap it in a thin C# layer shipped as a NuGet package, and use the existing C# simulator as the oracle that checks the port.

## Why

The 2019 C# code was a learning project, and its design shows the tools available then:

- `FlightController` (`src/Tello.Controller/FlightController.cs`) owns transport, the command queue, connection state, keep-alive, flight flags, the position estimate and event fan-out.
- Commands are an enum plus `object[] Arguments` checked against a rule table (`src/Tello/Commands/CommandRules.cs`). Response handling casts those arguments back in a large switch.
- `TelloMessenger` runs a `while (true)` spin loop over a `ConcurrentQueue`. `Messenger<T>`, `Unsubscriber` and `Gate` hand-roll what channels provide today.
- The repo has 23 projects across netcoreapp2.2, netcoreapp3.0 and netstandard 1.0, 1.5 and 2.0. Most are demos.
- Video never worked. Getting frames out of the H.264 stream through ffmpeg wrappers in C# failed, which blocked the image recognition work.

A rewrite fixes these with typed commands, a queue that completes one task per request, and a controller split into transport, state and telemetry. Rust adds a core that a CLI, Python or a video pipeline can reuse, and the `openh264` crate decodes the Tello's raw H.264 straight to RGB frames without ffmpeg.

## What carries over from the C# design

- **Serialized commands.** The Tello answers a command only after it finishes the maneuver, so commands queue and go out one at a time. Immediate commands (`rc`, `emergency`, `stop`) skip the queue.
- **Position by dead reckoning.** The Tello doesn't report position. Telling it to move 500 cm moves it roughly 500 cm, so the controller tracks an estimated position from acknowledged moves. This comes from flying the real drone, not from the SDK docs.
- **Argument ranges.** Each command validates its arguments against the SDK's limits, such as 20–500 cm for moves and 1–360 degrees for turns.
- **The simulator behind the transport.** Tests run without a drone.

## Layout

The work happens on a `rust-core` branch of this repo.

- `rust/` is a Cargo workspace:
  - `tello-core`: UDP transport, command queue, typed commands, state and the position estimate.
  - `tello-sim`: the simulator, speaking real UDP on the Tello's ports (8889 commands, 8890 state, 11111 video).
  - `tello-cli`: drives a drone or the simulator and prints telemetry.
- `dotnet/` holds the C# wrapper, its tests and the NuGet project, on .NET 10.

Out of scope: the UWP app, the SQLite repository and entity projects, `src/Tello.Simulator/DEAD_REFERENCE_CODE/`, and the console demos.

## Telemetry output

Telemetry and errors go to the standard streams as tagged lines, replacing the SQLite capture:

```
tel: 2026-12-04T18:22:03.114Z - pitch:0;roll:0;yaw:0;vgx:0;...;bat:87;...
err: 2026-12-04T18:22:05.002Z - forward 500: error Motor Stop
```

`tel:` lines go to stdout and `err:` lines to stderr, so a shell redirect splits them into files. The oracle recordings use the same format, so C# and Rust output diff line for line.

## Rust and C# interop

C# can't reference a Rust crate as a managed assembly. The crate builds as a `cdylib`, a native DLL with C-ABI exports, and C# calls it through `[LibraryImport]`, the source-generated P/Invoke in .NET 7 and later. Cysharp's `csbindgen` generates the C# declarations from the Rust source.

Only C types cross the boundary: integers, pointers, byte buffers with explicit ownership, and function pointers. Rust futures don't map onto C# tasks, so the boundary is message-based and small:

```
tello_open(config, callback) -> handle
tello_send(handle, request_id, command)
tello_close(handle)
```

Rust owns the sockets, the queue and the state. It reports everything through one callback, `(kind, request_id, bytes)`, where `kind` is a response, telemetry or an error. Commands cross as SDK text such as `forward 100`, so no second serialization format is needed. Typed commands exist on both sides.

On the C# side:

- Each `request_id` maps to a `TaskCompletionSource`, so every command returns a `Task`. A UI awaits it inside an `async void` event handler, as `src/Tello.App/MvvM/AsyncInputCommand.cs` already does, and the UI thread keeps processing input. A joystick path can discard the task with `_ =`.
- Telemetry and errors go into a `Channel<T>` exposed as `IAsyncEnumerable<T>`.
- The callback arrives on a Rust thread through an `[UnmanagedCallersOnly]` function pointer. It only completes tasks and writes to channels, and never runs user code.

## Simulator as oracle

The C# simulator (`src/Tello.Simulator/DroneSimulator.cs`) runs in-process through `IDroneMessageHandler` and `SimTransceiver`, not over UDP, so a Rust client can't talk to it directly. The oracle works in three steps:

1. A C# recording harness on `master` runs command sequences through the current simulator and controller. It writes each command, response, state change and position estimate to golden files in the tagged-line format.
2. The Rust tests replay those files against `tello-core` and `tello-sim` and diff the output.
3. Because `tello-sim` speaks UDP, the C# wrapper's tests run against it too, which tests the whole stack across the boundary.

The existing tests define the behavior to port. About 35 are relevant: `FlightConrollerTest`, `TelloEmulatorTest`, `ScriptTest`, `CommandTests`, `CommandRulesTests` and `VectorTests`. The 19 SQLite tests are dropped with the repository layer.

Two limits apply:

- The oracle covers only what the C# simulator implements. `DroneSimulator` still carries its own TODO list, and its video is a fake string.
- Real-drone behavior that the simulator doesn't model, such as how far a move actually goes, is checked against flight experience, not against the oracle.

## Packaging

The NuGet package carries the native library for each runtime under `runtimes/<rid>/native/`. CI builds the Rust crate per target (win-x64, win-arm64, linux-x64, osx-arm64) before packing.

## Costs

- **The interop layer.** Callback marshaling, buffer ownership and request correlation are code that an all-C# rewrite doesn't need.
- **The multi-platform build.** Cross-compiling and packing native libraries per runtime is the most fiddly part of CI.
- **Debugging.** A bug can sit on either side of the boundary.
- **Windows UI.** A UI stays in C# with WPF or WinUI. Rust's UI options (egui, Slint, Tauri) don't match XAML tooling.

## Alternative

An all-C# rewrite on .NET 10 gets the same design fixes: channels, typed commands, a split controller and `Task`-returning commands. It skips the interop layer and the native build. It gives up the reusable Rust core and the ffmpeg-free video path.

## Open questions

- Which runtimes does the package support?
- Does video and image recognition join the first cut, or follow once the command and telemetry core passes the oracle?
- Does the port eventually replace `master`, or live beside it?
