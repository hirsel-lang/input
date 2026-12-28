# hirsel.ai/input

Pure Hirsel input mapping, state tracking, tick-stamped action buffering, deterministic capture/replay, headless provider, and settings serialization built on top of `hirsel.ai/gfx_core` physical events.

## Modules

- `state`: `InputState` tracking held, pressed, and released keys and mouse buttons, cursor position, saturating per-tick mouse and wheel deltas, text input, resize/close notices, and focus-loss reset.
- `action`: Generic `ActionMap[A]` supporting key, mouse, axis (`DigitalPair`, `MouseDeltaX`, `MouseDeltaY`, `WheelX`, `WheelY`), chord, hold, tap, rebind, exclusive rebind, sensitivity/invert/deadzone tuning, and per-tick `ActionFrame[A]` evaluation with `ActionTracker`.
- `buffer`: Fixed-capacity tick-stamped `InputBuffer[A]` with FIFO eviction, bounded-window single consumption, pruning, and rollback truncation.
- `replay`: Deterministic `Capture`, `Recorder`, bounded binary wire encode/decode, `Replayer` with rollback `seek`, and `HeadlessProvider`.
- `session`: `InputSession[A]` coordinating `InputState`, `ActionTracker`, and `InputBuffer[A]` with `Checkpoint[A]` / `rollback`.
- `settings`: Versioned `InputSettings` and `NamedBinding` JSON serialization plus generic `export_bindings` / `import_bindings`.

## Scope

`hirsel.ai/input` is purely data-driven (`authority: []`). Actions are generic over any `A: key + plain` type with no game-specific policies.

## Testing

```bash
hirsel test --frozen
```
