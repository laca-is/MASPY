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

# More Detailed Changes:

## Behavior
| Area | Before | Now |
|---|---|---|
| `add` / `rm` / `test` | `instant=False`: the plan triggered by the change was queued for a later cycle | `instant=True`: when the agent is running, that plan runs immediately inside the plan that called it. Pass `instant=False` for the old behavior. |
| Action returns `False` | The value was returned to the plan, which kept running | Raises `ActionFailed`. The plan stops, the triggering Goal is removed and a `failure` event fires. |
| `drop_intention()` | Removed only queued intentions | Also stops running ones: `async def` plans at their next `await`, plain plans at their next agent call (`add`, `send`, `wait`, …) |
| `ask(..., wait_reply=False)` | Blocked the sender for up to 2 s | Returns immediately. The answer arrives later as a normal message. |
| `send` | Sent through a thread pool, so messages could arrive out of order | Delivered on the sender's thread, in the order they were sent |
| `agent.belief_list` / `goal_list` / `env.percept_list` | Plain lists you could edit | Read-only properties that return a new copy each time. Use `add` / `rm` / `create` / `delete` instead. |

## Fixes
- **`wait(event=...)`** now resumes when the event you passed happens. Before, it effectively waited on the plan's own trigger event. Two copies of the same plan running at once also no longer clash.
- **`askOneReply` / `askAllReply`:** every request now has its own reply signal. Before, one shared signal meant any reply woke every agent waiting on an ask.
- **Mail:** messages that arrived while the mailbox was being read could be lost. When more than 8 messages are waiting, the agent now reads up to 256 per cycle instead of one.
- **Channels:** disconnecting an agent from a channel never actually removed it. It does now, and `Channel.rm_agents()` is public.
- **Reasoning cycle:** with several events or intentions queued, the agent handled one and then could sit idle for up to 1 s. It now continues straight to the next one, and retries pending events every 50 ms.
- **`Belief.change()` / `Goal.change()`:** `Goal.change()` used to create a Belief. Both now log the change, and print it when `show_exec` is on.
- **Shutdown:** `Admin().stop_system()` is safe to call more than once. `pandas` is only imported when the system stops.

## Async plans
```python
@pl(gain, Goal("patrol"))
async def patrol(self, src):
    while True:
        self.move()
        await self.wait_async(timeout=1)   # pauses only this plan, without holding a thread
```

## Continuous reinforcement learning
- **States:** `Percept(name, (low, high), continuous)` or a `Box`. They are encoded with tile coding.
- **Actions:** `@action(continuous, (low, high) | Box, transition)`, where the transition is `transition(env, state: dict, value) -> (next_state, reward[, terminated])`.
- **New method `actor_critic`:** learns a continuous output that isn't snapped to a grid (only for models whose single action is continuous). `qlearning` and `sarsa` still work by splitting continuous actions into a grid.
- **New `EnvModel` options:**

  | Option | Default | What it controls |
  |---|---|---|
  | `bins` | 10 | Tiles per state dimension |
  | `n_tilings` | 8 | Overlapping tilings, for better generalization |
  | `action_bins` | 5 | Grid points per continuous action dimension |
  | `terminal(state_dict)` | — | Detects terminal states while the agent runs |
  | `greedy` | `True` for continuous models | Takes the best action instead of drawing one in proportion to its value |

- **New `learn()` option:** `learning_rate_policy` (actor step size for `actor_critic`).
- **Model tools:**
  - `agent.update_learning(env_name, action, state, new_state, reward=None, terminated=None)` for online learning from real steps.
  - `model.print_policy(key=None)` and `model.update_qtable(other)`, which blends in another Q-table.
  - `model.state_step(state, action)` and `model.set_state(state)`.
- **Saving:** `actor_critic` models are saved in their own format and can only be loaded back with `actor_critic`.

## Performance
- **Plans:** all agents share one pool of plan threads that grows on demand. Before, each agent kept up to `max_intentions` threads of its own.
- **Beliefs, goals, percepts and plans:** stored in indexed structures, so adding, removing and looking them up stays fast as their number grows. Hashing is faster too.
- **Perception:** an agent skips any Environment that hasn't changed since it last looked. Changing perception filters makes it look at everything again.
- **Logging:** log records are only built when the logging level needs them.
