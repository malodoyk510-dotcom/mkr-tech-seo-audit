# Полный глубокий SEO- и GEO-аудит сайта https://mkr-tech.ru/

**Дата аудита:** 29 декабря 2026  
**Домен:** `https://mkr-tech.ru/` (российский бренд инженерной техники MKR — ИП Мокрецов Никита Вячеславович, г. Тольятти)  
**Технологический стек:** WordPress + кастомные плагины-лендинги (`mkr-router-home`, `mkr-fwd1-landing`, `mkr-m6-landing`, `mkr-drive-landing`, `mkr-m6-instrukciya`, `mkr-app-landing`, `mkr-blog-skin`), сервер OpenResty (Nginx + PHP)  
**Охват первичных замеров:**
- Многостраничный краул **SEOmator CLI** (`--crawl -m 50`): обойдено **43 URL** (29 страниц из `wp-sitemap.xml` + 3 страницы политики + **11 бинарных файлов прошивок `.ZTK`**), оценка **89/100 (Grade B)** — 12 086 pass, 1 890 warn, 547 fail.
- Отдельный HTML-краул SEOmator (`15 страниц`, `--cwv`): **90/100 (Grade A)**; мобильный замер главной (`--cwv --mobile`): **93/100 (Grade A)**.
- Полный офлайн-разбор **всех 29 из 29 страниц** из `wp-sitemap.xml` (HTML, мета-теги, заголовки, JSON-LD, 353 изображения, 34 видео, внутренние/внешние ссылки, формы).
- Живые замеры Core Web Vitals, DOM и мобильного паритета в **Playwright Chromium** на 5 ключевых шаблонах (`home`, `mk-m6`, `fwd-1`, `kak-polzovatsya-multimetrom`, `dovodchiki-dverey`) на desktop (1440×900) и mobile (390×844) + визуальная проверка скриншотов.
- Проверки **Claude SEO**: `sitemap_discovery.py --expand`, `transport_check.py`, `page_checks.py`, `content_quality.py`, `agentic_check.py`, `agent_ux_check.py`, `analyze_visual.py` и 6-запросный **GEO Search & Entity Grounding Check**.

---

## 1. Итоговая оценка здоровья сайта

**Общий взвешенный индекс Claude SEO Health Score: `78.3 / 100`** (хорошая инженерная база с точечными критическими дефектами, исправление которых быстро выведет сайт в зону `92–96 / 100`).

| Категория | Вес | Оценка | Главный вывод по первичным данным |
|---|---:|---:|---|
| Technical SEO | 22% | **76** | Чистый TLS 1.3, 301, 404, 29/29 HTTP 200; **критично:** 11 бинарных `.ZTK` без `Content-Type`/`noindex`, утечка `Disallow` в группах ИИ-ботов `robots.txt`, слабый CSP |
| Content Quality (E-E-A-T) | 23% | **82** | Сильная инженерная глубина и прозрачные реквизиты ИП/ЕАЭС; **критично:** главная — тонкий роутер (39 слов, 0 H2, нет MKR Drive), статьи без именных авторов |
| On-Page SEO | 20% | **78** | 0 дублей Title/Desc/H1 и 100% canonical; **проблема:** 28/29 Title >60 симв. (до 121), 16/29 Desc >155 (4 обрываются «…»), 7 статей с 1–2 входящими ссылками |
| Schema / Structured Data | 10% | **80** | Богатый JSON-LD на 29/29 стр.; **критично:** `Product` без `offers` на `/mk-m7/` и невалидные `Product` внутри `TechArticle.about` на `/kak-polzovatsya-multimetrom/` |
| Performance (CWV) | 10% | **74** | Быстрый TTFB (114–249 мс), CLS 0.000, 0 горизонтального скролла; **критично:** 516.5 КБ HTML и 4 734 DOM на инструкции, холодный desktop LCP 3.50s, нет Brotli/Cache-Control |
| AI Search Readiness / GEO | 10% | **83** | Сильный `/llms.txt` (11.8 КБ), Agent-UX 100/100, **4/6** цитирований бренда; **пробел:** 0/2 в небрендовых категориях + пустая структура главной |
| Images & Media | 5% | **68** | 51/353 фото без `alt`, 223/353 без `width/height`, пустой `<img src="">` на 4 карточках, 34/34 `<video>` без субтитров, квадратные `og:image` 900×900 |

---

## 2. Критические ошибки (исправить в первую очередь)

### 2.1. 11 бинарных файлов прошивок `.ZTK` индексируются как HTML-страницы
При прямом запросе `curl -sI https://mkr-tech.ru/wp-content/plugins/mkr-profi-landing/assets/firmware/MKR-MK-O2-FW-V1.6.12.ZTK` OpenResty отвечает `HTTP 200 OK` **вообще без заголовка `Content-Type`**, без `Content-Disposition: attachment` и без `X-Robots-Tag: noindex`.
- В обходе SEOmator обнаружены все **11 бинарных прошивок** (10 версий `MKR-MK-O2-FW-*.ZTK` + `MKR-MK-O1-FW-V58.ZTK`) объёмом 685 КБ – 1.20 МБ каждая (~8 МБ суммарно).
- Краулеры пытаются парсить сырые байты прошивки как HTML-документы, что породило **33 из 50 критических ошибок** обхода (`core-title-present`, `htmlval-missing-doctype`, `content-mojibake`, `content-mime-type` и др.) и просадило итоговый балл SEOmator.
- **Решение (`fixes/05-openresty-nginx-config.conf`):** добавить `location ~* \.ztk$` с `default_type application/octet-stream`, `Content-Disposition: attachment`, `X-Robots-Tag: noindex, nofollow` + закрыть `/*.ZTK$` в `robots.txt`.

### 2.2. Главная страница — сверхтонкий роутер без H2/таблиц и без направления MKR Drive
- Видимый текст на `https://mkr-tech.ru/` — всего **39–45 слов** (`content-word-count` critical, `content-text-html-ratio: 2.5%`).
- `headingLevels=[1]` — **0 подзаголовков H2/H3**, **0 списков и таблиц** (`geo-content-structure` critical: 2/4 сигналов).
- По визуальному анализу (`analyze_visual.py`), **`h1_visible: false`** на первом экране.
- В `<title>` и `<h1>` заявлены 3 направления («измельчители, мультиметры и доводчики»), но визуальный сплит-роутер содержит только 2 карточки (`Измельчители MKR ДОМ` и `Мультиметры MKR ПРОФИ`) — **MKR Drive полностью отсутствует в главном экране**.
- **Решение (`fixes/03-homepage-seo-block.md`):** добавить ниже первого экрана структурированный блок (~340 слов, `H2`/`H3`, таблицу всех 8 моделей, антиконтрафактный блок, ссылки на ключевые гиды) и вывести MKR Drive в главный роутер.

### 2.3. Критические ошибки Schema.org `Product` на `/mk-m7/` и `/kak-polzovatsya-multimetrom/`
- **`/mk-m7/`:** объект `Product` не содержит ни `offers`, ни `review`, ни `aggregateRating` — это прямая ошибка валидации Google Search Console (`schema-product` critical).
- **`/kak-polzovatsya-multimetrom/`:** внутри `TechArticle.about` вложены 4 объекта `Product` (MK-M6/M5/M4/M7) **без `image` и `offers`**, но с `aggregateRating: 4.9`, которого нет в видимом тексте страницы (`schema-rating-scope` warning). Кроме того, `dateModified: 2026-07-29` отстаёт от `wp-sitemap.xml lastmod: 2026-12-24` (`crawl-sitemap-date-drift`).
- **Решение (`fixes/02-schema-jsonld-fixes.jsonld`):** добавить `Offer` (`PreOrder` или `InStock`) на `/mk-m7/`; на странице инструкции заменить `Product` внутри `TechArticle.about` на чистые ссылки `@type: Thing`, добавить `image` и синхронизировать `dateModified`.

### 2.4. Утечка служебных путей WordPress в `robots.txt` по стандарту RFC 9309
- В текущем `/robots.txt` перечислены 9 именованных групп ИИ-ботов (`GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-User`, `PerplexityBot`, `Google-Extended`, `YandexAdditional`, `Applebot-Extended`), каждая из которых содержит **только `Allow: /`**.
- По RFC 9309, если для бота есть именованная группа, он **полностью игнорирует `User-agent: *`**. В результате всем 9 ИИ-краулерам разрешён обход `/wp-admin/`, `/wp-login.php`, `/?s=`, `/search/`, `/feed/`, `/*?replytocom=`. Кроме того, `Claude-SearchBot` не выделен явно.
- **Решение (`fixes/01-robots-txt.txt`):** повторить все служебные `Disallow` (плюс `/*.ZTK$`) внутри блока ИИ-краулеров и добавить `Claude-SearchBot`.

### 2.5. Вес HTML 516.5 КБ и 4 734 DOM-узла на `/kak-polzovatsya-multimetrom/`
- Страница инструкции отдаёт **516.5 КБ** сырого HTML (превышает лимит 500 КБ `htmlval-size-limit` и в 5 раз выше рекомендации `<100 КБ`) и **4 734 DOM-узла** (в ~6 раз выше порога 800 узлов) из-за одновременного SSR-рендера всех 4 интерактивных симуляторов мультиметров (`mi-console`: 203.5 КБ, 4 блока `mi-model` по 34–57 КБ).
- На `/mk-m6/` — **2 398 DOM-узлов** и 1.46 МБ transfer; на всех 29/29 страницах дублируется **23.4 КБ** одинакового inline `<style>` + подключаются 5–7 внешних CSS; на `/o-kompanii/` вставлено **75.8 КБ inline SVG**.
- **Решение (`fixes/06-wordpress-a11y-cwv-fixes.md`):** рендерить в SSR только активную модель (`MK-M6`) + текстовые таблицы всех 4 моделей, а DOM-симуляторы остальных 3 моделей монтировать лениво при переключении вкладки; вынести 23.4 КБ общего CSS в кэшируемый файл.

### 2.6. Слабый `Content-Security-Policy` и сквозной баг доступности формы чата
- Заголовок `CSP` (`frame-ancestors 'self'; form-action 'self'; base-uri 'self'; upgrade-insecure-requests`) не задаёт `default-src`, `script-src` и `object-src` (`security-csp-xss` critical на 43/43 URL). Также отсутствуют `COOP` и `includeSubDomains` в HSTS.
- На **29/29 страницах** `<textarea id="mkr-chat-input">` не имеет `<label>` / `aria-label` (`a11y-form-labels` critical), а в шапке стоит пустой тег `<a aria-label="MAX">` **без `href`** и `<a href="#">Настройки cookies</a>` вместо `<button type="button">`.

---

## 3. Живые замеры скорости (Playwright Chromium, 5 шаблонов)

*Примечание о честности замеров: лабораторный Playwright Chromium (без искусственного троттлинга). Полевой `INP` требует данных реальных пользователей (CrUX/RUM) и не выдумывается (`null`). На всех 5 шаблонах подтверждено **0 ошибок консоли** и **0 горизонтального скролла (`ovfX=False`)** — статическое предупреждение SEOmator `mobile-horizontal-scroll` в реальном браузере не воспроизводится.*

| Страница | Устройство | TTFB | FCP | LCP | CLS | DOM | Запросы / Вес | LCP-элемент |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `/` (Главная) | Desktop (cold) | 188 мс | **3 396 мс** | **3 504 мс** | 0.0003 | 284 | 16 / 317 КБ | `A.mkr-choice` (CSS bg) |
| `/` (Главная) | Mobile (390px) | 145 мс | 468 мс | 468 мс | 0.0000 | 284 | 15 / 210 КБ | `A.mkr-choice` (CSS bg) |
| `/mk-m6/` | Desktop / Mobile | 213 / 144 мс | 1316 / 984 мс | 1316 / 1200 мс | 0.0000 | **2 398** | 36 / **1 463 КБ** | `SPAN.m6-hero__bg` / `m6.webp` |
| `/fwd-1/` | Desktop / Mobile | 193 / 148 мс | 1044 / 1300 мс | 1044 / 1300 мс | 0.0000 | 952 | 41 / **1 135 КБ** | `SPAN.fwd1-hero__bg` (5 прерванных MP4!) |
| `/kak-polzovatsya-multimetrom/` | Desktop / Mobile | 177 / 114 мс | 868 / 956 мс | 1032 / 1048 мс | 0.0002 | **4 734** | 24 / 633 КБ | `IMG m6.webp` (HTML 516.5 КБ!) |
| `/dovodchiki-dverey/` | Desktop / Mobile | 215 / 249 мс | 800 / 968 мс | 800 / 968 мс | 0.0000 | 1 205 | 28 / 751 КБ | `SPAN.drv-hero__bg` |

**Серверные резервы ускорения:** включить `Brotli (br)`, `HTTP/2`, `Cache-Control` для статики (`immutable`) и HTML, перевести hero-фоны с CSS `background-image` на `<img fetchpriority="high">` (или `<link rel="preload">`) и поставить `preload="none"` + `poster` на 17 видео (уберёт 5 прерываемых запросов MP4 при открытии `/fwd-1/`).

---

## 4. Полный срез по всем 29 страницам Sitemap, мета-тегам, изображениям и видео

- **Индексация и Sitemap:** `wp-sitemap.xml` содержит 2 карты (`19 страниц` + `10 статей` = **29 URL**), **29/29 возвращают HTTP 200**, 0 дублей, 0 сирот. Три служебные страницы (`/privacy-policy/`, `/personal-data-consent/`, `/app-privacy/`) логично исключены из карты.
- **Мета-теги:**
  - **28 из 29 Title длиннее 60 символов** (антилидеры: `/kak-vybrat-multimetr-gid/` — **121 симв.**, `/izmelchitel-pishchevyh-othodov-neobhodimost/` — **103 симв.**, `/garantirovannyj-srok-sluzhby-10-let/` — **96 симв.**, `/izmelchiteli/` — **83 симв.**).
  - **16 из 29 Description длиннее 155 символов** (до 228 симв. на `/o-kompanii/`, 225 на `/garantiya/`, 222 на `/mk-02/`, 201 на `/mk-m6/`).
  - **4 статьи блога обрываются на полуслове («…»)** прямо внутри `<meta name="description">` (автовырезка WordPress: `Честно объясняем, к…`, `где п…`, `не лучше —…`).
- **Перелинковка блога:** 4 статьи имеют ровно **1 входящую ссылку**, ещё 2 — по **2 ссылки** (весь вес застрял в `/nash-blog/` без связей с товарными карточками).
- **Изображения (353 шт.):** **51 без `alt` (14.4%)**, **223 без `width/height` (63.2%)**, на `/mk-m4..m7/` стоит пустой лайтбокс `<img alt="" src=""/>`, 2 картинки 1-го экрана с `loading="lazy"`, `og:image` не в стандарте 1200×630 (`2.33:1` на главной, `900×900` на мультиметрах).
- **Видео (34 шт. на 6 страницах):** **34/34 без субтитров `<track>`**, 17/34 без `poster` и с `preload="metadata"`.
- **Ложные тревоги (проверено вручную):** ссылки `youtube.com/@MKR.technic` и `t.me/MKR_tg` в SEOmator не прошли локальный DNS/таймаут-чек — это ограничение локальной сети аудита; `rel="nofollow"` на 8 внутренних ссылках стоит только на прямой загрузке `.apk` (нормально); `/o-kompanii/` реально есть в шапке и футере главной (SEOmator искал англ. `/about`).

---

## 5. GEO / Готовность к ИИ-поиску (6-запросный Grounding Check)

| № | Запрос | Тип | Появился? | Цитирован `mkr-tech.ru`? | Кто цитируется и вывод |
|---|---|---|---:|---:|---|
| 1 | `"MKR" мультиметр OR измельчитель "mkr-tech"` | Brand | Да | **Да (4×)** | `mkr-tech.ru`, YouTube, Ozon, WB — полное совпадение фактов |
| 2 | `MKR измельчитель пищевых отходов FWD-1 отзывы` | Brand | Да | **Да** | `mkr-tech.ru`, Яндекс Маркет, Ozon, WB, Отзовик |
| 3 | `мультиметр MKR MK-M6 характеристики CAT III` | Use-Case | Да | **Да** | `mkr-tech.ru`, YouTube, Pikabu, Ozon, WB — цифры из `llms.txt` процитированы точно |
| 4 | `доводчики дверей автомобиля MKR Drive Audi BMW VW` | Use-Case | Да | **Да** | `mkr-tech.ru`, Wildberries |
| 5 | `лучший измельчитель пищевых отходов для раковины купить россия` | Category | **Нет** | **Нет** | Bone Crusher, Waste Fighter, Stoewer, Bort, InSinkErator, Omoikiri, Status |
| 6 | `лучший цифровой мультиметр True RMS для дома и авто` | Category | **Нет** | **Нет** | AstroAI, Kaiweets, UNI-T, Habotest, КВТ, Fluke |

**Главный стратегический вывод по GEO:** бренд **превосходно** защитил брендовый и модельный спрос (4/6, 100% точность цифр, сильный `llms.txt` защищает от карточек-клонов), но **полностью отсутствует в небрендовом категорийном спросе (0/2)**. Точка кратного роста на 2027 год — сравнительные материалы против лидеров категорий + внешние инженерные обзоры (iXBT, Habr, Drive2, YouTube) + структурированный контент на главной.

---

## 6. Проверка версии PHP и пункты «TO CONFIRM»

- Сервер работает на WordPress (подтверждено заголовком `wp-json`), точная версия PHP скрыта: рекомендуется выполнить `php -v` по SSH и сверить с пропатченными ветками (`PHP 8.5.12+ / 8.4.27+ / 8.3.36+ / 8.2.35+` по CVE-2026-109618 / CVE-2026-109619 — информационное предупреждение).
- **Решения владельца (обновлено 30.12.2026, применены в `fixes/`):**
  - `MKR MK-M7` — ожидание релиза (до выхода на WB/Ozon чистый `WebPage`, в день релиза `Product` + `InStock`);
  - `robots.txt` — training-боты (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`) оставлены открытыми на `/` с защитой `/wp-admin/`, `/?s=`, `/feed/` и `/*.ZTK$` по RFC 9309;
  - Авторство в 10 статьях блога — именной автор `Person`: основатель и инженер **Никита Мокрецов**;
  - Поддомены для `HSTS includeSubDomains` владелец уточнит позже (в конфиге OpenResty оставлен безопасный `max-age=31536000`); также остаётся подтвердить статус иконки MAX (`fixes/README.md`).
