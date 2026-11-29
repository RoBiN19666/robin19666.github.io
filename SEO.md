# Индексация Night City

Что уже сделано в репозитории:

- отдельная страница `projects.html` с обычным HTML: девять проектов, описания, возможности, ссылки на GitHub, демо и инструкции;
- `sitemap.xml` с главной и страницей проектов;
- `robots.txt` со ссылкой на sitemap;
- структурированные данные Schema.org: `Person`, `WebSite`, `ProfilePage` на главной; `CollectionPage`, `ItemList`, `SoftwareApplication`, `BreadcrumbList` на странице проектов;
- `title`, `description`, `canonical`, Open Graph и Twitter-карточка на обеих страницах;
- ссылка «все проекты» в футере игры.

## 1. Google Search Console

1. Открой <https://search.google.com/search-console>.
2. Добавь ресурс → **URL prefix** → `https://robin19666.github.io/`.
3. Подтверди владение. Удобнее всего **DNS TXT-записью** у регистратора домена. Если домена нет — используй **HTML-тег**: Google даст строку вида
   `<meta name="google-site-verification" content="...">`.
   Вставь её в `<head>` файла `index.html` вместо комментария `<!-- Google Search Console -->` и задеплой.
4. После подтверждения: **Sitemaps** → добавь `https://robin19666.github.io/sitemap.xml`.
5. **URL Inspection** → проверь `https://robin19666.github.io/` и `https://robin19666.github.io/projects.html` → Request indexing.

## 2. Яндекс Вебмастер

1. Открой <https://webmaster.yandex.ru/>.
2. Добавь сайт `https://robin19666.github.io`.
3. Подтверди владение: DNS или meta-тег
   `<meta name="yandex-verification" content="...">` в `<head>`.
4. **Индексирование → Sitemap** → добавь `https://robin19666.github.io/sitemap.xml`.
5. **Индексирование → Переобход страниц** → отправь главную и `projects.html`.

## 3. Проверка разметки

- Rich Results Test: <https://search.google.com/test/rich-results?url=https%3A%2F%2Frobin19666.github.io%2Fprojects.html>
- Schema Markup Validator: <https://validator.schema.org/#url=https%3A%2F%2Frobin19666.github.io%2Fprojects.html>
- Проверка sitemap: <https://robin19666.github.io/sitemap.xml>
- robots: <https://robin19666.github.io/robots.txt>

## 4. Что проверить через неделю

- `site:robin19666.github.io` в Google и Яндексе;
- Search Console → **Pages** (какие страницы проиндексированы);
- Яндекс Вебмастер → **Индексирование**;
- запросы по названиям проектов: `Zapret Manager`, `MidiPult`, `OlympClock`, `School Journal`.

## 5. Чего не делать

- не добавлять скрытый текст и «SEO-разделы» с `display:none` — это риск фильтра за клоакинг;
- не покупать ссылки и не спамить каталоги;
- не дублировать описания дословно между страницами.

## Meta-теги подтверждения

В `index.html` и `projects.html` в `<head>` оставлены комментарии:

```html
<!-- Google Search Console: <meta name="google-site-verification" content="..."> -->
<!-- Яндекс Вебмастер: <meta name="yandex-verification" content="..."> -->
```

Замени комментарий на реальный meta-тег после получения кода и запушь изменения. GitHub Pages обновится через 1–2 минуты.
