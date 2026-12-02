# Подключение Tailwind v4

Версии смотри командой: `npm view tailwindcss version`, `npm view @tailwindcss/vite version`. Пакеты `tailwindcss` и `@tailwindcss/*` ставь одной мажорной версии.

## Vite (React, Vue, Svelte, чистый JS)
```bash
npm i -D tailwindcss @tailwindcss/vite
```
`vite.config.ts`:
```ts
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'
// import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [tailwindcss() /*, react() */],
})
```
`src/style.css`:
```css
@import "tailwindcss";
```
Импорт: `import './style.css'` в `main.ts`/`main.tsx` либо `<link rel="stylesheet" href="/src/style.css">` в `index.html`.

PostCSS-конфиг и `autoprefixer` при плагине Vite не нужны: префиксы и вложенность делает сам Tailwind.

## Без сборщика: CLI
```bash
npm i -D tailwindcss @tailwindcss/cli
npx @tailwindcss/cli -i src/style.css -o dist/style.css --minify
```
Флаг `--watch` в песочнице не используй — процесс не завершится.

## PostCSS (Angular, Next.js, другие сборщики)
```bash
npm i -D tailwindcss @tailwindcss/postcss postcss
```
`.postcssrc.json` (Angular читает именно его):
```json
{ "plugins": { "@tailwindcss/postcss": {} } }
```
Входной CSS — `src/styles.css` с `@import "tailwindcss";`. В Angular стили должны быть `.css`, не `.scss`: Sass съест `@import` и директивы.

## Где Tailwind ищет классы
Автоматически — во всех файлах проекта, кроме `.gitignore`, `node_modules`, бинарных и CSS. Добавить путь (UI-пакет, шаблоны бэкенда):
```css
@source "../../packages/ui/src";
@source not "../legacy";
```
Безопасный список классов, которых нет в исходниках:
```css
@source inline("bg-red-500 bg-green-500");
```

## Поле `class` в шаблонах
Tailwind читает исходники как текст. Видны только целые имена: `'text-red-600'`. Не видны `'text-' + color + '-600'`. Условные классы — объект-словарь или `clsx`.
