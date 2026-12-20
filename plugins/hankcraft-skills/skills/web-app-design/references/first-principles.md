# Resolve design tradeoffs

Find the constraint that matters most to this task. Compare alternatives against the same outcome. Use only the rows that could change the decision.

| Constraint | Design choice | When to reconsider |
| --- | --- | --- |
| People can attend to only part of the screen at once. | Give a first-time visitor a clear next action. Defer unrelated controls. | If a decision depends on several values, keep those values visible together. |
| Switching views makes people remember what disappeared. | Align comparable values and preserve selections across steps. | If each choice changes which questions apply, reveal the next relevant question after the choice. |
| Practice changes the cost of repeated actions. | Give frequent operators stable positions, keyboard paths, or batch actions. | Keep an obvious path for occasional users. Show the affected set before a costly batch action. |
| Motor precision varies by person, device, and environment. | Use direct manipulation for spatial exploration. Offer a non-drag alternative and keyboard access. | Prefer explicit values for precision and larger targets for use in motion. |
| Feedback shapes what people believe happened. | Acknowledge input promptly. Distinguish pending, confirmed, failed, and unknown results. | If the outcome is unknown, check status before offering a retry that could duplicate the action. |
| Mistakes differ in cost and reversibility. | Let people undo cheap, reversible actions. | For an irreversible action, expose the target, scope, and consequence before commitment. |

Check who bears the cost of a default or shortcut. Automate predictable work when the user can inspect and correct the result. Preserve meaningful consent and permission boundaries.

To test a choice, change one condition. If an operator now handles a queue once a month, would the shortcut still justify hiding its label? If the answer depends on unknown behavior, state what observation would settle it.
