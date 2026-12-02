# Адаптив

## Mobile-first
Класс без префикса действует везде; `md:` — от ширины брейкпоинта и выше.
```html
<div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">…</div>
```
Стандартные брейкпоинты: `sm` 40rem, `md` 48rem, `lg` 64rem, `xl` 80rem, `2xl` 96rem (проверь в собранном CSS: `@media (width>=48rem)`).

- Только до ширины: `max-md:hidden`. Диапазон: `md:max-lg:flex`.
- Свой брейкпоинт: `--breakpoint-3xl: 120rem;` в `@theme`; разовый: `min-[900px]:…`.
- Ошибка: писать `sm:` для «мобильной» версии. Мобильная — без префикса.

## Контейнерные запросы (встроены в v4)
Компонент подстраивается под ширину своего контейнера, а не экрана:
```html
<div class="@container">
  <article class="flex flex-col @md:flex-row">…</article>
</div>
```
Используй для карточек, которые стоят и в узкой колонке, и в широкой.

## Частые раскладки
- Колонка по центру: `mx-auto max-w-5xl px-4`.
- Сетка карточек без брейкпоинтов: `grid grid-cols-[repeat(auto-fill,minmax(16rem,1fr))] gap-6`.
- Шапка + контент + подвал: `min-h-dvh grid grid-rows-[auto_1fr_auto]`.
- Боковая панель: `md:grid md:grid-cols-[16rem_1fr]`.
- Размер шрифта, растущий с экраном: в `@theme` задай `--text-hero` равным `clamp(2rem, 5vw, 4rem)` → `text-hero`.
- Наведение только на устройствах с мышью: `hover:` в v4 уже обёрнут в `@media (hover: hover)`.

## Доступность
- Фокус: `focus-visible:outline-2 focus-visible:outline-brand`, не `outline-none` без замены.
- Анимации: `motion-safe:transition-transform`.
- Скрыть визуально, оставить для читалок: `sr-only`.
