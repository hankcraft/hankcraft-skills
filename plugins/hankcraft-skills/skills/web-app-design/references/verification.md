# Check the task

Choose checks that could disprove the design decision. For a brief or a static review, walk through the available material and specify what still needs a working prototype or participants.

## Test a working interface

Use a safe test account or local data. Avoid live transactions, notifications, and destructive changes. Run the project's relevant checks and exercise the interface in a browser when available.

1. Begin where the user enters. Perform the core task through a visible result. Check the underlying change when the UI promises persistence.
2. Trigger the most consequential failure or interruption. Check what survives, what the user can do next, and whether retry can create duplicates.
3. Inspect the rendered hierarchy with realistic data. Try relevant extremes such as empty results, many rows, long translated text, or delayed responses.
4. Check the affected layout at narrow and wide widths and with zoom. Look for clipped controls, lost context, and actions hidden behind fixed elements.
5. Complete the affected interaction by keyboard. Check visible focus, accessible names, error announcements, and focus after dismissal. Test touch or reduced motion when the design depends on gestures or animation.

For an existing workflow, repeat the baseline and check an adjacent path that shares the change. When implementing a fix, add a focused regression test where the project supports one. Rerun the affected checks.

## Check copy against the task

When wording is in scope, follow the [web copy checks](web-copy.md) in each requested language. Before clicking, predict the effect from the label. Compare it with the product rule, the observed change, and the receipt or final message. A mismatch can survive translation into both languages.

Record which screens, languages, and widths you inspected. If you only have strings, report what the words imply. Treat possible clipping or lost context as risks until you see the layout.

## Check positioning

Check the promise from both sides. For a proposal, describe how to run each check.

- **Behavior.** For each action, name the observable result and how to verify it. For a privacy promise, inspect network requests and stored data with a test record. Check both actions that transfer data and those that should keep it local, including cancellation.
- **Perception.** Before anyone acts, ask target users to explain what they expect, who the app is for and what sets it apart. Ask the decision maker what they would choose over their current approach and why. Task completion alone cannot establish preference.

## Check AI features

Try different valid answers to the same request, a plausible error, and missing evidence. A meeting summary might turn a proposed deadline into a commitment. Check whether people can verify and correct that claim.

Regenerate one part while editing another. Check that the new result preserves manual edits. Try short, long, malformed, and interrupted results. Switch records before a late response arrives. Check that neither the response nor its context enters the next task.

For consequential actions, verify that generating or editing a draft has no external effect. Stop a batch midway. Confirm that only authorized items changed and that resuming cannot repeat a completed action.

When the prompt or context changes, replay the same examples and record the versions used. Compare task completion with the unassisted path, including review time, missed errors, and recovery after failure.

## Check shared decisions

Try the shared rule in the pilot and a second workflow when available. Check what must stay consistent and what each task needs to vary. If only one use exists, state what a second use would need to confirm.

Verify that token changes reach the intended roles and leave others unchanged. Check contrast for affected color pairs in each supported theme. For a shared component, compare the design contract with the rendered defaults, states, and keyboard behavior in each use.

## Report evidence

Describe the task, conditions, and observed outcome. If a browser, account, or dataset was unavailable, state what you inspected and which behavior remains unverified.

Separate direct observations from predictions. A filter that survives navigation is observable. Faster completion or lower anxiety requires evidence from people performing the task. Name the smallest follow-up test for any important unresolved assumption.
