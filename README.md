# mikrotik-apps

**English** | [Русский](README.ru.md) | [Українська](README.uk.md) | [Polski](README.pl.md)

Custom app store for the RouterOS `/app` menu (RouterOS 7.22+, `container` package,
containers enabled in `/system/device-mode`).

```
/app/settings set app-store-urls="https://raw.githubusercontent.com/kernelorg/mikrotik-apps/main/apps.yaml"
```

## Apps

| App | Architectures | Ports | Set before start |
|-----|---------------|-------|------------------|
| [mosquitto-go-auth](https://github.com/kernelorg/mosquitto-go-auth) | arm64 | 1883, 9001 (WebSockets), 8883 (TLS, off) | `auth_opt_radius_servers`, `auth_opt_radius_secret` in `go_auth_conf` |
| [yggdrasil](https://github.com/kernelorg/mikrotik-yggdrasil) | arm64, arm, x86 | 9001/tcp (inbound peers, off) | `YGG_PEERS` (preset) |
| [mycelium](https://github.com/kernelorg/mikrotik-mycelium) | arm64, arm, x86 | 9651/tcp, 9651/udp | `MYCELIUM_PEERS` (preset) |
| [reticulum](https://github.com/kernelorg/mikrotik-reticulum) | arm64, arm, x86 | 4242/tcp (LAN clients) | `RNS_PEERS` (preset) |
| [caddy-radius](https://github.com/kernelorg/caddy-radius) | arm64, x86 | 80/tcp (HTTP), own LAN address | `RADIUS_SERVER`, `RADIUS_SECRET` |

Environment variables of an installed app:

```
/app/set <app> environment="<service>:<VAR>=<value>,<service>:<VAR>=<value>"
```

Lists inside one value are separated by spaces, because RouterOS separates
variables with commas. Only variables declared in the app YAML reach the container.

## Repository layout

```
apps.yaml           the store file, generated, do not edit
apps/<app>.yaml     one app per file, {{version}} = image tag
sources.yaml        where each app takes its latest release from
scripts/build.py    builds apps.yaml
```

`scripts/build.py` takes the latest GitHub release of every app, checks that the
registry has an image with that tag and the architectures from `sources.yaml`,
substitutes `{{version}}` and joins `apps/*.yaml` into one array.

## Rebuilding apps.yaml

Manual only. Actions → Build app store → Run workflow (`pin` fixes a version,
e.g. `yggdrasil=0.5.15`; `commit` pushes the result to `main`), or locally:

```
pip install pyyaml
GITHUB_TOKEN=$(gh auth token) python3 scripts/build.py
python3 scripts/build.py --pin yggdrasil=0.5.15
python3 scripts/build.py --check
```

## Adding an app

1. `apps/<name>.yaml`: one document with fields from the
   [MikroTik reference](https://manual.mikrotik.com/docs/containers/apps/#yaml-reference),
   `{{version}}` in `image`.
2. An entry in `sources.yaml` (`file`, `release`, `image`, `tag`, `archs`).
3. Rebuild `apps.yaml`.

## License

[MIT](LICENSE).
