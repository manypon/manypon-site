# manypon portfolio

Ванильный HTML/CSS/JS. Сайт лежит в `public/`, без серверной части и без обработки данных.

## Деплой на Vercel

Залей проект в GitHub и импортируй в Vercel (Framework Preset: Other, настройки из `vercel.json` подхватятся). Серверной части нет — сайт полностью статический.

## Локальный запуск

Любой статический сервер из папки `public/`, например `npx serve public`.

## Где править контент

- Тексты и ссылки: `public/*.html`.
- Проценты навыков: `style="--level:.95"` и подпись в `public/skills.html`.
- Цвета и размеры: `public/css/base/tokens.css`.
