# Tampermonkey_Skript_Set

Набор моих userscript-ов для Tampermonkey: удобства на Boosty, починка горячих клавиш видео на русской раскладке и кнопки скорости поверх YouTube. Каждый скрипт лежит в своей папке со своим README.

**Тип · Стек · Статус:** userscript-ы · JavaScript (Tampermonkey/Violentmonkey) · рабочие скрипты.

## Что умеет

| Скрипт | Что делает | Установить |
|---|---|---|
| [Boosty_Plus](Boosty_Plus/) | Звёздочка у постов, избранное и история последних 30 просмотров | [установить](https://raw.githubusercontent.com/ddyakovlev1/tampermonkey_skript_set/main/Boosty_Plus/boosty-plus.user.js) |
| [Fixed_Video_Folding](Fixed_Video_Folding/) | Горячие клавиши видео (мини-плеер, полный экран и др.) работают на русской раскладке | [установить](https://raw.githubusercontent.com/ddyakovlev1/tampermonkey_skript_set/main/Fixed_Video_Folding/fixed-video-folding.user.js) |
| [YouTube_Speed_Unblocker](YouTube_Speed_Unblocker/) | Кнопки любой скорости поверх плеера YouTube, видео и Shorts | [установить](https://raw.githubusercontent.com/ddyakovlev1/tampermonkey_skript_set/main/YouTube_Speed_Unblocker/youtube-speed.user.js) |

## Что внутри

| Путь | Что это |
|---|---|
| `Boosty_Plus/` | `boosty-plus.user.js`, README скрипта и тесты (`tests/boosty-plus.test.js`). |
| `Fixed_Video_Folding/` | `fixed-video-folding.user.js` и README. |
| `YouTube_Speed_Unblocker/` | `youtube-speed.user.js` и README. |
| `CLAUDE.md` | Правила для ИИ-агентов при работе с репозиторием. |
| `docs/superpowers/` | Спека и план по Boosty_Plus. |

## Как это устроено

- **Boosty_Plus** ищет элементы по устойчивым признакам (`data-post-id`, `data-test-id`, классы автора, `og:image`), хранит избранное и историю в `localStorage`, ловит переходы SPA по смене URL.
- **Fixed_Video_Folding** перехватывает нажатие раньше сайта, смотрит на физическую клавишу и подменяет русскую букву на английскую в том же событии. В полях ввода и с Ctrl/Alt/Win не вмешивается.
- **YouTube_Speed_Unblocker** добавляет панель `−` / сброс / `+` поверх плеера, меняет `playbackRate` и запоминает скорость между роликами; для Shorts — отдельное положение.

## Где лежат данные

- Избранное и история Boosty_Plus — в `localStorage` браузера, никуда не отправляются.
- Настройки остальных скриптов — константы в начале `.user.js`; серверов и секретов нет.

## Установка

1. Поставить [Tampermonkey](https://www.tampermonkey.net/) (или Violentmonkey).
2. Открыть ссылку на `.user.js` из таблицы выше.
3. Расширение предложит установить скрипт — подтвердить.
4. Обновить вкладку сайта.

Скрипты работают на своих сайтах: Boosty_Plus — на Boosty, Fixed_Video_Folding — на всех сайтах, YouTube_Speed_Unblocker — на YouTube.

## Разработка

Тесты Boosty_Plus — в `Boosty_Plus/tests/` (Node.js). Остальные скрипты проверяются вручную на живых страницах.
