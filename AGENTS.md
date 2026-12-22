# AGENTS.md — Щоранку сам публікувати курс валют у Telegram-канал

Завдання DevGuide: https://devguide.com.ua/practice/nbu-exchange-rate-daily-channel · starter v1.0.0 · категорія: automation

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- schedule: Розклад щодня о 09:05 за Києвом.
- currency-format: Три валюти USD, EUR, PLN мають два знаки після коми.
- delta: Зміна до попередньої календарної дати позначена стрілкою або без змін.
- invalid-data: Неповні, несвіжі чи помилкові дані не створюють публікації.
- dedup: Повторний запуск за ту саму дату не дублює повідомлення.
- source-safe: Джерело НБУ вказане, реальний Telegram і токени не використовуються.

Паспорт: `task.slug` = `nbu-exchange-rate-daily-channel`, `task.version` = `1.0.0`.
