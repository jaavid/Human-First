# Perceivable — UI, visual hierarchy, slides

## Audit and composition

- Identify primary task, primary information, supporting information and occasional detail. Give each a proportionate position, size, weight and contrast.
- Inventory nested cards, panels, headings, badges, toolbars, decorative icons, separators and repeated labels. Remove or merge containers that do not establish a meaningful relationship or interaction boundary.
- Group related information by proximity and consistent alignment. Separate unrelated tasks. Use whitespace to communicate structure, not waste screen area.
- Match density to the audience and workflow. Expert operational dashboards often benefit from compact aligned rows, shared axes and visible controls; consumer flows may need more space. Do not solve clutter with tiny text or excessive scrolling.
- Prefer existing design tokens, typography, components and interaction patterns. Avoid indiscriminate gradients, shadows, pill badges, cards within cards, hero banners and decorative icons. These are allowed when they convey a useful purpose or fit the design brief.
- Keep primary controls discoverable. Avoid hover-only essential actions, hidden actions without indicators, or low-contrast labels. Keep destructive and irreversible actions distinct and confirm when risk warrants it.
- Ensure state is explicit: loading, empty, error, disabled, stale, permission denied, success, and partial success when applicable. Distinguish disabled actions from unavailable data; do not invent state.
- Use progressive disclosure for secondary detail: details, drill-down, tabs or expansion when discoverable and appropriate. Never hide time-critical information.
- For slides, make each slide serve a clear purpose; give charts and text space proportional to meaning. Use speaker notes or appendix for supporting detail only when available to the audience.

## Accessibility and responsiveness

Test the relevant viewport(s), zoom, long content, keyboard navigation, focus visibility, semantic controls, meaningful labels, text contrast and non-color encodings. Where accessibility standards apply, follow the project's required version and test criteria. Use real RTL layout for Persian/Arabic rather than right-aligning everything; direction-isolate numbers, code and URLs where needed. Decorative icons should not create repeated screen-reader announcements.

## Verification

Inspect actual rendering if available. Compare first glance, scroll distance, task steps, number of duplicate representations and visible primary actions before/after where measurable. Test the primary path and a realistic error/recovery path. Record untested device sizes or states explicitly; a screenshot alone cannot verify keyboard or interaction behavior.

## Distill, clarify, critique, verify

First remove UI elements without a distinct task or information role; then clarify labels and reduce competing visual emphasis. Make controls recognizable without requiring users to remember hidden conventions. Review actual rendered layout and states before optional polish; compare screenshots at relevant viewport sizes when possible. Reuse existing components. Do not create a new aesthetic, dependency or design system as a side effect of a scoped cleanup.

## Task-level review and stop

Check the end-to-end task, not isolated component polish. Prioritize whether a representative user can locate information, make a decision, perform the action, recognize its result and recover. Measure unnecessary interactions or scrolling only against a meaningful baseline. Preserve useful feedback and control visibility; do not trade a dense interface for more clicks. A cosmetic preference is not a reason to reopen an accepted task.
