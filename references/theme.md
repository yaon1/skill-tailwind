# Тема (v4)

## `@theme`
Переменная в `@theme` = значение дизайна + утилиты. Префикс имени определяет, какие утилиты появятся:

| Префикс | Утилиты |
|---|---|
| `--color-*` | `bg-*`, `text-*`, `border-*`, `fill-*`, `ring-*` … |
| `--font-*` | `font-*` (семейство) |
| `--text-*` | `text-*` (размер) |
| `--spacing` | множитель всех `p-*`, `m-*`, `gap-*`, `w-*` |
| `--radius-*` | `rounded-*` |
| `--shadow-*` | `shadow-*` |
| `--breakpoint-*` | варианты `sm:` и т.п. |
| `--animate-*` | `animate-*` |

```css
@import "tailwindcss";

@theme {
  --color-brand: oklch(0.62 0.17 250);
  --color-brand-fg: oklch(0.98 0 none);
  --font-sans: "Inter", system-ui, sans-serif;
  --radius-card: 0.75rem;
  --breakpoint-3xl: 120rem;
}
```
Все переменные темы выводятся в `:root` как CSS-переменные — их можно читать в своём CSS: `var(--color-brand)`.

- Расширить — просто добавь переменную. Убрать стандартную палитру: `--color-*: initial;` перед своими цветами.
- Своё значение разово: `bg-[#0a7]`, `w-[37rem]`, `grid-cols-[200px_1fr]`; ссылка на переменную: `bg-(--my-var)`.
- Прозрачность — модификатор: `bg-brand/50`.

## Дизайн-система: два слоя переменных
1. Базовые (палитра): `--color-blue-600`.
2. Смысловые (роль): `--color-surface`, `--color-primary`, `--color-muted`. Разметка использует только их.

Смысловые переменные, меняющиеся в тёмной теме, задавай через обычные переменные и `@theme inline`:
```css
:root { --surface: oklch(0.99 0 none); --on-surface: oklch(0.2 0 none); }
.dark { --surface: oklch(0.18 0 none); --on-surface: oklch(0.95 0 none); }

@theme inline {
  --color-surface: var(--surface);
  --color-on-surface: var(--on-surface);
}
```
`bg-surface text-on-surface` тогда работает в обеих темах без `dark:` на каждом элементе.

## Тёмная тема
- По умолчанию `dark:` = `prefers-color-scheme: dark`.
- Переключатель классом на `<html>`: `@custom-variant dark (&:where(.dark, .dark *));`.
- Если в проекте уже есть тёмная тема, новые компоненты обязаны её поддерживать.

## Свои утилиты и варианты
```css
@utility content-auto { content-visibility: auto; }
@custom-variant hocus (&:hover, &:focus-visible);
```
Компонентный класс для чужой разметки:
```css
@layer components {
  .prose-link { @apply text-brand underline underline-offset-2; }
}
```
В отдельном CSS-файле (CSS-модуль, `<style>` во Vue) перед `@apply` нужен `@reference "../style.css";`.

## Варианты компонентов
Для кнопок с вариантами (`primary`/`ghost`, `sm`/`lg`) держи словарь полных классов в коде компонента; при большом числе комбинаций — библиотека `class-variance-authority` и `tailwind-merge` (проверь, есть ли они в проекте).
