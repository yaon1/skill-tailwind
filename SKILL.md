---
name: tailwind
description: Tailwind CSS: подключение, тема и токены, утилиты, адаптив, тёмная тема — когда стили пишутся классами (не scss)
---

# Tailwind CSS

## Перед началом
- Мажорную версию узнай командой, не из памяти: `npm view tailwindcss version`, в проекте — `npm ls tailwindcss`. Тексты ниже — про v4 (настройка в CSS). Если в проекте v3 (`tailwind.config.js`, `@tailwind base`), не смешивай: см. `references/v3.md`.
- Свежий Node и PATH — скилл `nodejs`; проект держи в `.scratch/<имя>` или в папке проекта, не в `/tmp`.
- Как выглядит страница, в песочнице не видно. Проверяем то, что можно: какие классы попали в собранный CSS.

## Порядок
1. Подключение к Vite (зона этого скилла): `npm i -D tailwindcss @tailwindcss/vite`, плагин `tailwindcss()` в `plugins` конфига Vite. Без Vite — CLI `@tailwindcss/cli` или PostCSS-плагин. Подробно — `references/setup.md`.
2. Входной CSS: одна строка `@import "tailwindcss";` и импорт этого файла из точки входа (`main.ts`) или `<link>` в `index.html`.
3. Переменные дизайна проекта — в блоке `@theme` того же CSS (например `--color-brand`). Каждая переменная рождает утилиты (`bg-brand`, `text-brand`). Файл `tailwind.config.js` в v4 не нужен. См. `references/theme.md`.
4. Разметка: утилиты в `class`/`className`. Расстояния между соседями — `gap-*`, не поля. Сначала мобильная вёрстка, затем `sm:`/`md:`/`lg:` — `references/responsive.md`.
5. Повторы выноси в компонент фреймворка (React/Vue/Angular), а не в `@apply`. `@apply` — только для чужой разметки (CMS, markdown) в `@layer components`.
6. Сборка: `npm run build`, затем проверка ниже.

## Проверка
- `npm run build` → код 0, в `dist/assets/` есть `.css`.
- Каждый важный класс есть в собранном CSS (двоеточие и слеш в селекторе экранируются):
  `grep -c 'md\\:p-8' dist/assets/*.css`, `grep -c 'bg-brand\\/50' dist/assets/*.css`.
  0 — класс не сгенерирован: Tailwind не увидел его в исходниках (см. ошибки).
- Проверь, что переменная темы попала в `:root` — `grep -o -- '--color-brand:[^;]*' dist/assets/*.css`.
- Брейкпоинты на месте: `grep -o '@media[^{]*' dist/assets/*.css | sort -u`.
- Размер CSS — единицы-десятки кБ. Сотни кБ — в сборку попало лишнее (сторонний CSS, `@source` на `node_modules`).

## Частые ошибки
| Ошибка | Причина | Что делать |
|---|---|---|
| Класса нет в CSS | имя собрано строкой: `` `bg-${color}-500` `` | писать полные имена, выбирать из словаря `{ red: 'bg-red-500' }` |
| Класса нет, файл вне проекта | автопоиск не видит путь (пакет, `.gitignore`) | `@source "../путь";` в CSS |
| Стили вообще не применились | CSS не импортирован или нет плагина в Vite | импорт в точке входа, `tailwindcss()` в `plugins` |
| `Cannot apply unknown utility class` | `@apply` в отдельном CSS/`<style>` не знает темы | `@reference "../style.css";` в начале этого файла |
| `bg-opacity-50` не работает | утилита v3 удалена | `bg-black/50`; список замен — `references/v3.md` |
| `@tailwind base` ошибка/пусто | синтаксис v3 | `@import "tailwindcss";` |
| `tailwind.config.js` игнорируется | v4 его не читает сам | перенести в `@theme`; или `@config "./tailwind.config.js";` временно |
| Конфликт классов `p-2 p-4` | порядок в CSS, а не в атрибуте, решает | оставить один; условные — через `clsx`/словарь |
| Тёмная тема по кнопке не работает | `dark:` по умолчанию следует системе | `@custom-variant dark (&:where(.dark, .dark *));` |

## Соседние скиллы
- Свои стили в `.scss`, БЭМ — `scss`. Tailwind и SCSS в одном проекте не смешивай без причины.
- Каркас Vite, прокси, env — `vite`; здесь только подключение плагина.
- Компоненты и разметка — `react` / `vue` / `angular`. В Angular Tailwind подключается через PostCSS (`references/setup.md`).

## Файлы
- `references/setup.md` — установка: Vite, CLI, PostCSS, Angular; где лежит входной CSS.
- `references/theme.md` — `@theme`, дизайн-система, шрифты, тёмная тема, свои утилиты и варианты.
- `references/responsive.md` — брейкпоинты, mobile-first, контейнерные запросы, частые раскладки.
- `references/v3.md` — признаки v3, переименованные утилиты, переход на v4.
