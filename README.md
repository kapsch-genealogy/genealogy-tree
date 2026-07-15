# Kapsch Family Tree Viewer

[![Public Tree](https://img.shields.io/badge/public-tree-blue?logo=github)](https://kapsch-genealogy.github.io/genealogy-tree/)
![People](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/kapsch-genealogy/genealogy-tree/main/badges/people.json)
![Generations](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/kapsch-genealogy/genealogy-tree/main/badges/generations.json)

[![Python 3.14+](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](https://github.com/kapsch-genealogy/genealogy-tree/blob/main/pyproject.toml)
[![CI](https://github.com/kapsch-genealogy/genealogy-tree/actions/workflows/ci-python-zensical.yml/badge.svg?branch=main)](https://github.com/kapsch-genealogy/genealogy-tree/actions/workflows/ci-python-zensical.yml)
[![Links](https://github.com/kapsch-genealogy/genealogy-tree/actions/workflows/links.yml/badge.svg?branch=main)](https://github.com/kapsch-genealogy/genealogy-tree/actions/workflows/links.yml)
[![Dependabot](https://img.shields.io/badge/Dependabot-enabled-brightgreen.svg)](https://github.com/kapsch-genealogy/genealogy-tree/security)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> Kapsch family tree viewer.

## Where to start

- **Browse the public tree:**
  View the redacted public tree at
  <https://kapsch-genealogy.github.io/genealogy-tree/viewer/gedcom-viewer.html>

- **Documentation:**
  View the docs at
  <https://kapsch-genealogy.github.io/genealogy-tree/>

- **GEDCOM source data:**
  See the GEDCOM files in `ged/`.
  Do not publish raw GEDCOM files directly unless they have been reviewed
  for living/private individuals.
  To make edits to the data, contact Steve Kapsch or Denise Case.

## Developer

```shell
uv self update
uv python pin 3.14
uv lock --upgrade
uv sync --extra docs
```

## Examples

![Figure 1](./docs/images/Figure_1.png)

![Figure 2](./docs/images/Figure_2.png)

## Project Documentation

Additional documentation:

[docs/index.md](docs/index.md)

## Citation

[CITATION.cff](./CITATION.cff)

## License

[MIT](./LICENSE)
