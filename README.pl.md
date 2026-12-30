# mikrotik-apps

[English](README.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | **Polski**

Własny sklep z aplikacjami dla menu `/app` w RouterOS (RouterOS 7.22+, pakiet
`container`, kontenery włączone w `/system/device-mode`).

```
/app/settings set app-store-urls="https://raw.githubusercontent.com/kernelorg/mikrotik-apps/main/apps.yaml"
```

## Aplikacje

| Aplikacja | Architektury | Porty | Ustaw przed startem |
|-----------|--------------|-------|---------------------|
| [mosquitto-go-auth](https://github.com/kernelorg/mosquitto-go-auth) | arm64 | 1883, 9001 (WebSockets), 8883 (TLS, wył.) | `auth_opt_radius_servers`, `auth_opt_radius_secret` w `go_auth_conf` |
| [yggdrasil](https://github.com/kernelorg/mikrotik-yggdrasil) | arm64, arm, x86 | 9001/tcp (peery przychodzące, wył.) | `YGG_PEERS` (ustawione) |
| [mycelium](https://github.com/kernelorg/mikrotik-mycelium) | arm64, arm, x86 | 9651/tcp, 9651/udp | `MYCELIUM_PEERS` (ustawione) |
| [reticulum](https://github.com/kernelorg/mikrotik-reticulum) | arm64, arm, x86 | 4242/tcp (klienci LAN) | `RNS_PEERS` (ustawione) |
| [caddy-radius](https://github.com/kernelorg/caddy-radius) | arm64, x86 | 80/tcp (HTTP), własny adres w LAN | `RADIUS_SERVER`, `RADIUS_SECRET` |

Zmienne środowiskowe zainstalowanej aplikacji:

```
/app/set <app> environment="<service>:<VAR>=<value>,<service>:<VAR>=<value>"
```

Listy w jednej wartości oddziela się spacjami, bo przecinkiem RouterOS oddziela
same zmienne. Do kontenera trafiają tylko zmienne zadeklarowane w YAML aplikacji.

## Struktura repozytorium

```
apps.yaml           plik sklepu, generowany, nie edytować ręcznie
apps/<app>.yaml     jedna aplikacja na plik, {{version}} = tag obrazu
sources.yaml        skąd każda aplikacja bierze najnowsze wydanie
scripts/build.py    budowanie apps.yaml
```

`scripts/build.py` bierze najnowsze wydanie GitHub każdej aplikacji, sprawdza, czy
rejestr ma obraz z tym tagiem i architekturami z `sources.yaml`, podstawia
`{{version}}` i łączy `apps/*.yaml` w jedną tablicę.

## Przebudowa apps.yaml

Tylko ręcznie. Actions → Build app store → Run workflow (`pin` ustala wersję,
np. `yggdrasil=0.5.15`; `commit` wypycha wynik do `main`), albo lokalnie:

```
pip install pyyaml
GITHUB_TOKEN=$(gh auth token) python3 scripts/build.py
python3 scripts/build.py --pin yggdrasil=0.5.15
python3 scripts/build.py --check
```

## Dodawanie aplikacji

1. `apps/<nazwa>.yaml`: jeden dokument z polami z
   [dokumentacji MikroTik](https://manual.mikrotik.com/docs/containers/apps/#yaml-reference),
   `{{version}}` w `image`.
2. Wpis w `sources.yaml` (`file`, `release`, `image`, `tag`, `archs`).
3. Przebuduj `apps.yaml`.

## Licencja

[MIT](LICENSE).
