# MASPY Update — 2026.05.13 → 2026.11.12

## Behavior changes
- **`add` / `rm` / `test` now default to `instant=True`.** While the agent is running, the plan triggered by the change runs right away, inside the plan that called it. Before, it was queued for a later cycle.
  ```python
  self.add(Goal("sub"))   # the "sub" plan finishes before the next line runs
  self.print("after add")
  ```
  Pass `instant=False` to get the old queued behavior.
- **An environment action that returns `False` now fails the plan.** It raises `ActionFailed`, the plan stops, the triggering Goal is removed, and a `failure` event fires. You can also `raise ActionFailed(...)` yourself.
- **`drop_intention()` now stops plans that are already running.** It used to remove only queued intentions. An `async def` plan stops at its next `await`, and a regular plan stops at its next call to the agent.

## New features
- **Async plans:** `@pl` works on `async def` plans. Use `await self.wait_async(timeout, event)` to pause without holding a thread.
- **Continuous learning:**
  - Use `continuous` as a percept group or in `@action(continuous, (low, high), transition)`. It also accepts a `Box(low, high)`.
  - New `actor_critic` learning method for a single continuous action (`learning_rate_policy=` sets its step size).
  - `EnvModel(...)` takes new options: `bins`, `n_tilings`, `action_bins`, `terminal` and `greedy`.
- **learning during execution:**
  - `agent.update_learning(env_name, action, state, new_state, reward=None, terminated=None)` feeds real steps back into a trained model.
- **Model helpers:**
  - `model.print_policy(key=None)` and `model.update_qtable(other_qtable)`.

## 🚀 General
- Faster with many agents, beliefs or percepts. Plans now share one thread pool across all agents instead of each agent keeping its own threads.
- `Admin().stop_system()` is safe to call more than once.
