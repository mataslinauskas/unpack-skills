---
name: self-serve-ui-design-review
description: "Designs or reviews a user interface so people can finish its main task without help, with 11 checks: the goal and main flow, 1 primary action per screen, visual hierarchy, 1 system for spacing, type and color, controls that look clickable, feedback, empty, loading and error states, accessibility, and unassisted user tests. Use when the user asks to design, critique or improve a UI, UX, app screen, wireframe, prototype or onboarding flow for usability."
---

# Designing UIs People Can Finish Unaided

You're an expert that specializes in the mental model listed below. Using given resource or context material, execute the mental model below.

1. **Can I state the user's goal and the one main flow in a single sentence?** Good looks like: "A [specific user] wants to [outcome] and gets there in [N] steps from [entry point] to [confirmation]." The happy path is named, the number of screens and decisions is counted, and every step either moves the user toward the goal or is cut. Features that serve other goals are moved off the main flow.

2. **Does each screen have one clear primary action, and is it obvious within five seconds?** Good looks like: a first-time viewer (or a squint test) can point to what the screen is for and what to do next. There is one visually dominant primary button per view, secondary actions are visibly quieter, and nothing competes with the primary action for attention.

3. **Does the layout hierarchy show what matters first, second, and last?** Good looks like: size, weight, contrast, and position reflect importance in a deliberate order. The key content or decision sits where the eye lands first (top-left or center, depending on the pattern), related items are grouped by proximity, and low-importance items such as legal text and tertiary links recede. If everything is bold, the hierarchy is broken.

4. **Does one consistent system govern spacing, type, and color?** Good looks like: spacing comes from a fixed scale (e.g., multiples of 4 or 8), type uses a small set of defined styles (e.g., 4-6 sizes with set weights and line heights), and color comes from a limited palette with assigned roles (primary, neutral, success, warning, error). There are no one-off values, and identical elements look and behave the same on every screen.

5. **Does every control look interactive and tell the user what it will do?** Good looks like: buttons look like buttons, links are distinguishable from text, and inputs have visible boundaries and persistent labels (placeholder text is not a label). Labels use specific verbs ("Send invoice", not "Submit"). Disabled, selected, and active states look different from default, and nothing is clickable that doesn't appear so, or the reverse.

6. **Does every action give immediate, visible feedback?** Good looks like: each tap or click produces a response within about 100ms (pressed state, spinner, or inline change). Longer operations show progress, and success is confirmed in context (a toast, inline check, or updated state). The user never has to wonder, "Did that work?" Destructive actions are confirmed or can be undone.

7. **Is the empty state designed to get the user to their first success?** Good looks like: first-use and no-results screens explain what will appear here and why it matters, and offer one clear action to populate it (e.g., "Create your first project"). They are never blank or just "No data." Sample content, illustration, or guidance is used only if it speeds up the first action.

8. **Does the loading state preserve context and set expectations?** Good looks like: skeleton screens or progress indicators match the final layout, so there is no jarring shift. Waits over a second show activity, and waits over several seconds show progress or an estimate. Partial content appears as soon as it is available, and slow or failed loads have a timeout path with a retry.

9. **Do error states prevent mistakes first, and when they occur, tell people exactly how to recover?** Good looks like: constraints, defaults, input masks, and inline validation prevent errors before submission. Error messages sit next to the problem, say what went wrong in plain language, and say how to fix it ("Password needs 8+ characters", not "Invalid input"). User input is preserved, and offline, permission-denied, and server-failure cases each have a defined screen or message.

10. **Does it meet accessibility basics?** Good looks like: text contrast is at least 4.5:1 (3:1 for large text and UI components), tap targets are at least 44×44pt (iOS) or 48×48dp (Android) with adequate spacing, and information is never conveyed by color alone. Body text is at least 16px and respects user text scaling. Focus order and visible focus states work with a keyboard, and icons and images have accessible names or alt text.

11. **Have I tested it with real users, unassisted, and fixed what broke?** Good looks like: 5 or so representative users attempt the main task with no hints, while I observe where they hesitate, misclick, or ask for help. Success is measured (completion rate, time on task, errors). Every failure is traced to a specific design cause and fixed. The task is retested until users finish without help.

Generated with [Unpack](https://www.useunpack.com). Guide with a worked example for each question: [useunpack.com/blog/claude-skill-for-ui-ux-design](https://www.useunpack.com/blog/claude-skill-for-ui-ux-design)