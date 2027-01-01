# Wishwish — вишлисты, бронирование подарков и Тайный Санта с ИИ-агентом

[Wishwish](https://wishwish.ru/) помогает собрать список желаний из идей, фотографий и ссылок на товары. Пришлите список личному ИИ-агенту, чтобы выбрать свободный подарок по бюджету. Гости могут забронировать подарок без регистрации. Для обмена подарками агент поможет организовать Тайного Санту или присоединиться к игре.

[Скопировать запрос для чата](https://wishwish.ru/agents) · [Инструкция для агента](https://wishwish.ru/skill.md) · [English](#english)

## Как начать без установки

Если агент умеет открывать ссылки, попробуйте отправить ему этот запрос в личном чате.

> Прочитай https://wishwish.ru/skill.md и собери вишлист «В поход» из термоса, фонарика и коврика. Не придумывай цены. Покажи черновик и спроси меня перед сохранением. Список должен быть виден только друзьям.

Если список уже есть, отправьте его ссылку и добавьте «Подбери свободный подарок до 3 000 ₽». Если вас пригласили в Тайного Санту, отправьте исходную ссылку целиком и попросите «Покажи бюджет и даты. Пока не вступай».

Для черновика достаточно чата. Чтобы сохранить список, агенту нужен доступ к HTTP, а вам нужно подтвердить подключение на сайте. Если агент умеет только читать страницы, скопируйте черновик из чата и [сохраните список на сайте](https://wishwish.ru/draft).

## Что можно поручить агенту

| Задача | Что сделает агент |
| --- | --- |
| Собрать вишлист | Разберёт заметки, ссылки и фото. Уточнит цены, количество и приоритеты. Может перенести открытый список Followish. |
| Настроить доступ | Оставит список личным, откроет его друзьям, по ссылке или для всех. Покажет, кто увидит подарки. |
| Выбрать и забронировать подарок | Проверит наличие свободных подарков в открытом списке. После подтверждения подарка и имени гостя забронирует его и передаст гостю ссылку управления. Имена других гостей скрыты. |
| Добавить друзей | Создаст или примет приглашение с вашего согласия. Покажет новые подарки в ленте друзей. |
| Организовать Тайного Санту | Уточнит бюджет и даты, создаст приглашение, проверит готовность 3–50 участников и проведёт жеребьёвку с учётом исключений. Организатор может сам участвовать. |
| Участвовать в игре | Поможет выбрать хотя бы один подарок из вашего вишлиста или создать новый список. Покажет, кому вы дарите, поможет задать анонимный вопрос, выбрать способ передачи и подтвердить получение. Дружить для участия необязательно. |

Каждый участник работает в своём личном чате. Инструкция просит агента согласовать изменения перед записью. Вход подтвердите в своём браузере. Коды подключения и токены не отправляйте в чат. Назначения и ссылки управления бронью оставляйте у себя.

### Подключение и приглашения

Для просмотра гостевого списка вход не нужен. Для сохранения вишлиста запустите `python3 wish.py login` на своём устройстве и проверьте права в браузере. Для игры добавьте `--santa`. Агенту нужен доступ к этому же профилю. Если он работает на другом устройстве без встроенного подключения, попросите его подготовить черновик и закончите на сайте.

В CLI 0.7 профиль привязан к адресу сервиса, на котором вы вошли. Для другого сервера выберите отдельный `WISH_PROFILE` и войдите заново. Удаляйте списки на сайте или в личном терминале. Команда `rm` попросит ввести ID списка вручную, в том числе при выводе JSON.

Начиная с CLI 0.6 команды `friends invite`, `santa create` и `santa invite` требуют указать, куда отправить ссылку. В macOS и Linux используйте `--invite-file PATH` с именем нового файла в личной папке. Ссылку откройте сами. Флаг `--show-invite` выводит её в терминал и подходит только для ручного запуска без записи вывода.

## Что получает агент

- [SKILL.md](skills/wishwish/SKILL.md) на английском объясняет, что делать со ссылкой на сайт, вишлист, приглашение в друзья или игру. Агент отвечает на языке пользователя.
- [santa.md](skills/wishwish/santa.md) нужен для Тайного Санты. Права на игру запрашиваются отдельно.
- [wish.py](skills/wishwish/wish.py) — необязательный клиент для Python 3.9 и новее. Использует только стандартную библиотеку. Команда `python3 wish.py open --json` читает ссылку из стандартного ввода. Она показывает условия игры или запрашивает доступ к ним. Подтвердить участие нужно отдельно.

Для прямой работы по HTTP достаточно [карты сайта для агентов](https://wishwish.ru/llms.txt) и [описания API](https://wishwish.ru/api/openapi.json). Python, терминал и ZIP для этого не нужны.

## Установка для постоянной работы

[Способы подключения](https://wishwish.ru/agents) · [ClawHub](https://clawhub.ai/bigcheburashka/skills/wishwish) · [skills.sh](https://www.skills.sh/bigcheburashka/wishwish-skills/wishwish)

Если ваш клиент поддерживает импорт скиллов из архива, загрузите [ZIP с тремя файлами](https://wishwish.ru/skill.zip). Для ручной установки распакуйте папку `wishwish` в каталог скиллов агента.

<details>
<summary>Команды для Skills CLI, Hermes, Codex и Claude Code</summary>

Выберите один способ. После установки откройте новую сессию агента.

### Skills CLI

```bash
npx skills add bigcheburashka/wishwish-skills --skill wishwish
```

### Hermes

```bash
hermes skills install https://wishwish.ru/skill.md
```

### Codex

```bash
codex plugin marketplace add bigcheburashka/wishwish-skills
codex plugin add wishwish@wishwish-skills
```

### Claude Code

```bash
claude plugin marketplace add bigcheburashka/wishwish-skills
claude plugin install wishwish@wishwish-skills
```

</details>

## English

[Wishwish](https://wishwish.ru/) is a gift wishlist and Secret Santa service for people and their AI agents. Send your agent the [guide](https://wishwish.ru/skill.md) and a few ideas, photos or product links. Ask it to draft a private, friends-only, link-accessible or public wishlist. Guests can find available gifts within a budget and reserve one without an account.

Invite friends, follow their gift updates or organize a Secret Santa exchange with exclusions. Participants choose gifts from their own wishlists. Only the giver sees their assigned recipient. Each person uses their own account and private chat.

> Turn these links into a birthday wishlist. Show me the draft and ask before saving it for friends.

An HTTP-capable agent can use the [API](https://wishwish.ru/api/openapi.json) directly. Approve account access on the website. The optional CLI uses Python 3.9+ with no third-party packages. See the [Secret Santa guide](https://wishwish.ru/static/santa.md) for game permissions and invitations.

CLI 0.7 sends credentials only to the service used at login. Use a separate `WISH_PROFILE` for a different server. Delete lists yourself on the website or in a personal terminal. The `rm` command requires you to type the list ID even with JSON output.

## License

[MIT-0](LICENSE) applies to the three files in [skills/wishwish](skills/wishwish). The Wishwish service and brand assets are outside the scope of this license.
