# Changelog

## [0.3.0](https://github.com/leandrocp/mdex_gfm/compare/v0.2.0...v0.3.0) (2026-12-29)

### Breaking Changes

- Require Elixir 1.16
- mdex 0.16 needs a parser. To migrate, add `{:mdex_native, "~> 0.5"}` or `{:mdex_pure, "~> 0.1"}` to your deps.

### Features

- **Breaking:** Require Elixir 1.16 in [\#57](https://github.com/leandrocp/mdex_gfm/pull/57)

## [0.2.0](https://github.com/leandrocp/mdex_gfm/compare/v0.1.5...v0.2.0) (2026-01-13)

### Changed
- **Minor breaking change**: Do not enable `tagfilter` anymore to avoid breaking other plugins that inject `<script>` tags.

## 0.1.5 - 2026-01-09

### Changed
- Depend on MDEx >= 0.9.0

## 0.1.4 - 2025-10-09

### Changed
- Add usage-rules.md for LLMs

## 0.1.3 - 2025-10-02

### Changed
- Support MDEx v0.9.2

## 0.1.2 - 2025-09-22

### Changed
- Support MDEx v0.9

## 0.1.1 - 2025-07-29

### Changed
- Remove `:syntax_highlight` options

## 0.1.0 - 2025-07-29

### Added
- Add `MDExGFM.attach/2` attach the plugin to an `MDEx` instance
