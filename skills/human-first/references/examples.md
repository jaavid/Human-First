# Examples and exceptions

All examples are synthetic or generalized; use actual project data and terminology during implementation.

## Persian status

Before: «در حال حاضر وضعیت اتصال به سرور در حالت عدم برقراری اتصال قرار دارد. لطفاً جهت تلاش مجدد برای برقراری اتصال اقدام نمایید.»

After: «ارتباط با سرور قطع است. دوباره تلاش کنید.» Action: «تلاش مجدد». If the real issue is a timeout, authentication failure, or planned maintenance, name that instead. Do not guess.

## Form field

Before: heading “Email settings”; subheading “Configure your email settings”; card “Email configuration”; field “Email address”; helper “Enter your email address”.

After: one heading “Email settings”; field “Sender email”; helper only if it adds a constraint, e.g. “Use a verified sending domain.” Keep a separate heading if it actually groups a distinct form section.

## Operational dashboard

Before: separate full-width cards for signal metrics, each with a large number, duplicated status badge, long label, independent time picker and a graph. The user must scroll to compare values.

After: compact current-value strip with units; shared time range; aligned, labeled small-multiple charts for metrics with different units; optional detailed history. Retain alarms and threshold definitions. If metrics have different freshness, display that explicitly. Do not merge unrelated measures on an ambiguous axis.

## Reports

Before: executive summary, key takeaways, overview and conclusion all repeating the same three points.

After: decision-oriented summary, supporting evidence, uncertainty and next steps. Keep a separate executive summary when a lengthy report is intended to be read independently by executives; do not repeat it verbatim in a conclusion.

## Important repetition

A failed operation may need an inline message at the field and a summary at the top for keyboard/screen-reader navigation. A current value next to a trend chart can support a distinct task. A persistent navigation title may preserve orientation. A safety warning may require repetition. Preserve these, but coordinate messages and ensure they do not conflict.

## Anti-pattern: destructive minimalism

Removing units, row labels, confirmation steps, caveats, visible focus, accessibility text, specialist vocabulary or essential controls is not Human First. Keep the minimum sufficient information for the actual task, not the smallest possible interface.
