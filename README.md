# EPGU Bell Free

EPGU Bell Free выгружает уведомления Госуслуг из кабинета одной организации. Хранит их без дублей в SQLite, выгружает в JSON и отдаёт через локальный HTTP API для 1С, Битрикс24 или своего приложения.

**Внедрение и поддержка** · [Telegram @magnMaks](https://t.me/magnMaks) · [yellow444@gmail.com](mailto:yellow444@gmail.com)

- **От 5 000 ₽** - консультация по настройке и импорту уведомлений, КриптоПро/PyCades, CAdES или XSD.
- **От 20 000 ₽** - развёртывание Bell или шлюза EPGU на вашем сервере.
- **От 35 000 ₽** - интеграция под ключ с 1С, Битрикс24, ЕСИА, Госключом или услугами ЕПГУ. Работаем и на субподряде.
- **По запросу** - Bell Multi для нескольких организаций и отдельная коммерческая лицензия на веб-часть EPGU. [Условия и порядок заказа](DISTRIBUTION.md).

**[Скачать Bell Free 0.2.0-rc.5 для Windows (ZIP)](https://github.com/yellow444/epgu-bell/releases/download/v0.2.0-rc.5/EPGU-Bell-Free-0.2.0-rc.5-windows-amd64.zip)** · [Что изменилось и SHA-256](https://github.com/yellow444/epgu-bell/releases/tag/v0.2.0-rc.5)

**[Проверить импорт двух уведомлений без Docker](docs/INTEGRATIONS.md#проверить-обмен-без-госуслуг-и-без-1с)** · Нужен только Python 3.11+ и файлы примера. Первый импорт добавляет две записи, повторный - ноль.

## Полезно? Поставьте звезду на GitHub

[![Звёзды GitHub](https://img.shields.io/github/stars/yellow444/epgu-bell?style=flat&logo=github&label=Stars)](https://github.com/yellow444/epgu-bell#start-of-content)
[![Клонирования и просмотры за 7 дней](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyellow444%2Fepgu%2Ftraffic-badges%2Fepgu-bell.json&cacheSeconds=3600)](https://github.com/yellow444/epgu/tree/traffic-badges)
[![Загрузки ZIP rc.5](https://img.shields.io/github/downloads/yellow444/epgu-bell/v0.2.0-rc.5/EPGU-Bell-Free-0.2.0-rc.5-windows-amd64.zip?label=ZIP%20downloads)](https://github.com/yellow444/epgu-bell/releases/tag/v0.2.0-rc.5)

[Импорт уведомлений в 1С без дублей](https://infostart.ru/1c/articles/2861922/) · [Пример JSON](./examples/snapshot.mock.json)

**Выберите инструмент.** Bell выгружает уведомления для 1С и Битрикс24, [EPGU](https://github.com/yellow444/epgu) предоставляет REST-шлюз с веб-интерфейсом и реестром услуг, а [python-epgu](https://github.com/yellow444/python-epgu) даёт SDK для своего Python-кода.

Для установки на Windows x64 нужен Docker Desktop в режиме Linux containers.
В rc.5 контакт поддержки и предложение о субподряде видны при запуске CLI и в справке.

[API](docs/API.md) · [Пагинация](docs/PAGINATION.md) · [Интеграции](docs/INTEGRATIONS.md) · [Автоматизации](docs/AUTOMATION_RECIPES.md)

## Проверить пакет без учетной записи

Из распакованного ZIP, в отдельном каталоге установки:

```powershell
$demoRoot = Join-Path $env:LOCALAPPDATA ('EPGU Bell Demo ' + [guid]::NewGuid().ToString('N'))
.\tools\epgu-bell-setup.exe Verify
.\tools\epgu-bell-setup.exe Load
.\tools\epgu-bell-setup.exe Initialize --organization-id ORG-DEMO --install-root "$demoRoot"
.\tools\epgu-bell-setup.exe Demo --install-root "$demoRoot"
```

Demo использует только синтетические записи и работает без внешней сети.
Существующие установки не обновляются и не перезаписываются.

Для проверки полного пути готового пакета есть публичный скрипт без зависимостей
от закрытого репозитория. Нужны Python 3.10+, Docker Desktop и распакованный ZIP:

```powershell
$checkRoot = Join-Path $env:LOCALAPPDATA ('Bell Free Check ' + [guid]::NewGuid().ToString('N'))
python examples/check_single_org.py --package C:/Downloads/BellFree --output "$checkRoot"
```

Скрипт проверяет установку, Demo, API и повторный импорт без дублей на двух синтетических уведомлениях.

## Своя организация

Для внешнего сбора настройте отдельную установку с собственным OID и сессией
по [SESSION.md](docs/SESSION.md). Затем используйте команды Collect, StartApi,
Status и Stop; список параметров доступен через `epgu-bell-setup.exe --help`.
Один Collect завершается после сбора. StartApi поднимает локальный API,
автоматического опроса сам не запускает. Порт публикуется на 127.0.0.1.

Настройки и данные по умолчанию находятся в %LOCALAPPDATA%/EPGU Bell.
Для нескольких независимых каталогов передавайте одинаковый --install-root
всем командам своей установки. Free закреплен за одной организацией и контуром
на каталог. Смена контекста отвергается. Multi не включен в Free.

## Получатель данных

[Клиент Python](examples/integrations/import_notifications.py) читает JSON
или локальный API, обходит страницы и сохраняет свою SQLite. Проверяемый
[генератор автоматизаций](examples/automation/README.md) готовит параметры
для Битрикс24, webhook и оповещений. Пример чтения из 1С лежит в
[`BellReader.bsl`](examples/1c/BellReader.bsl).

Файлы session содержат секреты. Снимки и базы могут содержать сообщения.
Не добавляйте их в Git и публичные отчеты. Base64 не шифрует текст.

## Состав и хеши

SHA-256 архива и результаты проверки опубликованы в релизе. Состав и проверка слоёв описаны в [PRIVACY.md](docs/PRIVACY.md).

## Технические границы

Bell Free поставляется бесплатно для одной организации на установку. Исходники
приложения и Multi закрыты. Установщик rc.5 не подписан издателем. Выпуск
предназначен для пилота.

Bell читает уведомления выбранного представления. Для определения статуса
услуги нужно сверяться с источником статусов. Полная история, тела и вложения,
автоматический вход и боевой контур пока не приняты.

### Что проверено

- Готовый rc.5 проверен на имитации ответов для контекста, JSON/Base64,
  повторного приёма, страниц API и сохранности данных при ошибке сессии.
- На предыдущем кандидате с теми же модулями коллектора живая TEST-лента
  дала 66 уведомлений с четырёх страниц. Повторный сбор не добавил дублей.
  Новый живой вход для rc.5 не выполняли.
- Python-клиент проверен на 1005 синтетических записях. Повтор добавил 0.
- На учебной базе 1С первый импорт синтетического снимка добавил две строки,
  повтор добавил 0. Отдельный пример `BellReader.bsl` в 1С не запускался и
  не поставляется в виде EPF/CFE.
- Заготовки Битрикс24, webhook и дайджеста проверены локально без отправки.

[Приёмка](ACCEPTANCE.md) · [Готовность](docs/READINESS.md) · [Вход от физлица и организации, требования ЕСИА и границы интеграций](docs/PLATFORM_COMPATIBILITY.md)

В образе нет исходных py приложения и Multi, но байткод и клиентский
JavaScript допускают обратный анализ. Закрытая поставка не означает
техническую невозможность исследовать реализацию. Ограничение одной
организацией защищает от случайного смешения данных и не является DRM.
