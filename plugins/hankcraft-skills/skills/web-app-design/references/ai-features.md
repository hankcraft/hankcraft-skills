# Design an AI feature

## Find the step worth delegating

Identify where people spend effort or make mistakes. Compare doing that step by hand, applying a fixed rule, and using AI. Include the time to wait, check, and correct the result.

Keep a rule when it reliably handles the task. For example, route tickets by product code when the code determines the team. When customers describe a problem in their own words, AI could suggest a team for review.

## Help people express intent

Start with the selected text, record, or object. Show which context the model will use and let people exclude irrelevant or sensitive material. Limit that context to data the person can access for this task.

Offer controls for known choices, such as tone or date range. Use examples or conversation when the goal needs exploration. Ask a follow-up when the answer changes the result or the scope of an action.

Match the output to the next decision. Put extracted values beside the source, highlight changes in place, or rank a few alternatives by criteria people can change.

## Make mistakes easy to catch and correct

Treat generated work as a draft. Let people compare versions, edit or dismiss a suggestion, and regenerate just the selected part. Preserve the original and any edits made while waiting.

For factual claims, show the supporting passage or record when available. Mark missing or conflicting evidence. Distinguish an inference from a verified value. A model's explanation alone cannot verify a claim. Use confidence scores only when calibrated for the task.

## Set limits on action

Let people ignore a suggestion or undo a reversible edit. Before a consequential action, show the exact targets, proposed changes, and consequences. Require explicit authorization for that scope. If the scope or approved content changes, renew authorization.

For example, accepting a draft keeps it in the editor. Only **Send** delivers it to the recipients shown with the final text.

For an agent, show the proposed plan, permissions, current step, and what comes next. Let people pause, redirect, or stop pending work. Identify what already took effect and which outcomes still need confirmation. Check unknown outcomes before retrying. Resume only unfinished, authorized work.

## Keep the task usable while waiting

Stream a draft when partial content helps. Otherwise show actual progress or let people return to a background task. Mark incomplete results and announce meaningful status changes without reading every token aloud.

Let people stop waiting and finish by hand. If generation fails, preserve usable work and explain what to change before retrying. Keep late responses tied to the original record and revision.
