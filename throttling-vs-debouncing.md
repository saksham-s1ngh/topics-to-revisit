# Throttle vs Debounce

## The idea in one line each

- **Throttle:** lock, run, unlock later. Runs at most once per `delay` while events keep coming.
- **Debounce:** cancel, restart, run only if nothing interrupts. Runs once, after events have stopped for `delay`.

Analogy: a receptionist stands between the browser (courier) and your handler (manager).

- Throttle receptionist: delivers the first package immediately, then puts up a "do not disturb" sign for `delay` ms and turns everything else away.
- Debounce receptionist: delivers nothing at first. Every new package restarts a countdown, and only when the courier stays away for the full `delay` does she deliver the latest package, once.

## Same shape, different rule

```javascript
// THROTTLE: lock, run, unlock later
function throttle(func, delay) {
  let throttleTimeout = null;
  return function (...args) {
    if (!throttleTimeout) {
      // gate: only when unlocked
      func.apply(this, args); // run NOW
      throttleTimeout = setTimeout(() => {
        throttleTimeout = null; // the timer's job: unlock
      }, delay);
    } // otherwise the event is ignored
  };
}

// DEBOUNCE: cancel, restart, run only if nothing interrupts
function debounce(func, delay) {
  let debounceTimer = null;
  return function (...args) {
    clearTimeout(debounceTimer); // cancel the old countdown
    debounceTimer = setTimeout(() => {
      func.apply(this, args); // the timer's job: run LATER
    }, delay);
  };
}
```

Key contrast: in throttle the timer only unlocks the gate and is never cancelled. In debounce the timer runs `func` and is cancelled on every event.

Why a regular function is returned, with an arrow inside `setTimeout`: when the browser calls a regular function as a listener, `this` is the element. The arrow inside inherits that same `this`, so `func.apply(this, args)` passes the element along.

## See it run

Works in the browser console or Node. Fires six fake events 150ms apart, then goes quiet.

```javascript
const start = Date.now();
const report = (label) => (n) =>
  console.log(`${label} ran for event ${n} at ${Date.now() - start}ms`);

const throttled = throttle(report("throttle"), 500);
const debounced = debounce(report("debounce"), 500);

for (let i = 1; i <= 6; i++) {
  setTimeout(
    () => {
      throttled(i);
      debounced(i);
    },
    (i - 1) * 150,
  );
}
```

Expected output (roughly, times a few ms off):

```
throttle ran for event 1 at 0ms
throttle ran for event 5 at 600ms
debounce ran for event 6 at 1250ms
```

## Comparison

|                          | Throttle                      | Debounce                        |
| ------------------------ | ----------------------------- | ------------------------------- |
| Runs on the first event? | Yes, immediately              | No, only after the quiet period |
| During a burst           | Runs at most once per `delay` | Never runs                      |
| When the burst ends      | The last event may be dropped | Always handles the last event   |
| Which `args` it uses     | The event that got through    | The most recent event           |
| Timer's job              | Unlock the gate               | Run `func`                      |
| Timer cancelled?         | Never                         | On every event                  |

## Wiring

```javascript
window.addEventListener("resize", throttle(handleResize, 500));
// updates while the user is still dragging

document
  .getElementById("name-input")
  .addEventListener("input", debounce(handleInput, 500));
// acts once the user stops typing
```

Rule of thumb: throttle if you want updates during the activity, debounce if you only need the final result.

## Gotchas

- `setTimeout` does not pause your code. It schedules the callback and moves on, so anything after it runs immediately.
- In debounce, `clearTimeout` must run before `debounceTimer` is overwritten. Clearing after `setTimeout` cancels the timer you just created.
- Use `func.apply(this, args)`. The first argument of `apply` is `this`, and the second is an array of arguments. With `...args`, `args` is already an array, so do not wrap it as `[args]`.
- The browser passes the event as the first argument. The wrapper must forward it, either by declaring `...args` or by using `arguments` in a regular function. Forgetting to forward means the handler receives `undefined`.
- An arrow function uses the `this` of the scope it was written in. If the returned function is an arrow, `this` comes from `throttle` or `debounce`, not the element.

## `arguments` vs rest parameters

- In a regular function, every argument the caller passes is available in the built-in `arguments` object, even if no parameters are declared.
- In the throttle bug, the event was never "lost on the way in". It was available all along. The bug was that `func.apply(this)` forwarded nothing.
- Fix with either `func.apply(this, args)` using `...args` (preferred), or `func.apply(this, arguments)` in a regular function.
- Arrow functions have no `arguments` of their own. They use the enclosing function's, so inside a returned arrow, `arguments` would be `debounce`'s `(func, delay)`, not the event. Use `...args` instead.
- `args` (rest) is a real array. `arguments` is only array-like. `apply` accepts both.
