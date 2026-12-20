# Plan a UI design system

## Find a pilot

For an existing product, group examples by what people do. Check screens, design files, tokens, and component usage for differences in names, appearance, and behavior. Distinguish intentional differences from drift. Start with a frequent task where inconsistent rules cause confusion or mistakes.

For a new product, try one or two important workflows with realistic content. Keep a solution local until another use needs the same decision.

## Decide what to share

Separate functional patterns, such as how someone selects a time, from perceptual patterns, such as type, spacing, color, motion, and tone. Agree on names that describe the purpose in both design and code.

For example, a musician and a receptionist need the same distinction between a selected slot and a confirmed booking. Share the state names and feedback rules. The musician can choose from a short list while the receptionist scans a dense schedule.

## Map tokens to intent

Reuse the project's token names and sources. An option token such as `blue.600` holds a value. A semantic token such as `action.primary.background` selects an option for a purpose. Let components use the semantic token and change its mapping by theme or brand.

Add a component token such as `button.primary.background` only when the button must vary independently of other primary actions. If several platforms share the decision, keep one platform-neutral definition and derive each platform's values from it.

## Define a component contract

Describe when to use the component, its parts, inputs, variants, and styles. Match the names and defaults in design and code. Give each part one job. Compose optional content through slots or child elements when combinations would require many switches.

Specify what people see and can do in each relevant state, including hover, focus, pressed, disabled, loading, and error. Define keyboard behavior, accessible names, and how the component announces changes. Identify which decisions belong to the surrounding workflow.

## Plan adoption

Share a pattern within a team when its uses agree on the contract. Promote it to the core system when other products demonstrate the same need. Identify who maintains the pattern, who reviews changes, which rules are fixed, and what teams can adapt.

For a shared release, identify affected consumers and pilot the migration with one of them. Follow the project's versioning policy. If teams upgrade independently and lack a policy, propose semantic versioning for the public contract. Document replacements before retiring old behavior. Track adoption against eligible uses and investigate remaining exceptions before expanding the rollout.
