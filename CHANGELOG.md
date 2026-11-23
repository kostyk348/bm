# Changelog

Формат: [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/),
версии — [SemVer](https://semver.org/lang/ru/).

Записи собраны из `git log` между тегами; каждый пункт — ссылка на коммит.
Merge-коммиты в список не попадают.

## [Unreleased]

Изменения после тега `v0.1.0` (2026-08-13).

### Добавлено

- README: баннер и шапка в стиле CapsuleCraft
  ([8004edc](https://github.com/kostyk348/bm/commit/8004edc),
  [1574aa3](https://github.com/kostyk348/bm/commit/1574aa3)).
- GitHub Actions: сборка и прогон тестов
  ([e9caa47](https://github.com/kostyk348/bm/commit/e9caa47),
  [1f712f4](https://github.com/kostyk348/bm/commit/1f712f4)).

### Исправлено

- `bm ls` (и `bm pick` без запроса) падал с `bad clause (empty value):
  X-Record-ID != ""`: язык запросов не принимает пустые значения, а «все
  записи» запрашивались именно так. Теперь список берётся через `tagdb::scan`
  (`bm::list`), добавлен тест на запись без тегов.
- CI: гоняется `cargo test`, а не только `cargo build`
  ([8bf8368](https://github.com/kostyk348/bm/commit/8bf8368)).
- Тест-модуль: `use std::path::PathBuf`, без него `cargo test` не собирался
  ([7c658ec](https://github.com/kostyk348/bm/commit/7c658ec)).

## [0.1.0] — 2026-08-13

Первый выпуск: закладки с тегами на eml-tag поверх `emlbox` (MIME-OS).

### Добавлено

- `bm init/add/find/ls/tags/open/pick`: X-Query поиск по заголовкам,
  fzf-выбор, `xdg-open`; одна запись на URL (`bm_<sha256 url>`), повторный
  `add` сливает теги; атомарная запись tmp+rename, header-only scan
  ([f80d464](https://github.com/kostyk348/bm/commit/f80d464)).
- Бейджи и форматирование README
  ([8c9bbca](https://github.com/kostyk348/bm/commit/8c9bbca)).

[Unreleased]: https://github.com/kostyk348/bm/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/kostyk348/bm/releases/tag/v0.1.0
