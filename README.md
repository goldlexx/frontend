<div align="center">

# Frontend Archive · опубликованные сборки

**Статическая витрина двух зафиксированных frontend-сборок: Mesto и Movies Explorer.**

![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub%20Pages-222222?logo=github)
![Static files](https://img.shields.io/badge/Type-Static%20build-45566B)

[Открыть витрину](https://goldlexx.github.io/frontend/) · [Mesto](https://goldlexx.github.io/frontend/build-mesto/) · [Movies Explorer](https://goldlexx.github.io/frontend/build-movies/)

</div>

![Стартовая страница архива сборок](docs/interface.jpg)

## Назначение

Репозиторий хранит готовые статические файлы frontend-приложений, чтобы их можно было открыть и посмотреть без сборки исходного проекта.

Это архив опубликованных сборок, а не основной исходный код приложений. Новые функции и исправления следует вносить в исходные репозитории, затем обновлять соответствующие сборки.

## Содержимое

| Каталог | Что опубликовано | Исходный проект |
| --- | --- | --- |
| [`build-mesto/`](build-mesto/) | Скомпилированный React-клиент Mesto | [mesto-react](https://github.com/goldlexx/mesto-react), [react-mesto-api-full](https://github.com/goldlexx/react-mesto-api-full) |
| [`build-movies/`](build-movies/) | Скомпилированный клиент Movies Explorer | [movies-explorer-frontend](https://github.com/goldlexx/movies-explorer-frontend) |

Внутри находятся HTML, CSS, JavaScript, шрифты и статические изображения, сформированные сборщиками исходных проектов.

## Просмотр

Откройте одну из опубликованных страниц по ссылкам в верхней части README. Для просмотра не требуются Node.js, npm или локальная сборка.

Функции, зависящие от аккаунта или API, работают только при доступности соответствующего backend и корректной конфигурации, зафиксированной в сборке.

## Публикация

GitHub Actions workflow в [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) формирует страницу выбора и публикует каталоги сборок на GitHub Pages.

## Важное ограничение

В этом репозитории нет исходных React-компонентов, `package.json` и конфигурации для повторной сборки приложений. Для разработки используйте исходные репозитории, перечисленные выше.
