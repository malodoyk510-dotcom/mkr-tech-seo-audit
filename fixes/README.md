# Fix Kit для https://mkr-tech.ru/ — Чеклист внедрения и статусы решений

Все файлы в этой папке опираются исключительно на проверенные первичные факты, собранные с живого сайта `https://mkr-tech.ru/` (29.12.2026) и обновлены **30.12.2026** с учётом подтверждённых решений владельца.

---

## Состав Fix Kit (готов к внедрению)

1. `01-robots-txt.txt` — исправленный `/robots.txt` по RFC 9309 (оставлены открытыми ВСЕ ИИ-боты, включая training, с защитой `/wp-admin/`, `/?s=`, `/feed/` и `/*.ZTK$`; добавлен `Claude-SearchBot`) + фикс 3 ссылок в `/llms.txt`.
2. `02-schema-jsonld-fixes.jsonld` — расширенный `Organization` + `Person` (Никита Мокрецов) + `WebSite` (`SearchAction`), чистый `WebPage` для `/mk-m7/` до релиза + готовый `Product` (`InStock`) на день релиза, фикс `TechArticle` на `/kak-polzovatsya-multimetrom/`, блок автора `Person` для 10 статей блога и обогащение `Offer`.
3. `03-homepage-seo-block.md` — готовый текстово-табличный блок ниже первого экрана главной (добавляет MKR Drive, ~340 слов, `H2`/`H3`, сравнительную таблицу и перелинковку на гиды).
4. `04-titles-and-descriptions.csv` — 18 оптимизированных пар `Title` (≤60 симв.) и `Description` (114–127 симв., ≤920px, без обрывов `…`).
5. `05-openresty-nginx-config.conf` — конфиг OpenResty/Nginx для `.ZTK`/`.apk`, CSP Report-Only, безопасный HSTS (пока без `includeSubDomains`), COOP, Brotli, HTTP/2 и кэширования + команда проверки PHP CVE.
6. `06-wordpress-a11y-cwv-fixes.md` — правки плагинов WordPress: чат-инпут `mkr-chat-input`, иконка MAX без `href`, кнопка cookies, пустой `src=""`, 51 `alt`, 223 `width/height`, 34 `<video>`, оптимизация 516 КБ HTML и 4 734 DOM на инструкции + HTML-блок автора Никиты Мокрецова под статьями.

---

## Статус решений владельца (обновлено 30.12.2026)

### Подтверждено владельцем (уже применено в Fix Kit):
1. **Мультиметр `MKR MK-M7` — ожидание релиза:** до выхода карточек на WB/Ozon на `/mk-m7/` ставится чистый `WebPage` (блок `2a` — снимает ошибку GSC); в день старта продаж активируется `Product` с `InStock` и реальной ценой/ссылкой (блок `2b`).
2. **ИИ training-боты (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`) — оставляем открытыми:** в `01-robots-txt.txt` все ИИ-боты разрешены на `/`, но с обязательным повторением всех `Disallow` (`/wp-admin/`, `/?s=`, `/feed/`, `/*.ZTK$`) по RFC 9309.
3. **Авторство в 10 статьях блога — подтверждено:** публикуем имя основателя и инженера **Никиты Мокрецова** (`Person` JSON-LD в `02-schema-jsonld-fixes.jsonld` + видимый HTML-блок в `06-wordpress-a11y-cwv-fixes.md`).

### Остаётся уточнить позже (TO CONFIRM):
4. **Поддомены `*.mkr-tech.ru` (владелец сообщит позже):** в `05-openresty-nginx-config.conf` сейчас активирован безопасный `Strict-Transport-Security: max-age=31536000` (без `includeSubDomains`); после подтверждения поддоменов можно раскомментировать `includeSubDomains`. Также при деплое выполнить `php -v` по SSH (CVE-2026-109618 / CVE-2026-109619).
5. **Иконка мессенджера MAX в шапке (29/29 страниц):** временно убрать пустой `<a aria-label="MAX">` без `href` до запуска ссылки или вставить готовую ссылку.

---

## Команды проверки после внедрения

```bash
# 1. Проверить, что .ZTK отдаётся как бинарный файл с noindex:
curl -sI https://mkr-tech.ru/wp-content/plugins/mkr-profi-landing/assets/firmware/MKR-MK-O2-FW-V1.6.12.ZTK

# 2. Проверить заголовки безопасности, Brotli и кэш:
curl -sI -H "Accept-Encoding: br, gzip" https://mkr-tech.ru/

# 3. Проверить robots.txt и отсутствие .ZTK в обходе SEOmator:
seomator audit https://mkr-tech.ru --crawl -m 50 --format llm
```
