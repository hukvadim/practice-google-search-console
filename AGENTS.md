# AGENTS.md — Підключити сайт студії до Google Search Console

Завдання DevGuide: https://devguide.com.ua/practice/google-search-console · starter v1.0.0 · категорія: seo

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- local-site: Локальний сайт відкривається, карта сайту й файл robots.txt відповідають сторінкам.
- property-choice: Пояснено, який тип ресурсу вибрати та як підтвердити власність.
- ownership: За дозволу власника ресурс підтверджено; без доступу статус відкритий.
- sitemap-submit: За доступу карту сайту відправлено, фактичний статус записано.
- url-inspection: Перевірено головну сторінку й за дозволу надіслано запит на індексацію.
- client-report: Звіт простими словами розрізняє перевірки, які пройдено, і ті, що ще очікують.

Паспорт: `task.slug` = `google-search-console`, `task.version` = `1.0.0`.
