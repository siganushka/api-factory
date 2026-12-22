# Changelog

## 1.3.0 (2026-12-22)

### Changed

- Keep the `1.3.x-dev` branch alias so that the whole suite of packages can be released together

### Fixed

- `RequestOptions::__toString()` produced a cache key containing backslashes, which are reserved by PSR-6; since `symfony/cache` 7.4.24 cache keys are validated even when assertions are disabled, so cache lookups could throw `InvalidArgumentException`. The class name is now normalized by replacing `\` with `_`

### Miscellaneous

- Add tests covering clone isolation for resolver extensions and other edge cases
- Add PHP 8.7 to GitHub Actions and use `--testdox` output

> This release has no backward compatibility (BC) breaks.
