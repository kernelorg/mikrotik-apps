# Contributing

Issues and pull requests are welcome.

Open an issue here for problems with the store file, the app definitions or the
build script. Problems inside an app belong to that app's repository.

## Reporting a problem

Use the issue templates. Include the RouterOS version and board, the
architecture, the image tag and the relevant part of the container log
(`/log/print where topics~"container"`). Remove keys, passwords and public
addresses you do not want to publish.

## Pull requests

- One change per pull request, with a short description of why.
- Run `scripts/build.py --check` before committing app changes.
- Update all four README files (`README.md`, `README.ru.md`, `README.uk.md`,
  `README.pl.md`) when behaviour or settings change.

## Local check

```
pip install pyyaml && python3 scripts/build.py --check
```

CI builds and smoke-tests every pull request.
