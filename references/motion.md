# Fluid motion without regressions

Use CSS for basic states. Use springs when continuity and retargeting materially improve an interaction. Reuse existing tooling; do not add a library solely for a small button effect.

CalcInst's restrained press uses critical damping, natural angular frequency 24 radians/second and scale 1 to .975. These are tuning references, not mandatory values.

For a critically damped spring with constant target during a frame:

```text
y = position - target
b = velocity + omega * y
decay = exp(-omega * dt)
newPosition = target + (y + b * dt) * decay
newVelocity = (velocity - omega * b * dt) * decay
```

Use seconds for dt. Retarget from current position and velocity. Stop when both are near rest and snap exactly to the target; do not run idle frames.

- Start visual feedback on pointer down while preserving normal click activation. Do not prevent navigation or form behavior to animate.
- Reset on release, cancellation, lost capture and blur. Respect native keyboard semantics.
- Clean up listeners and frames on teardown. Reset on visibility changes rather than integrating long background intervals blindly.
- Respond to changed preferences while mounted; reduced motion stops the spring and gives a stable state.
- Compose hover translation and press scale deliberately; avoid competing transform writers.
- Never block input or delay actions until animation ends.

Do not invent draggable UI for decoration. For existing gestures, track the pointer and transfer measured release velocity. Underdamped bounce is appropriate only when it explains gesture momentum.

Exercise rapid/repeated presses, cancellation, keyboard activation, blur, preference changes and different refresh rates. Check unchanged actions, no stuck pressed state and no frames after settling. Do not describe a fixed easing curve as a stateful spring.
