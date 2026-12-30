# mikrotik-apps

[English](README.md) | [Русский](README.ru.md) | **Українська** | [Polski](README.pl.md)

Власний магазин застосунків для меню `/app` у RouterOS (RouterOS 7.22+, пакет
`container`, контейнери ввімкнені в `/system/device-mode`).

```
/app/settings set app-store-urls="https://raw.githubusercontent.com/kernelorg/mikrotik-apps/main/apps.yaml"
```

## Застосунки

| Застосунок | Архітектури | Порти | Задати перед запуском |
|------------|-------------|-------|-----------------------|
| [mosquitto-go-auth](https://github.com/kernelorg/mosquitto-go-auth) | arm64 | 1883, 9001 (WebSockets), 8883 (TLS, вимк.) | `auth_opt_radius_servers`, `auth_opt_radius_secret` у `go_auth_conf` |
| [yggdrasil](https://github.com/kernelorg/mikrotik-yggdrasil) | arm64, arm, x86 | 9001/tcp (вхідні піри, вимк.) | `YGG_PEERS` (задані) |
| [mycelium](https://github.com/kernelorg/mikrotik-mycelium) | arm64, arm, x86 | 9651/tcp, 9651/udp | `MYCELIUM_PEERS` (задані) |
| [reticulum](https://github.com/kernelorg/mikrotik-reticulum) | arm64, arm, x86 | 4242/tcp (клієнти LAN) | `RNS_PEERS` (задані) |
| [caddy-radius](https://github.com/kernelorg/caddy-radius) | arm64, x86 | 80/tcp (HTTP), власна адреса в LAN | `RADIUS_SERVER`, `RADIUS_SECRET` |

Змінні оточення встановленого застосунку:

```
/app/set <app> environment="<service>:<VAR>=<value>,<service>:<VAR>=<value>"
```

Списки всередині одного значення розділяються пробілами, бо комою RouterOS
розділяє самі змінні. У контейнер потрапляють лише змінні, оголошені в YAML
застосунку.

## Будова репозиторію

```
apps.yaml           файл магазину, генерується, вручну не редагувати
apps/<app>.yaml     один застосунок на файл, {{version}} = тег образу
sources.yaml        звідки кожен застосунок бере останній реліз
scripts/build.py    збирання apps.yaml
```

`scripts/build.py` бере останній GitHub-реліз кожного застосунку, перевіряє, що в
registry є образ із цим тегом і архітектурами з `sources.yaml`, підставляє
`{{version}}` і склеює `apps/*.yaml` в один масив.

## Перезбирання apps.yaml

Лише вручну. Actions → Build app store → Run workflow (`pin` фіксує версію,
наприклад `yggdrasil=0.5.15`; `commit` пушить результат у `main`), або локально:

```
pip install pyyaml
GITHUB_TOKEN=$(gh auth token) python3 scripts/build.py
python3 scripts/build.py --pin yggdrasil=0.5.15
python3 scripts/build.py --check
```

## Додавання застосунку

1. `apps/<ім'я>.yaml`: один документ із полями з
   [довідника MikroTik](https://manual.mikrotik.com/docs/containers/apps/#yaml-reference),
   `{{version}}` в `image`.
2. Запис у `sources.yaml` (`file`, `release`, `image`, `tag`, `archs`).
3. Перезберіть `apps.yaml`.

## Ліцензія

[MIT](LICENSE).
