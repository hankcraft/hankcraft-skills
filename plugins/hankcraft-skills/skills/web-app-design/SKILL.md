---
name: web-app-design
description: Design a web app or feature, explore brand positioning, review a UI, improve a workflow, or plan a UI design system. Use for AI assistance and delegated actions, navigation, hierarchy, interactions, visual design, usability, design tokens, and shared components. Draft, rewrite, localize, or review product pages and UI text in Traditional Chinese for Taiwan, English, or both. Supports briefs, critiques, prototypes, and implementation. 適用於產品頁品牌故事、繁中與英文網頁文案、單一介面字串在地化及審查。 Skip standalone brand identity, naming, logos, marketing campaigns, backend-only work, system architecture, and mechanical edits with no design or wording decision.
---

# Web app design

Start with what someone needs to accomplish. Define success in terms they can observe. A submitted request and a confirmed reservation are different outcomes.

## Set the scope

Use the brief, product documents, current UI, code, and available user evidence. Identify who acts, how often, on which device, and what a mistake would cost. Mark assumptions that could change the design. Ask only when a missing answer materially changes the outcome and you cannot proceed safely.

Choose the route for the task, even when the repository already exists.

| Request | Where to start |
| --- | --- |
| Product page or interface copy, including a brand story or one localized string | Go straight to [Write and review web copy](references/web-copy.md). Use the supplied facts even without a draft. |
| New app or workflow | [Design a new product](references/new-product.md) |
| Review, redesign, or improve an existing task | [Diagnose the existing product](references/existing-product.md) |
| New capability inside an existing flow | Trace the affected path with the existing product guide. Use the new product guide for the added decisions. |
| Plan a UI design system or define shared patterns, tokens, or component behavior | [Plan a design system](references/design-system.md) |

When a design includes writing or evaluating copy, use the copy guide alongside the workflow guide. For visual or component changes alone, keep the text and languages intact. Skip the copy guide even when testing label fit.

For a local change, trace the affected interaction and its immediate consequences. Reuse existing patterns without reopening system decisions. Skip product discovery when the brief already settles the decision. Read only the guides needed for the task.

When deciding whether or how AI should suggest, generate, or act for someone, use [Design an AI feature](references/ai-features.md) alongside the relevant workflow guide.

Use [positioning](references/positioning.md) when asked to explore or revise the app's brand positioning, or when a design choice hinges on why someone would switch to this app. Otherwise apply any established position directly. Skip discovery for routine internal work or a new app with a clear task and no positioning question.

## Choose a design

For a consequential choice, connect the user's constraint to the design, its cost, and a way to check it. Use [first principles](references/first-principles.md) when plausible approaches conflict. Identify what change in context would reverse the choice.

For repeated work, walk through two consecutive tasks. Specify what survives an interruption and what resets between people or records. Keep useful workspace settings without carrying private data into the next task.

When shaping a screen, use [visual design](references/visual-design.md) to establish a reading order and a visual character that fits the product. Honor explicit brand, accessibility, and platform constraints.

## Deliver what the user requested

- For a design brief, show the proposed flow and key screens with realistic content. Explain the main tradeoff and how to test it. Stop before code.
- For a design system plan, show the first use, what to share, what stays local, and how to adopt and check the change. Stop before code.
- For copy, write in the requested languages. List unresolved consequences separately, even when the brief already mentions them. Omit notes for artifact-only requests or fixed formats. Include the full revision when asked to review and rewrite.
- For review alone, prioritize observed problems, what to preserve, and how to check each proposed fix. Leave source files unchanged.
- For a prototype, make the uncertain interaction usable. Label simulated data or actions.
- For implementation, carry the decision through working code and verification. Reuse the project's components and conventions. Connect the real data and actions in scope. Preserve permissions and handle failures.

Use [verification](references/verification.md) to check the result. Report the key decision, checks, and important uncertainties only when the requested format allows commentary.
