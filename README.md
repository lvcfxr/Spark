# Sumi

Карточки с интервальными повторениями для Telegram (Mini App). Сайт публикуется через GitHub Pages из ветки `main`.

В этом репозитории лежит только готовая публичная часть:

| Что | Для чего |
|---|---|
| `index.html`, `nsfw.js`, `icon-512.png`, `version.json`, `changelog.json` | собранное приложение и номер версии |
| `decks/`, `courses/`, `bot/` | каталог колод, курсы и картинки приветствия бота |
| `config.js` | адрес и **публичный** ключ сервера (anon): данные защищены правилами доступа на сервере |
| `.github/workflows/` | рассылка новостей и напоминаний ботом (секреты хранятся в настройках репозитория) |

Исходный код, схема базы и инструкции по настройке хранятся отдельно и в этот репозиторий не входят.

**Данные:** словари для подсказки «как запомнить» построены по частотам слов [wordfreq](https://github.com/rspeer/wordfreq) (CC BY-SA 4.0) и WordNet; живые записи произношения — Wikimedia Commons / Lingua Libre (лицензии CC). Звуки интерфейса — [Kenney](https://kenney.nl) и [UI SFX](https://github.com/romainsimon/uisfx) (CC0). Озвучка японских курсов (N5, N4, N3) — VOICEVOX Nemo. Порядок черт кандзи и каны — [KanjiVG](https://kanjivg.tagaini.net) (CC BY-SA 3.0). Словарь читалки, ключи и части кандзи — [JMdict, KANJIDIC2 и KRADFILE](https://www.edrdg.org/edrdg/licence.html) © EDRDG (CC BY-SA 4.0). Тон слов — [Kanjium](https://github.com/mifunetoshiro/kanjium) (CC BY-SA 4.0). Кандзи по уровням JLPT для «Пути JLPT» — [kanjiapi.dev](https://kanjiapi.dev) (KANJIDIC2 © EDRDG, CC BY-SA 4.0; уровни — списки Jonathan Waller, [tanos.co.uk](http://www.tanos.co.uk/jlpt/)) через пакет kanji-data (MIT). Шрифт заголовков — Manrope (SIL OFL 1.1). Иероглиф 墨 в логотипе — контуры Noto Serif CJK JP (SIL OFL 1.1).
