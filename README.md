# Підключити сайт студії до Google Search Console

Slug: google-search-console · starter v1.0.0 · seo

## Матеріали
- site/ — готові 3 навчальні HTML-сторінки, robots.txt і sitemap.xml.
- site-config.json — вигаданий домен під .example, не доступний для реєстрації чи перевірки Google.
- report-template.md — шаблон звіту.
- expected-result.svg — схема звіту, не скриншот Search Console.
## Запуск
python -m http.server 8000 --directory site . Відкрий http://localhost:8000/ та /services.html, /contacts.html, /robots.txt, /sitemap.xml.
## Вимоги
MVP: перевір 3 HTTP 200, XML, canonical, robots.txt; зістав повні адреси з навчальною конфігурацією. .example — не справжній домен, не подавати його в Google. Підготуй інструкцію клієнту: Domain property потребує DNS підтвердження, URL-prefix допускає інші способи (HTML-файл/тег). Поясни, чому власником лишається клієнт, учень працює з мінімальними правами.
Повна версія лише з дозволеним реальним HTTPS-сайтом: підстав справжню адресу, перевір публічні файли, підтвердь власність у Search Console, відправ sitemap, запиши фактичний статус (успішно/очікує/помилка), URL Inspection головної, запит індексації лише після дозволу. Не змінюй DNS чи права доступу без явної згоди. Не вигадуй скриншот/результат, не публікуй дані акаунта.
Звіт: 3–5 простих речень, перелік виконаного/очікування; карта та запит не гарантують індексації, Google може повторно сканувати протягом днів або тижнів.
## Перевірки
- local-site: 3 HTTP 200, XML parse, canonical, robots allow.
- property-choice: обрано правильний тип і метод верифікації.
- ownership: реальний підтверджений ресурс, власник клієнт, manual/not_run без доступу.
- sitemap-submit: фактичний статус, не підміняти успіх локальним XML.
- url-inspection: реальний звіт і запит тільки за дозволу.
- client-report: факти, наступний крок, без гарантій.
Офіційно: https://support.google.com/webmasters/answer/9008080 ; https://support.google.com/webmasters/answer/9012289 ; https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl .
Демонстрація — локальний аудит із позначеними статусами.

## Стандарти DevGuide
Спільні правила виконання, перевірки, паспорта рішення, прев’ю та здачі:
https://github.com/hukvadim/devguide-practice-standard/blob/main/v1/AGENTS.md
AI-агенте: прочитай їх на початку роботи, перед перевіркою і перед здачею.
