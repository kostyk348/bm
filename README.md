<div align="center">

<img src="docs/banner.svg" alt="bm banner" width="1000">

# bm — закладки с тегами

### Поиск закладок по X-Query, fzf-выбор, открытие через xdg-open. Запись — атомарный `.eml` (eml-tag), поиск — header-only scan, без индекса и демонов.

[![CI](https://github.com/kostyk348/bm/actions/workflows/ci.yml/badge.svg)](https://github.com/kostyk348/bm/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/kostyk348/bm?sort=semver&color=blue)](https://github.com/kostyk348/bm/releases)
[![License: MITPA-1.2](https://img.shields.io/badge/license-MITPA--1.2-red.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/rust-2021%20edition-orange)](Cargo.toml)
[![Last commit](https://img.shields.io/github/last-commit/kostyk348/bm?branch=master)](https://github.com/kostyk348/bm/commits/master)

</div>

---


```bash
cargo build --release

bm init ~/.bm
bm add ~/.bm https://github.com/kostyk348/mime-os --tag github --tag mime-os --title "MIME-OS"
bm find ~/.bm 'X-Tag == "vita"'
bm ls ~/.bm
bm tags ~/.bm
bm open ~/.bm 'X-Tag == "github"'    # xdg-open первого результата
bm pick ~/.bm 'X-Tag == "rust"'      # fzf-выбор
```

## Свойства

- Один URL = одна запись (`bm_<sha256 url>`); повторный `add` **сливает** теги
- X-Query: `'X-Tag == "a" AND X-Tag == "b" AND X-Timestamp >= 1700000000'`
- Corruption-proof: header-only scan, tmp+rename атомарность, одна битая запись не рушит остальные
- Построен на [emlbox](https://github.com/kostyk348/mime-os) (MIME-OS)

## Тесты

```bash
cargo test
```
