# Wishwish · вишлисты и Тайный Санта

Попросите личного агента собрать вишлист из ссылок и фото, показать черновик и поделиться списком с друзьями после вашего подтверждения. Гости могут забронировать подарок по ссылке без регистрации.

[Открыть Wishwish](https://wishwish.ru/) · [skills.sh](https://www.skills.sh/bigcheburashka/wishwish-skills/wishwish) · [Инструкция для агента](skills/wishwish/SKILL.md) · [Тайный Санта](skills/wishwish/santa.md) · [Скачать ZIP](https://wishwish.ru/skill.zip) · [English](#english)

## Установка

Выберите один способ установки. Для Skills CLI выполните в папке проекта

```bash
npx skills add bigcheburashka/wishwish-skills --skill wishwish
```

Для Hermes подойдёт прямая ссылка на сайт

```bash
hermes skills install https://wishwish.ru/skill.md
```

Можно также распаковать [архив](https://wishwish.ru/skill.zip) в каталог скиллов агента. Оставьте файлы `SKILL.md`, `wish.py` и `santa.md` вместе в папке `wishwish`.

### Плагин для Codex

```bash
codex plugin marketplace add bigcheburashka/wishwish-skills
codex plugin add wishwish@wishwish-skills
```

### Плагин для Claude Code

```bash
claude plugin marketplace add bigcheburashka/wishwish-skills
claude plugin install wishwish@wishwish-skills
```

Оба варианта используют каталог автора на GitHub. После установки начните новую сессию агента.

## Первый запуск

Для [клиента](skills/wishwish/wish.py) нужны Python 3.10+ и `httpx`. Из установленной папки `wishwish` выполните команды в своём окружении Python. Подтвердите вход на сайте.

```bash
python3 -m pip install httpx
python3 wish.py login --remote
python3 wish.py whoami --json
```

## Что попросить у агента

> Собери вишлист «В поход» из термоса, фонарика и коврика. Покажи черновик без цен. После моего подтверждения сохрани его для друзей.

> Покажи, что друзья добавили в свои вишлисты за последнее время.

> Помоги создать Тайного Санту для семьи. Сначала уточни бюджет и даты. Пришли приглашение только мне.

Обычный вход даёт доступ к вишлистам и дружбе. Для игры отдельно подтвердите права через `python3 wish.py login --remote --santa`. Каждый участник работает со своим аккаунтом. Коды входа, приглашения и имя получателя храните в личном чате.

## English

[Wishwish](https://wishwish.ru/) helps a personal agent turn links and photos into a wishlist, invite friends and organise a Secret Santa exchange. Guests can reserve gifts without an account. The agent instructions are in Russian.

Install with `npx skills add bigcheburashka/wishwish-skills --skill wishwish` or unpack the [ZIP](https://wishwish.ru/skill.zip) into your agent’s skills folder. Use Python 3.10+ with `httpx`. From the installed `wishwish` folder, run `python3 wish.py login --remote` and approve the connection on the website. Secret Santa requires separate permission.

> Create a birthday wishlist from these links. Show me a draft and ask before saving it. Give me the share link privately.

[Agent guide](https://wishwish.ru/skill.md) · [API reference](https://wishwish.ru/api/openapi.json)

## License

[MIT-0](LICENSE) applies to the three files in [skills/wishwish](skills/wishwish). The Wishwish service and brand assets are outside the scope of this license.
