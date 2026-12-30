# Приоритизированный план внедрения правок (Action Plan) — https://mkr-tech.ru/

**Базовая оценка (29.12.2026):** Claude SEO Health Score **78.3 / 100** | SEOmator Full Crawl (43 URL) **89 / 100 (B)** | SEOmator Mobile **93 / 100 (A)**  
**Целевой ориентир после фаз 1–3 (речек 28.01.2027):** Health Score **93–96 / 100** | SEOmator Crawl **96+ / 100 (A)**  
**Все готовые конфиги и тексты лежат в папке:** `fixes/`

---

## Матрица: Быстрые победы (Quick Wins, 1–2 дня) vs Стратегические вложения

| Задача | Тип | Приоритет | Поверхность | Сложность | Что разблокирует / Зависимости | Как проверить (Verify / Falsify) | Опережающий индикатор (Leading Indicator) |
|---|---|---|---|---|---|---|---|
| 1. Заголовки OpenResty для 11 прошивок `.ZTK` (+ `.apk`) | Quick Win | **Критично** | Hosting/DNS | Низкая (15 мин) | Снимает 33 критических ошибки SEOmator, экономит ~8 МБ краул-бюджета | `curl -sI ...ZTK` → `application/octet-stream` + `X-Robots-Tag: noindex`; SEOmator краулит 32 HTML вместо 43 | Исчезновение `.ZTK` из отчётов обхода и логов Googlebot/YandexBot |
| 2. Починить `robots.txt` по RFC 9309 + 3 ссылки в `llms.txt` + `<link rel="llms">` | Quick Win | **Критично** | Hosting/DNS | Низкая (15 мин) | Закрывает утечку `/wp-admin/`, `/?s=`, `/feed/` для 9 ИИ-ботов, добавляет `Claude-SearchBot` | Парсер `robots.txt` для `GPTBot`/`ClaudeBot` блокирует `/wp-admin/`; `agentic_check.py` = 0 warn | 0 обращений AI-ботов к `/wp-admin/` и `/?s=` в access.log |
| 3. Починить Schema на `/mk-m7/` (чистый `WebPage` до релиза → `Product InStock` в день старта) и `TechArticle` на `/kak-polzovatsya-multimetrom/` + автор `Person` (Никита Мокрецов) | Quick Win | **Критично** | Codebase/CMS | Низкая (30 мин) | Устраняет ошибки Google Rich Results и конфликт дат `lastmod`/`dateModified` (подтверждено владельцем 30.12.2026) | Google Rich Results Test = 0 ошибок; SEOmator `schema-product` = 0 fail | Статус «Валидно» в отчёте «Товары» и «Статьи» GSC |
| 4. Устранить 3 сквозных бага на 29/29 стр. (`mkr-chat-input`, `MAX` без `href`, `href="#"`, `<img src="">`) | Quick Win | **Критично** | Codebase/CMS | Низкая (1 час) | Закрывает `a11y-form-labels` и `links-invalid` сразу на всех 29 страницах | SEOmator `a11y-form-labels = 0`, `links-invalid = 0`, `content-broken-html = 0` | 0 ошибок валидации HTML на шаблонах |
| 5. Добавить SEO/GEO-блок на главную (~340 слов, H2/H3, таблица) + вывести MKR Drive | Quick Win | **Критично** | Codebase/CMS | Низкая (2–4 ч) | Закрывает `content-word-count`, `geo-content-structure`, `h1_visible` и разрыв с MKR Drive | SEOmator `content-word-count >= 300`, `geo-content-structure = 4/4`, `h1_visible = true` | Рост показов главной по брендовым и категорийным запросам (вкл. MKR Drive) |
| 6. Обновить 18 пар Title/Description + перелинковать 7 статей блога | Quick Win | **Высокий** | Codebase/CMS | Низкая (2 ч) | Убирает обрезку Title до 121 симв. и обрыв «…» в 4 статьях; передаёт вес на тесты с Fluke и гид выбора | SEOmator `content-title-pixel-width = 0`, `content-description-pixel-width = 0`; ≥4 входящих ссылки на статью | Рост CTR сниппетов и трафика статей блога через 2–4 недели |
| 7. OpenResty: CSP Report-Only → Enforcing, COOP, HSTS, Brotli, HTTP/2, `Cache-Control` + `php -v` | Quick Win | **Высокий** | Hosting/DNS | Средняя (1–2 ч) | Закрывает `security-csp-xss`, ускоряет отдачу HTML/CSS/JS на 15–25% (ждёт проверку поддоменов) | `transport_check.py` = 0 findings; `Content-Encoding: br`; `php -v` пропатчен | Снижение TTFB/FCP и 0 CSP-нарушений в консоли браузера |
| 8. Оптимизация `/kak-polzovatsya-multimetrom/` (516 КБ / 4 734 DOM) + вынос 23.4 КБ inline CSS | Strategic | **Высокий** | Codebase/CMS | Средняя (1–2 дн) | Уменьшает HTML в 3.5× и DOM в 4×, ускоряет мобильный INP и парсинг на слабых смартфонах | HTML < 200 КБ, DOM < 1 500 узлов; SEOmator `htmlval-size-limit = pass` | Улучшение INP и глубины просмотра на странице инструкции |
| 9. Медиа и LCP: `preload="none"` + `poster` + субтитры на 34 видео, 51 `alt`, 223 `width/height`, `og:image` 1200×630 | Strategic | **Средний** | Codebase/CMS | Средняя (2–3 дн) | Убирает 5 прерванных MP4-запросов на `/fwd-1/`, ускоряет холодный desktop LCP с 3.50s до <1.8s | Playwright desktop cold LCP ≤ 1.8s, 0 failed MP4 reqs, `a11y-video-captions = 0` | Рост вовлечённости видео и CTR превью в Telegram/VK |
| 10. Категорийный GEO/SEO прорыв: 2 сравнительных гайда + авторство `Person` + внешние обзоры (iXBT, Habr, Drive2) | Strategic | **Средний** | Off-site/Editorial | Высокая (3–6 нед) | Единственный путь пробить 0/2 в небрендовых ИИ- и поисковых подборках «лучший диспоузер / мультиметр» | Речек 6-запросного GEO-теста: появление MKR в ≥1 из 2 категорийных запросов | Упоминания и цитирование в сторонних обзорах и рост небрендового органического трафика |

---

## Пошаговый график внедрения

### Фаза 1 — Дни 1–2 (Критичные быстрые победы, максимальный эффект)
1. Применить блок `.ZTK` / `.apk` из `fixes/05-openresty-nginx-config.conf` и перезагрузить OpenResty.
2. Залить исправленный `fixes/01-robots-txt.txt` в `/robots.txt`, поправить 3 строки в `/llms.txt` и добавить `<link rel="llms">` в `wp_head`.
3. Внедрить JSON-LD правки из `fixes/02-schema-jsonld-fixes.jsonld` (`/mk-m7/` после подтверждения цены, `/kak-polzovatsya-multimetrom/`, главная `Organization` + `WebSite`).
4. Исправить 4 сквозных HTML/a11y бага в плагинах (`mkr-chat-input` `<label>`, убрать пустой `<a> MAX`, `<button>` для cookies, убрать пустой `<img src="">` на `mk-m4..m7`).

### Фаза 2 — Дни 3–7 (Главная, мета-теги, перелинковка, безопасность)
5. Сверстать и опубликовать ниже первого экрана главной блок из `fixes/03-homepage-seo-block.md` и вывести карточку/ссылку MKR Drive в главный экран + сделать H1 видимым.
6. Загрузить 18 оптимизированных пар Title/Description из `fixes/04-titles-and-descriptions.csv`.
7. Проставить перекрёстные ссылки на 7 статей блога со страниц товаров (`/fwd-1/`, `/fwd-2/`, `/izmelchiteli/`, `/mk-m4/`, `/mk-m5/`, `/mk-m6/`, `/profi/`).
8. Включить в OpenResty `CSP Report-Only` (через 3–7 дней без ошибок консоли перевести в `Content-Security-Policy`), `COOP`, `Brotli`, `HTTP/2`, `Cache-Control`, проверить поддомены перед `HSTS includeSubDomains` и выполнить `php -v`.

### Фаза 3 — Недели 2–3 (Производительность, DOM и медиа)
9. Перевести неактивные вкладки тренажёров на `/kak-polzovatsya-multimetrom/` на ленивое монтирование (HTML 516.5 КБ → ~140 КБ, DOM 4 734 → ~1 200), вынести 23.4 КБ общего inline CSS в кэшируемый файл и 75.8 КБ SVG на `/o-kompanii/` во внешний файл.
10. Перевести hero-LCP на `<img fetchpriority="high">` или `<link rel="preload">`, поставить `preload="none"` + `poster` на 17 видео, добавить WebVTT-субтитры, заполнить 51 `alt`, проставить 223 `width/height` и пересобрать `og:image` в `1200×630`.

### Фаза 4 — Недели 3–6 и контрольный речек (28.01.2027)
11. Добавить именных авторов (`Person`) в 10 статей блога, структурировать `/kontakty/` подзаголовками H2 и добавить `ItemList` на `/katalog/`, `/izmelchiteli/`, `/profi/`.
12. Опубликовать 2 сравнительных гайда (диспоузеры против Bone Crusher/Bort/Omoikiri; True RMS мультиметры против UNI-T/Habotest/КВТ) и запустить внешние инженерные обзоры (iXBT, Habr, Drive2, YouTube).
13. Подключить GSC, Яндекс.Вебмастер и IndexNow (для контроля реального полевого CrUX INP) и 28.01.2027 выполнить повторный аудит `seomator compare mkr-tech.ru` + 6-запросный GEO-речек.
