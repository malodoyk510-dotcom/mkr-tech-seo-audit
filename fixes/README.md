# Fix Kit для https://mkr-tech.ru/ — Чеклист внедрения и пункты «TO CONFIRM»

Все файлы в этой папке опираются исключительно на проверенные первичные факты, собранные с живого сайта `https://mkr-tech.ru/` (29.12.2026: полный обход SEOmator 43 URL, мобильный SEOmator, анализ всех 29/29 страниц из `wp-sitemap.xml`, живые замеры Playwright Chromium на 5 шаблонах desktop/mobile, проверка HTTP-заголовков, TLS, `robots.txt`, `llms.txt` и 6-запросный GEO-тест).

---

## Состав Fix Kit

1. `01-robots-txt.txt` — исправленный `/robots.txt` по RFC 9309 (повторены `Disallow` в группах ИИ-ботов, добавлен `Claude-SearchBot`, закрыты `.ZTK`) + фикс 3 ссылок в `/llms.txt`.
2. `02-schema-jsonld-fixes.jsonld` — расширенный `Organization` + `WebSite` (`SearchAction`), исправление критических ошибок `Product` на `/mk-m7/` и `TechArticle` на `/kak-polzovatsya-multimetrom/`, обогащение `Offer`.
3. `03-homepage-seo-block.md` — готовый текстово-табличный блок ниже первого экрана главной (добавляет MKR Drive, ~340 слов, `H2`/`H3`, сравнительную таблицу и перелинковку на гиды).
4. `04-titles-and-descriptions.csv` — 18 оптимизированных пар `Title` (≤60 симв.) и `Description` (114–127 симв., ≤920px, без обрывов `…`).
5. `05-openresty-nginx-config.conf` — конфиг OpenResty/Nginx для `.ZTK`/`.apk`, CSP Report-Only, HSTS, COOP, Brotli, HTTP/2 и кэширования + команда проверки PHP CVE.
6. `06-wordpress-a11y-cwv-fixes.md` — правки плагинов WordPress: чат-инпут `mkr-chat-input`, иконка MAX без `href`, кнопка cookies, пустой `src=""`, 51 `alt`, 223 `width/height`, 34 `<video>`, оптимизация 516 КБ HTML и 4 734 DOM на странице инструкции.

---

## Пункты «TO CONFIRM» (подтвердить у владельца перед деплоем)

Ниже перечислены 5 решений, которые нельзя принимать «вслепую» без подтверждения владельца:

1. **Цена и статус предзаказа `MKR MK-M7` в `Product` JSON-LD (`02-schema-jsonld-fixes.jsonld`):**
   Сейчас в `02-schema-jsonld-fixes.jsonld` стоит плейсхолдер `TO_CONFIRM_PRICE_RUB` со статусом `PreOrder`. Подтвердите ориентировочную цену в рублях (или дождитесь выхода карточек на WB/Ozon и сразу поставьте `InStock` + реальную цену и ссылку).
2. **Политика обучения ИИ (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended` в `01-robots-txt.txt`):**
   В текущем `robots.txt` от 22.07.2026 осознанно разрешены и поисковые ИИ-боты, и training-боты, чтобы защищаться от карточек-клонов на маркетплейсах. Подтвердите, оставляем ли разрешение для training-ботов или оставляем открытыми только search/user-ботов (`OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`).
3. **Поддомены `*.mkr-tech.ru` перед включением `HSTS includeSubDomains` (`05-openresty-nginx-config.conf`):**
   Перед добавлением `includeSubDomains` убедитесь, что на домене нет технических/тестовых поддоменов, работающих только по HTTP.
4. **Статус мессенджера MAX и авторство статей блога:**
   - Есть ли уже готовая публичная ссылка на канал/поддержку в MAX? Если нет — временно скрыть пустой `<a aria-label="MAX">` на всех 29 страницах.
   - Готов ли основатель (Никита Мокрецов) или главный инженер публиковаться как именной автор `Person` в 10 статьях блога (сильный буст E-E-A-T и цитируемости)?
5. **Версия PHP на сервере OpenResty:**
   Выполните `php -v` по SSH и подтвердите, что PHP обновлён до пропатченных веток (`8.5.12+` / `8.4.27+` / `8.3.36+` / `8.2.35+`) в рамках advisory по CVE-2026-109618 / CVE-2026-109619.

---

## Команды проверки после внедрения

```bash
# 1. Проверить, что .ZTK отдаётся как бинарный файл с noindex (а не без Content-Type):
curl -sI https://mkr-tech.ru/wp-content/plugins/mkr-profi-landing/assets/firmware/MKR-MK-O2-FW-V1.6.12.ZTK

# 2. Проверить заголовки безопасности, Brotli и кэш:
curl -sI -H "Accept-Encoding: br, gzip" https://mkr-tech.ru/

# 3. Проверить robots.txt и отсутствие .ZTK в обходе SEOmator:
seomator audit https://mkr-tech.ru --crawl -m 50 --format llm
```
