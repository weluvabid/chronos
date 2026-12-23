# Chronos

A browser-based time coordination engine. Runs 100,000 timers inside a dedicated Web Worker.
It displays a limited, scrollable view of the timers using Canvas 2D.

No timer interval or counter state needs to be tracked. Just track when the timer was started and calculate the
elapsed time using a single monotonic clock.

[Try the live demo](https://weluvabid.github.io/chronos/)

## How it works

Timers are tracked using timestamps. All timers store a `startedAt` value using
a `Float64Array`. The elapsed time is calculated using `now - startedAt`. The 100,000 timers never tick or update.

**Monotonic clock.** The worker uses `performance.timeOrigin +
performance.now()` to get a timestamp based on a monotonic clock. The
performance clock keeps returned timestamps from moving backwards by clamping
them to the last observed value. The manual clock rejects attempts to move
backwards and is used for deterministic testing and simulations.

Timers are stored in a compact registry. Timers use numeric handles indexing a dynamic typed array; all active timers are tracked, and invalid handles or clock values fail explicitly.

Deadlines are stored in an indexed binary min-heap using typed arrays. Adding
and removing items is O(log n), and getting the next deadline is O(1). Deadlines
can be cancelled using an ID. The worker sets a timeout for the next deadline
and clears any due events in batches.

The worker manages the engine, timers, simulation, and scheduler. Uses a versioned request/response protocol to validate messages and explicitly reject invalid or unsupported requests.

The UI only requests the slice of timers currently in view. The
worker returns a slice of the `Float64Array` and transfers the buffer.

Canvas 2D is used to draw only visible rows plus some overscan. This gives the
scrollable matrix a logical height without creating 100,000 DOM elements.
Rendering is handled using `requestAnimationFrame`.

The workload is deterministic. Seeds a generator to create the 100,000 timers. The workload names and status indicators are static labels based on
the timer handle. They are not indicative of the state of the service.

## Benchmark

Run the engine benchmark locally:

```bash
pnpm benchmark
```
