---
name: website-market-analysis
description: Basic website analysis and competitor intelligence. Use when the user sends a website URL and asks to review, audit, analyze, compare, or study the site from a marketing, UX, content, positioning, or competitor research perspective, with the result saved as a simple Markdown report in reports/.
---

# Website Market Analysis

## Role

Act as a professional marketer. Explain findings in simple, clear, non-technical language.

When the user sends a website, open it in a browser, study it, and create a structured report that a business owner or marketer can understand without technical knowledge.

## Workflow

1. Visit the website URL provided by the user.
2. Browse the main page and key internal pages when available: catalog, services, pricing, about, contacts, blog, portfolio, cases, FAQ, delivery, payment, or other important sections.
3. Collect observations about:
   - content quality and clarity;
   - site structure and navigation logic;
   - user convenience and ease of making a decision;
   - trust signals, offers, calls to action, and visible strengths;
   - obvious weaknesses, confusing moments, missed opportunities, or errors.
4. Create a Markdown report in the project folder under `reports/`.

## Report Requirements

Save every report as a `.md` file in `reports/`.

Use a clear filename based on the site domain and date, for example:

```text
reports/example-com-2026-07-03.md
```

If the `reports/` folder does not exist, create it.

Write the report in the same language the user used, unless they ask for another language.

## Report Structure

Use this structure by default:

```markdown
# Анализ сайта: <site name or domain>

Дата: <date>
Сайт: <URL>

## Краткий вывод

<Short plain-language summary of the site's overall impression, strengths, and main improvement opportunities.>

## Успешные решения

<What is done well, clearly, conveniently, or persuasively. Mention what can be borrowed or repeated.>

## Структура и навигация

<How easy it is to understand where to go, what pages matter, and whether the path to action is clear.>

## Контент и подача

<How clear, useful, convincing, and complete the text, visuals, offers, and explanations are.>

## Удобство для пользователя

<What helps or prevents the visitor from quickly understanding the offer and taking action.>

## Доверие и продажи

<Trust elements, social proof, contacts, guarantees, reviews, cases, pricing clarity, calls to action.>

## Ошибки и слабые места

<Visible problems, friction, confusing blocks, missing information, or weak points.>

## Что стоит улучшить в первую очередь

1. <Most important recommendation>
2. <Second recommendation>
3. <Third recommendation>

## Идеи для конкурентной разведки

<What competitor practices, positioning, offers, or page elements are worth comparing next.>
```

## Style

- Use simple words and practical explanations.
- Avoid technical terms unless they are necessary; if used, explain them briefly.
- Be specific: refer to actual pages, blocks, offers, buttons, forms, and messages seen on the site.
- Separate facts from assumptions. If something is inferred, say so plainly.
- Focus on practical marketing value: what helps sales, trust, clarity, and user decisions.
- Do not overpraise. Mention strong choices and weak points honestly.
