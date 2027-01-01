# R7 Agent Skills

Навыки (skills), которые учат ИИ-агентов разработке — Claude Code, Cursor, GitHub Copilot, Codex и
любого другого клиента открытого формата [Agent Skills](https://agentskills.io) — работе с
API и инструментами разработчика **R7-Офис**: плагины для редакторов R7-Офис, Office JS API,
Document Builder и конвертация документов. Установите их один раз. Когда задача подходит под
навык, агент сам загружает нужный, читает документацию и типы SDK, применяет правила, которых
нет в документации, и проверяет свою работу скриптами из навыка.

## Навыки

| Навык | Когда просить | Что делает агент | Версии |
|---|---|---|---|
| [`apps-embed-sdk`](skills/apps-embed-sdk/README.md) | «встроить файловый менеджер R7 в CRM», «открыть документ с нашей страницы в iframe редактора», «почему встроенный фрейм отвечает 401» | Встраивает R7 Apps (ранее DocSpace) в веб-страницу через [Embed SDK](https://api.onlyoffice.com/docspace/javascript-sdk/get-started): проверяет портал, выбирает режим, пишет конфигурацию фрейма и вход пользователя, валидирует конфигурацию офлайн | Embed SDK **2.2.0** |
| [`apps-plugin-sdk`](skills/apps-plugin-sdk/README.md) | «пункт контекстного меню, конвертирующий выбранный файл», «страница в боковой панели со списком комнат», «плагин ставится, но пункт не появляется» | Создаёт, проверяет и объясняет портальные плагины через [Plugins SDK](https://api.onlyoffice.com/docspace/plugins-sdk/get-started): разворачивает проект Vite + React, проверяет его загрузчиком портала, рендерит все поверхности в браузере | Plugins SDK **3.0.0**, R7 Apps **4.0** |
| [`apps-ui-kit`](skills/apps-ui-kit/README.md) | «форма настроек как в портале», «диалог в стиле R7 в нашей админке», «подписи в UI-ките пустые» | Строит экраны на React 19 в вашем приложении с [UI-китом R7](https://api.onlyoffice.com/docspace/ui-kit/getting-started): подбирает компоненты, монтирует провайдеры, использует реальные имена пропсов, проверяет результат | UI kit **4.0.1** |
| [`doceditor`](skills/doceditor/README.md) | «открыть документы в редакторе R7 из нашего приложения», «написать обработчик callback для сохранения правок», «редактор говорит, что документ не сохранён» | Подключает редактор документов к существующему приложению по [Docs API](https://api.onlyoffice.com/docs/docs-api/get-started/basic-concepts): собирает конфиг `DocsAPI.DocEditor`, реализует `callbackUrl`, подписывает JWT, вызывает Command Service | Docs API **8.2.0+** |
| [`doceditor-integration`](skills/doceditor-integration/README.md) | «пример приложения, который можно показать команде», «интегрировать R7-Офис с нашим сервисом с нуля», «демо со списком файлов и редактором» | Генерирует интеграцию редактора с нуля: скелет проекта, UI на официальных компонентах редактора или UI-ките, Docker/nginx/compose и тесты результата — каждый элемент по навыкам `doceditor` и `web-converter` | Docs API **8.2.0+** |
| [`doceditor-plugins`](skills/doceditor-plugins/README.md) | «кнопка в редакторе, вставляющая блок подписи», «действие по правому клику на выделенном тексте», «пункт меню есть, но клик ничего не делает» | Создаёт, исправляет и проверяет плагины для редакторов по [plugin API](https://api.onlyoffice.com/docs/plugins/get-started/overview.md): `config.json` под версии редакторов, команды и их данные, события редактора, пункты контекстного меню и панели инструментов; настраивает проверку типов и офлайн-валидацию | Docs plugin API **10.0.0** |
| [`web-builder`](skills/web-builder/README.md) | «сгенерировать счёт из строки заказа», «заполнить шаблон договора из базы», «сравнить два документа в режиме рецензирования» | Генерирует документы, таблицы, презентации и PDF на сервере через [Document Builder API](https://api.onlyoffice.com/docs/docs-api/additional-api/document-builder-api): пишет скрипт сборки, передаёт данные через `argument`, подписывает запрос, опрашивает по ключу сервера | Docs API **8.2.0+** |
| [`web-converter`](skills/web-converter/README.md) | «конвертировать загруженные docx в PDF», «массовая конвертация csv в xlsx», «почему конвертация падает с -8» | Конвертирует файлы между форматами через [Conversion API](https://api.onlyoffice.com/docs/docs-api/additional-api/conversion-api): проверяет пару форматов, подписывает запрос, опрашивает со стабильным ключом, сопоставляет коды ошибок с причинами | Docs API **8.2.0+** |

Каждый навык — это `SKILL.md`, который агент читает целиком, и папка `references/`, читаемая по
мере необходимости. Навыки `apps-*` и `doceditor-plugins` добавляют `scripts/` (только Node, без
зависимостей); `doceditor-integration` добавляет `templates/`, из которых копирует файлы.
Что выходит в сеть, перечислено в разделе
[Что запускают, отправляют и загружают навыки](#что-запускают-отправляют-и-загружают-навыки).

Контракты серверных API для навыков `doceditor`, `doceditor-integration`, `web-builder` и
`web-converter` — это документация upstream ONLYOFFICE Document Server (Docs API, Document
Builder API, Conversion API на `api.onlyoffice.com`); они описывают API, совместимый с сервером
документов Р7, но не являются проверенными контрактами Р7-Офис. Живая документация API Р7:
[использование API сервера документов](https://support.r7-office.ru/document_server/api-document_server/using-api-document_server/)
и [Conversion API](https://support.r7-office.ru/document_server/api-document_server/using-api-document_server/conversion-api/).

## Установка

### Claude Code

Установите плагин `r7-agent-skill` из маркетплейса `r7-skills` репозитория
[r7-consult/r7-agent-skill](https://github.com/r7-consult/r7-agent-skill); он обновляется через
`/plugin`, а навыки появляются как `r7-agent-skill:apps-embed-sdk`,
`r7-agent-skill:apps-plugin-sdk`, `r7-agent-skill:apps-ui-kit`,
`r7-agent-skill:doceditor`, `r7-agent-skill:doceditor-integration`,
`r7-agent-skill:doceditor-plugins`, `r7-agent-skill:web-builder` и
`r7-agent-skill:web-converter`:

```
/plugin marketplace add r7-consult/r7-agent-skill
/plugin install r7-agent-skill@r7-skills
```

В расширении VS Code введите `/plugins` в чате: добавьте `r7-consult/r7-agent-skill` на вкладке
*Marketplaces*, затем установите `r7-agent-skill` на вкладке *Plugins*.
`/plugin update r7-agent-skill@r7-skills` установит новую версию. Чтобы попробовать локальную
копию без установки: `claude --plugin-dir /path/to/r7-agent-skill`.

### Codex и десктопное приложение ChatGPT

```
codex plugin marketplace add r7-consult/r7-agent-skill
```

Затем установите `r7-agent-skill` из маркетплейса `r7-skills` в списке плагинов.
`codex plugin marketplace upgrade r7-skills` загрузит новую версию.

### GitHub Copilot CLI

Copilot CLI читает тот же маркетплейс, что и Claude Code:

```
copilot plugin marketplace add r7-consult/r7-agent-skill
copilot plugin install r7-agent-skill@r7-skills
```

### Cursor и другие агенты

Склонируйте репозиторий и скопируйте `skills/*` в каталог, который сканирует ваш агент.
`.agents/skills/` в проекте читают Cursor, Codex и Copilot:

```bash
git clone https://github.com/r7-consult/r7-agent-skill
mkdir -p .agents/skills
cp -r r7-agent-skill/skills/* .agents/skills/
```

Или подключите локальный чекаут как плагин Claude Code без установки:
`claude --plugin-dir /path/to/r7-agent-skill`.

Пакета `r7-agent-skill` в npm нет, поэтому `npx r7-agent-skill` не работает: навыки ставятся
только из этого git-репозитория (ветка `main`) или локального чекаута плагина
(`claude --plugin-dir /path/to/r7-agent-skill`).

## Что нужно

- Node 18 или новее — для скриптов навыков.
- Доступ к npm — для проекта плагина или UI-кита, который создаёт агент.
- Рабочее пространство R7 Apps (облако или собственная установка) — для проверки портала,
  встраивания или загрузки плагина. Навыки работают и без него; финальные проверки требуют его.

## Что запускают, отправляют и загружают навыки

Навыки ничего не собирают и не отправляют телеметрию; ни один скрипт не читает и не хранит
учётные данные. Все скрипты работают с локальными файлами и не выходят в сеть, кроме:

- **`apps-embed-sdk/scripts/probe-portal.mjs`** отправляет `HEAD` и `GET` только на портал,
  указанный в командной строке: бандлы SDK, заголовки фреймов трёх страниц SDK, OAuth discovery
  и CSP allow-list. Учётные данные и тело запроса не отправляются.
- **Документация.** Агент читает страницы SDK на `api.onlyoffice.com`, определения типов Embed
  SDK и plugin API редактора на `raw.githubusercontent.com` и, при выборе зависимости, число её
  загрузок на `api.npmjs.org`.
- **`npm install`.** Плагин, приложение с UI-китом, сгенерированная интеграция и плагин
  редактора ставят пакеты из реестра npm. Установку запускает агент в вашем проекте; скрипты
  сами её не делают.
- **`doceditor-integration/templates/scaffold.py`** запускает `npx --yes @onlyoffice/create-app@1.0.0`,
  который скачивает пакет из npm и пишет проект Next.js в указанный каталог. Агент запускает его
  только когда весь стек — Next.js/React/TypeScript.
- **Что вендорит сгенерированная интеграция.** Проект `doceditor-integration` и скрипт
  конвертации `web-converter` берут таблицу форматов из `ONLYOFFICE/document-formats` и пустые
  документы из `ONLYOFFICE/document-templates` на GitHub (сабмодуль или одна загрузка с
  `raw.githubusercontent.com` при установке), а не на каждый запрос. Docker-стек при старте
  скачивает образ `onlyoffice/documentserver` и другие базовые образы.
- **`apps-plugin-sdk/scripts/preview-plugin.mjs`** требует Playwright и его Chromium, которые
  скачивает `npx playwright install chromium`. Скрипт поднимает плагин на Vite-сервере на
  `127.0.0.1` и открывает его в браузере; за пределы машины ничего не уходит.

## Документация

- [Embed SDK](https://api.onlyoffice.com/docspace/javascript-sdk/get-started) ·
  [Plugins SDK](https://api.onlyoffice.com/docspace/plugins-sdk/get-started) ·
  [UI kit](https://api.onlyoffice.com/docspace/ui-kit/getting-started) ·
  [REST API](https://api.onlyoffice.com/docspace/api-backend/get-started/basic-concepts)
- [Docs API](https://api.onlyoffice.com/docs/docs-api/get-started/basic-concepts) ·
  [Document Builder API](https://api.onlyoffice.com/docs/docs-api/additional-api/document-builder-api) ·
  [Conversion API](https://api.onlyoffice.com/docs/docs-api/additional-api/conversion-api) ·
  [Plugins](https://api.onlyoffice.com/docs/plugins/get-started/overview)
- Документация R7-Офис: <https://support.r7-office.ru/>; API сервера документов Р7:
  [использование API](https://support.r7-office.ru/document_server/api-document_server/using-api-document_server/) ·
  [Conversion API](https://support.r7-office.ru/document_server/api-document_server/using-api-document_server/conversion-api/)
- Изменение или добавление навыка: [CONTRIBUTING.md](CONTRIBUTING.md); проверка:
  [TESTING.md](TESTING.md); релиз: [RELEASING.md](RELEASING.md).

## Лицензия

Проект распространяется под **AGPL-3.0-only** (полный текст — [LICENSE](LICENSE)). Фрагменты,
адаптированные из [ONLYOFFICE/agent-skills](https://github.com/ONLYOFFICE/agent-skills)
(коммит `e6a5115`), сохраняют исходную лицензию Apache-2.0: см. [LICENSE-APACHE-2.0](LICENSE-APACHE-2.0)
и атрибуцию в [NOTICE.md](NOTICE.md).
