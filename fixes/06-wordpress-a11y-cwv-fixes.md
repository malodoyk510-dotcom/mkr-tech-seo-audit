# Инструкция по точечным правкам WordPress-плагинов и шаблонов mkr-tech.ru

Все проблемы ниже подтверждены на живых HTML-страницах (29/29 страниц из sitemap + 5 ключевых шаблонов в Playwright Chromium).

---

## 1. Доступность (a11y) и HTML-валидация на ВСЕХ 29/29 страницах

### 1.1. Поле ввода чата `<textarea id="mkr-chat-input">` без `<label>`
В плагине чата (`mkr-chat` / глобальный виджет) добавьте скрытую для глаз, но читаемую скринридерами подпись и `aria-label`:

```html
<label for="mkr-chat-input" class="screen-reader-text">Ваш вопрос помощнику MKR</label>
<textarea id="mkr-chat-input" name="message" aria-label="Ваш вопрос помощнику MKR" placeholder="Напишите вопрос..."></textarea>
```
*(Также переведите `<form id="mkr-chat-form">` с дефолтного `method="get"` на `method="post"` или уберите неиспользуемую отправку через URL, чтобы убрать предупреждение `technical-form-get-method`.)*

### 1.2. Пустой тег `<a aria-label="MAX">` без `href` и `<a href="#">Настройки cookies</a>` (29/29 страниц)
- Сейчас в шапке/футере на всех 29 страницах выводится `<a aria-label="MAX" class="mkr-social mkr-social--max">...</a>` вообще без атрибута `href` (на странице `/kontakty/` честно указано «ссылку добавим позже»). Пока ссылки нет — либо **уберите иконку из шапки**, либо замените `<a>` на `<span class="mkr-social mkr-social--max" aria-disabled="true" title="MAX — скоро">`.
- Замените `<a href="#" onclick="if(window.mkrCookieBanner){mkrCookieBanner.show();return false}">Настройки cookies</a>` на семантическую кнопку:
```html
<button type="button" class="mkr-cookie-settings-btn" onclick="if(window.mkrCookieBanner){mkrCookieBanner.show();}">Настройки cookies</button>
```
- Добавьте skip-link сразу после `<body>`:
```html
<a class="skip-link screen-reader-text" href="#main">Перейти к основному содержимому</a>
```

### 1.3. `aria-hidden` с фокусируемыми элементами и одинаковые анкоры
- На `/kak-polzovatsya-multimetrom/`, `/nash-blog/` и статьях блога проверьте скрытые вкладки/модалки: если контейнер скрыт через `aria-hidden="true"`, добавляйте ему атрибут `inert` (или `tabindex="-1"` у ссылок/кнопок внутри).
- Разведите одинаковый текст ссылок, ведущих на разные URL: например, у ссылки на чат техподдержки `t.me/MKR_tg` — `aria-label="Чат техподдержки MKR в Telegram"`, у канала `t.me/MKRtechnic` — `aria-label="Официальный Telegram-канал MKR"`.

---

## 2. Изображения (51 без alt, 223 без размеров) и видео (34 без субтитров)

### 2.1. Пустой `<img src="">` в лайтбоксах на `/mk-m4/`, `/mk-m5/`, `/mk-m6/`, `/mk-m7/`
Сейчас в HTML стоит `<img alt="" class="m6-lb__img" src=""/>`. Пустой `src=""` нарушает стандарт HTML и вызывает лишний запрос страницы в ряде браузеров.
**Исправление:** уберите атрибут `src=""` из исходного HTML (`<img alt="" class="m6-lb__img">`) и назначайте `img.src = url` в JS только при открытии лайтбокса.

### 2.2. Пропущенные `alt` (51 шт.) и `width`/`height` (223 шт.)
- Заполните осмысленный `alt` (или `alt=""` для чисто декоративных иконок с `aria-hidden="true"`) в плагинах:
  - `mkr-profi-landing` (9 иконок без alt: `truerms.svg`, `lcr.svg`, `ncv.svg`, `auto.svg` и др.);
  - `mkr-izmelchiteli-landing` (8 иконок без alt);
  - `mkr-blog-skin` (6 превью видео без alt на `/nash-blog/` + 1 в `mkr-mk-m5-vs-fluke-test`);
  - `mkr-fwd1-landing` (5) и `mkr-fwd2-landing` (5);
  - `mkr-m6-instrukciya` (4) и `mkr-m4/m5/m6-landing` (по 3);
  - `mkr-router-home` (`mkr-logo-white.svg` на главной).
- Добавьте явные `width="..." height="..."` для всех 223 `<img>` (особенно в шапке и карточках товаров) и `srcset`/`sizes` для крупных баннеров.
- Снимите `loading="lazy"` с изображений первого экрана (2 выше линии сгиба по SEOmator `perf-lazy-above-fold`).

### 2.3. 34 тега `<video>` без субтитров и с `preload="metadata"`
На 6 страницах (`fwd-1`: 12, `fwd-2`: 8, `izmelchiteli`: 6, `profi`: 6, `dovodchiki-dverey`: 1, `mk-m6`: 1):
1. Поставьте `preload="none"` и обязательный `poster="...webp"` на все 17 видео, у которых сейчас стоит `preload="metadata"` (на `fwd-1` это сразу уберёт 5 прерываемых HTTP-запросов MP4 при старте страницы!).
2. Добавьте субтитры WebVTT (`<track kind="captions" srclang="ru" label="Русские субтитры" src="...vtt">`) для голосовых обзоров и демо-роликов — это закрывает `a11y-video-captions` и повышает вовлечённость при просмотре без звука.

### 2.4. Социальные превью `og:image` (1200×630)
Подготовьте единые Open Graph-обложки формата **1200×630 (1.91:1)** вместо текущих `2.33:1` (главная, `/izmelchiteli/`), `2.16:1` (`/fwd-1/`) и квадратных `900×900` (`/mk-m4/`, `/mk-m5/`, `/mk-m6/`, `/mk-m7/`), а также добавьте `og:url` на `/privacy-policy/`, `/personal-data-consent/`, `/app-privacy/`.

---

## 3. Оптимизация веса HTML (516.5 КБ), DOM (4 734 узла) и LCP

1. **`/kak-polzovatsya-multimetrom/` (516.5 КБ HTML, 4 734 DOM-узла):**
   Сейчас в SSR-HTML одновременно выводятся все 4 полных интерактивных тренажёра (`MK-M6`, `MK-M7`, `MK-M5`, `MK-M4`, каждый ~55 КБ разметки).
   **Решение:** рендерите в первичном HTML только активную модель по умолчанию (`MK-M6`) + полные текстовые таблицы режимов и FAQ (чтобы поисковики видели весь текст всех 4 моделей), а тяжёлый интерактивный DOM-симулятор для `MK-M7`/`MK-M5`/`MK-M4` монтируйте лениво при переключении вкладки (через `<template>` или JSON-конфиг). Это сократит HTML с 516 КБ до ~140 КБ и DOM с 4 734 до ~1 200 узлов!
2. **Общий inline CSS (23.4 КБ на КАЖДОЙ из 29 страниц) и 5–7 внешних CSS:**
   Вынесите общие стили шапки/футера/чата из `<style>` в один кэшируемый файл `mkr-global.min.css` с `?ver=...` и `Cache-Control: immutable`, а также объедините мелкие CSS-файлы плагинов (с 7 до 2–3).
3. **Ускорение LCP (главная desktop 3.5s, продуктовые страницы):**
   Замените CSS `background-image` на первом экране (`A.mkr-choice`, `SPAN.fwd1-hero__bg`, `SPAN.m6-hero__bg`, `SPAN.drv-hero__bg`) на реальный `<img fetchpriority="high" decoding="async" width="..." height="...">` либо добавьте `<link rel="preload" as="image" fetchpriority="high" href="...">` в `<head>`.
4. **Инлайн-SVG 75.8 КБ на `/o-kompanii/`:**
   Вынесите крупную декоративную карту/иллюстрацию в внешний кэшируемый `.svg` через `<img src="..." loading="lazy" width="..." height="...">`.
5. **Ссылка на `llms.txt` в `<head>`:**
   Добавьте в `wp_head`: `<link rel="llms" href="https://mkr-tech.ru/llms.txt">`.

---

## 4. Блок именного автора под 10 статьями блога (подтверждено владельцем 30.12.2026)

Добавьте в шаблон `mkr-blog-skin` (под заголовком или в конце каждой из 10 статей блога) видимую подпись автора, синхронизированную с JSON-LD `Person` из `02-schema-jsonld-fixes.jsonld`:

```html
<aside class="mkr-author-box" aria-label="Об авторе статьи">
  <div class="mkr-author-box__meta">
    <strong>Автор: <a href="/o-kompanii/" rel="author">Никита Мокрецов</a></strong>
    <span>Основатель и инженер бренда MKR · г. Тольятти</span>
  </div>
  <p>Все замеры, разборы схем и тесты приборов в блоге MKR выполняются на серийных образцах в нашей лаборатории контроля качества.</p>
</aside>
```

