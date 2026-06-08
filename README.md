# YouTube Intelligence — Арт-консалтинг для художников

Инструмент для YouTube-разведки, адаптированный под нишу **арт-консалтинга**: artist statement, портфолио, CV, визуальная идентичность, галереи, open calls, продажи картин.

Работает локально — никакие данные никуда не отправляются.

На базе [youtube-intelligence-ru](https://github.com/ffring/youtube-intelligence-ru) (MIT).

---

## Что умеет

- Ищет видео на YouTube по твоим запросам
- Собирает комментарии, субтитры и метрики
- Генерирует отчёт на русском языке с:
  - топом видео по теме
  - болями аудитории из комментариев
  - форматами, которые собирают аудиторию
  - сигналами изменений в нише (только арт-контекст)
  - идеями для контента и работы

---

## Установка

Нужен Python 3.10+ (проверить: `python3 --version`).

```bash
pip install "git+https://github.com/alexstashenko/youtube-intel-art.git"
```

Проверить что всё на месте:

```bash
youtube-intel doctor
```

Настроить yt-dlp (один раз):

```bash
mkdir -p ~/.config/yt-dlp
echo "--ignore-no-formats-error" > ~/.config/yt-dlp/config
```

---

## Быстрый старт

```bash
# Создать рабочую папку
youtube-intel init ~/my-art-research --template creator

# Запустить анализ (подставь свои запросы)
youtube-intel full ~/my-art-research --safe \
  --command-timeout-sec 90 \
  --query "artist statement как написать" \
  --query "портфолио художника для галереи" \
  --query "как попасть в галерею художнику" \
  --query "artist portfolio for gallery" \
  --query "how to write artist statement" \
  --limit-per-query 20 --min-views 100 \
  --skip-watchlist-channels

# Отчёт появится здесь:
# ~/my-art-research/data/reports/
```

---

## Запросы под нишу арт-консалтинга

Готовые запросы для разных тем:

**Основные документы (artist statement, CV, портфолио):**
```
artist statement как написать
artist CV для художника
портфолио художника для галереи
how to write artist statement
artist CV resume for gallery
artist portfolio for gallery
```

**Галереи и выставки:**
```
как попасть в галерею художнику
open call для художников
подготовка к выставке художника
how to get into art gallery
artist open call application
```

**Продажи:**
```
продажа картин художником
sell paintings online artist
```

**ИИ в арт-консалтинге:**
```
AI artist statement generator
ChatGPT artist statement writing
AI tools for artists portfolio
ИИ для художника портфолио
```

**Визуальная идентичность художника:**
```
visual identity for artists
artist branding for gallery
how to brand yourself as an artist
визуальная идентичность художника
бренд художника для галереи
```

---

## Структура отчёта

```
1. Видео, которые стоит посмотреть   ← топ по релевантности, с ссылками
2. О чём спрашивают и жалуются       ← боли из комментариев
3. Форматы, которые собирают аудиторию ← какие форматы работают
4. Что меняется на рынке             ← только арт-релевантные сигналы
5. Идеи — что можно сделать          ← конкретные действия
```

---

## Рекомендуемый режим запуска

```bash
youtube-intel full ~/my-art-research --safe \
  --command-timeout-sec 90 \
  --query "ВАШ ЗАПРОС" \
  --limit-per-query 20 --min-views 100 \
  --skip-watchlist-channels
```

Флаги:
- `--safe` — стабильный запуск, не падает при ошибках YouTube
- `--command-timeout-sec 90` — таймаут 90 секунд (важно, меньше не ставить)
- `--min-views 100` — отсекает видео без аудитории
- `--skip-watchlist-channels` — только поиск, без каналов из watchlist

---

## Credits

На базе [youtube-intelligence-ru](https://github.com/ffring/youtube-intelligence-ru) by [ffring](https://github.com/ffring),
оригинал — [youtube-intelligence-stack](https://github.com/AlekseiUL/youtube-intelligence-stack) by Aleksei Ulianov (Sprut_AI), лицензия MIT.
