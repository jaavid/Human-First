# Contributing / مشارکت

Human First is deliberately small. Contributions should solve a demonstrated problem rather than add process for its own sake.

## What to contribute

- A reproducible case where an agent drifts from its task, repeats unsuccessful fixes, stops prematurely, or produces unreadable output.
- A focused rule or example that improves an existing evaluation without causing regressions.
- A translation, accessibility correction, source correction or better benchmark.
- A paired evaluation with and without Human First, including unsuccessful runs.

## Submit a change

1. Open an issue or link the relevant existing issue. State the actual problem and expected outcome.
2. Fork and create a branch. Make the smallest useful change; load specialist references only when needed.
3. Explain why existing rules are insufficient, what changed, and how you checked it. Update both the English and Persian guides if installation or user-facing behavior changes.
4. Add or update a relevant [evaluation case](skills/human-first/evals/cases.md). Report PASS, FAIL, NOT VERIFIED or N/A with evidence. Do not present an unexecuted test as a pass.
5. Submit a pull request. Preserve upstream attribution and applicable license notices. By contributing original material you agree to its distribution under the repository's MIT license; do not submit material you cannot license.

For paired tests, use equivalent starting snapshots, model/settings, tool permissions and acceptance checks. Report outcome, failed attempts, investigation rounds, changes, tokens/tool calls when available, and usability evidence. Avoid cherry-picking. Do not share confidential data, tokens, private logs, or internal project details. Use sanitized fixtures.

We welcome feedback in English or Persian. Be constructive and specific. No new runtime or dependency is required to contribute Markdown.

---

## راهنمای مشارکت به فارسی

مسئله واقعی و نتیجه مورد انتظار را شرح دهید. ابتدا بررسی کنید قاعده موجود کافی است یا نه؛ سپس کوچک‌ترین تغییر مؤثر را پیشنهاد کنید. برای اصلاحات رفتاری، یک سناریوی ارزیابی قابل‌بازتولید اضافه کنید و نتیجه آزمون را صادقانه گزارش دهید. آزمون اجرا‌نشده، آزمون موفق نیست.

از طریق Issue یا Pull Request مشارکت کنید. نمونه‌ها را بدون اطلاعات محرمانه و کلیدهای دسترسی منتشر کنید. در تغییراتی که روی نصب یا رفتار اسکیل اثر دارند، هر دو راهنمای فارسی و انگلیسی را به‌روز کنید. نام و مجوز منابع اصلی را حفظ کنید؛ محتوایی را که اجازه انتشار آن را ندارید وارد پروژه نکنید. مشارکت در محتوای اصلی با مجوز MIT انجام می‌شود.
