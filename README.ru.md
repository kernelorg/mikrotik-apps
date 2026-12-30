# mikrotik-apps

[English](README.md) | **Русский** | [Українська](README.uk.md) | [Polski](README.pl.md)

Собственный магазин приложений для меню `/app` в RouterOS (RouterOS 7.22+, пакет
`container`, контейнеры включены в `/system/device-mode`).

```
/app/settings set app-store-urls="https://raw.githubusercontent.com/kernelorg/mikrotik-apps/main/apps.yaml"
```

## Приложения

| Приложение | Архитектуры | Порты | Задать перед запуском |
|------------|-------------|-------|-----------------------|
| [mosquitto-go-auth](https://github.com/kernelorg/mosquitto-go-auth) | arm64 | 1883, 9001 (WebSockets), 8883 (TLS, выкл.) | `auth_opt_radius_servers`, `auth_opt_radius_secret` в `go_auth_conf` |
| [yggdrasil](https://github.com/kernelorg/mikrotik-yggdrasil) | arm64, arm, x86 | 9001/tcp (входящие пиры, выкл.) | `YGG_PEERS` (заданы) |
| [mycelium](https://github.com/kernelorg/mikrotik-mycelium) | arm64, arm, x86 | 9651/tcp, 9651/udp | `MYCELIUM_PEERS` (заданы) |
| [reticulum](https://github.com/kernelorg/mikrotik-reticulum) | arm64, arm, x86 | 4242/tcp (клиенты LAN) | `RNS_PEERS` (заданы) |
| [caddy-radius](https://github.com/kernelorg/caddy-radius) | arm64, x86 | 80/tcp (HTTP), свой адрес в LAN | `RADIUS_SERVER`, `RADIUS_SECRET` |

Переменные окружения установленного приложения:

```
/app/set <app> environment="<service>:<VAR>=<value>,<service>:<VAR>=<value>"
```

Списки внутри одного значения разделяются пробелами, потому что запятой RouterOS
разделяет сами переменные. В контейнер попадают только переменные, объявленные в
YAML приложения.

## Устройство репозитория

```
apps.yaml           файл магазина, генерируется, руками не править
apps/<app>.yaml     одно приложение на файл, {{version}} = тег образа
sources.yaml        откуда каждое приложение берёт последний релиз
scripts/build.py    сборка apps.yaml
```

`scripts/build.py` берёт последний GitHub-релиз каждого приложения, проверяет, что
в registry есть образ с этим тегом и архитектурами из `sources.yaml`, подставляет
`{{version}}` и склеивает `apps/*.yaml` в один массив.

## Пересборка apps.yaml

Только вручную. Actions → Build app store → Run workflow (`pin` фиксирует версию,
например `yggdrasil=0.5.15`; `commit` пушит результат в `main`), или локально:

```
pip install pyyaml
GITHUB_TOKEN=$(gh auth token) python3 scripts/build.py
python3 scripts/build.py --pin yggdrasil=0.5.15
python3 scripts/build.py --check
```

## Добавление приложения

1. `apps/<имя>.yaml`: один документ с полями из
   [справочника MikroTik](https://manual.mikrotik.com/docs/containers/apps/#yaml-reference),
   `{{version}}` в `image`.
2. Запись в `sources.yaml` (`file`, `release`, `image`, `tag`, `archs`).
3. Пересоберите `apps.yaml`.

## Лицензия

[MIT](LICENSE).
