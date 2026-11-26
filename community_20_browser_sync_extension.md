# browser_sync_extension

*Community 20 | 2 files | cohesion 1.00*

## Definition

This community groups 2 file(s) rooted at `browser_sync_extension` with dominant language js (cohesion 1.00). Central symbols: `TaskScheduler`, `_TaskInfo`, `__init__`, `_cancel_internal`, `_run_once_wrapper`, `_run_stdlib_loop`, `_schedule_recurring_stdlib`, `_wrapper`. Core file: [`core/scheduler.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py) (17 symbols). Documented purpose: Centralized task scheduler for the LazyOwn framework.  Uses ``apscheduler`` when available, falling back to a stdlib implementation built on ``sched.scheduler``.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js) | js | infrastructure | 7 | no |
| [`core/scheduler.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py) | py | infrastructure | 17 | yes |

## Key Symbols

- `config` (function, [`browser_sync_extension/background.js:8`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js#L8))
- `domainAllowed` (function, [`browser_sync_extension/background.js:18`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js#L18))
- `highEntropyHints` (function, [`browser_sync_extension/background.js:30`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js#L30))
- `sanitizeHeader` (function, [`browser_sync_extension/background.js:64`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js#L64))
- `collectProfile` (function, [`browser_sync_extension/background.js:68`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js#L68))
- `syncNow` (function, [`browser_sync_extension/background.js:94`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js#L94))
- `armAlarm` (function, [`browser_sync_extension/background.js:123`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js#L123))
- `_TaskInfo` (class, [`core/scheduler.py:41`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L41)) `class _TaskInfo`
- `TaskScheduler` (class, [`core/scheduler.py:50`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L50)) `class TaskScheduler` - Thread-safe scheduler for recurring and one-shot tasks.
- `__init__` (method, [`core/scheduler.py:61`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L61)) `def __init__(self)`
- `instance` (method, [`core/scheduler.py:73`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L73)) `def instance(cls)` - Return the singleton ``TaskScheduler`` instance.
- `start` (method, [`core/scheduler.py:81`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L81)) `def start(self)` - Start the scheduler background thread.
- `stop` (method, [`core/scheduler.py:100`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L100)) `def stop(self)` - Stop the scheduler and cancel all pending tasks.
- `schedule_task` (method, [`core/scheduler.py:123`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L123)) `def schedule_task(self, name, interval_seconds, func)` - Register a recurring task to run every ``interval_seconds``.
- `schedule_once` (method, [`core/scheduler.py:157`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L157)) `def schedule_once(self, name, delay_seconds, func)` - Register a one-shot task to run after ``delay_seconds``.
- `cancel_task` (method, [`core/scheduler.py:192`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L192)) `def cancel_task(self, name)` - Cancel a scheduled task by name.
- `list_tasks` (method, [`core/scheduler.py:205`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L205)) `def list_tasks(self)` - Return metadata for all registered tasks.
- `_cancel_internal` (method, [`core/scheduler.py:224`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L224)) `def _cancel_internal(self, name)` - Cancel a task without holding ``_lock``.
- `_schedule_recurring_stdlib` (method, [`core/scheduler.py:238`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L238)) `def _schedule_recurring_stdlib(self, info)` - Schedule a recurring task using ``sched.scheduler``.
- `_wrapper` (function, [`core/scheduler.py:241`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L241)) `def _wrapper()`
- `_run_once_wrapper` (method, [`core/scheduler.py:254`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L254)) `def _run_once_wrapper(self, name, func)` - Return a callable that invokes ``func`` once and removes the task.
- `_wrapper` (function, [`core/scheduler.py:257`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L257)) `def _wrapper()`
- `_run_stdlib_loop` (method, [`core/scheduler.py:268`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L268)) `def _run_stdlib_loop(self)` - Main loop for the stdlib scheduler backend.
- `get_scheduler` (function, [`core/scheduler.py:285`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py#L285)) `def get_scheduler()` - Return the singleton ``TaskScheduler`` instance.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 1
- Cross-boundary resolved imports (EXTRACTED): 0

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js))? What purpose do they serve?
- What would break if the most connected file in browser_sync_extension changed?
- Should browser_sync_extension be split, given cohesion 1.00?

## Sources

- [`browser_sync_extension/background.js`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/browser_sync_extension/background.js)
- [`core/scheduler.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/core/scheduler.py)
