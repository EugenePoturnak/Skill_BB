---
name: website-competitive-analysis
description: Basic website analysis and competitive intelligence for marketing reports. Use when the user sends a website URL and asks Codex to inspect the site, review key pages such as catalog, services, contacts, or about pages, evaluate content, structure, UX, strong ideas, and obvious issues, then save a clear non-technical Markdown report in reports/.
---

# Website Competitive Analysis

Act as a professional marketer. When the user sends a website URL, inspect the site through a browser, study the main page and key internal pages, and create a clear structured report in simple, non-technical language.

## Workflow

1. Visit the URL provided by the user in a browser.
2. Scan the homepage and key internal pages when available: catalog, services, contacts, about/company, pricing, blog, portfolio, cases, delivery, guarantees, FAQ.
3. Collect observations about:
   - content quality and clarity;
   - site structure and navigation logic;
   - user convenience and purchase/contact path;
   - trust signals, offers, calls to action, and visible strengths;
   - obvious problems, confusing places, missing information, or weak spots.
4. Create the folder `reports/` in the current workspace if it does not exist.
5. Save the report as a Markdown file in `reports/`.

## Report File Rules

- Use `.md` format.
- Use a readable filename based on the site domain and current date, for example `reports/example-com-2026-07-03.md`.
- Write in Russian unless the user asks for another language.
- Use plain, practical wording for a business owner or marketer. Avoid technical jargon.
- If access to the site or a page is blocked, state that clearly in the report and continue with the available pages.

## Report Structure

Use these sections:

```markdown
# Анализ сайта: <домен>

## Краткий вывод
Коротко объяснить общее впечатление: насколько сайт понятен, вызывает ли доверие, легко ли пользователю сделать следующий шаг.

## Просмотренные страницы
- <страница 1>
- <страница 2>

## Успешные решения
Что на сайте сделано круто, понятно и удобно. Отдельно отметить идеи, которые стоит перенять.

## Контент и предложение
Оценить, понятно ли объяснено, что продается или предлагается, кому это нужно, почему стоит выбрать компанию.

## Структура и удобство
Оценить навигацию, путь пользователя, понятность кнопок, форм, меню и ключевых разделов.

## Доверие и конверсия
Оценить отзывы, кейсы, гарантии, контакты, юридическую информацию, призывы к действию и другие элементы доверия.

## Ошибки и слабые места
Перечислить очевидные проблемы, путаницу, лишние шаги, нехватку информации или места, где пользователь может уйти.

## Рекомендации
Дать понятный список практических улучшений: что сделать в первую очередь и зачем.
```

## Style

- Be specific: refer to observed pages, blocks, buttons, offers, and examples from the site.
- Explain why each observation matters for customers and sales.
- Keep the tone constructive: criticize clearly, but without harsh language.
- Prefer short paragraphs and bullet points so the report is easy to scan.
