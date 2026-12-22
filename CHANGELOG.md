# Changelog

All notable changes to `filament-select-with-lazy-loading` will be documented in this file.

## v0.2.3 - 2026-12-22

### What's Changed

- Fix the empty dropdown when using paginated, searchable relationships on Filament 5.12 and later, while preserving Filament 4 and 5 compatibility.
- Add regression coverage for first-page options, ordinary selects, and empty pagination results.

Thanks to @rahulhaque for reporting and identifying the native option-loading method in #13.

**Full Changelog**: https://github.com/MrPunyapal/filament-infinite-select/compare/v0.2.2...v0.2.3

## v0.2.2 - 2026-11-25

### What's Changed

- Fix the release changelog job by pinning the updater to a version that uses PHP 8.5.

**Full Changelog**: https://github.com/MrPunyapal/filament-infinite-select/compare/v0.2.1...v0.2.2

## 0.2.1 - 2026-11-25

- Add PHP 8.6 to the CI test matrix for Filament 5.

## 0.2.0 - 2026-08-24

- Rename `getOptionsWithPaginationUsing()` to `getPaginatedOptionsUsing()` and `hasOptionsWithPagination()` to `hasPaginatedOptions()`, matching Filament's setter and getter pairing. The old names remain as deprecated aliases.
- Inject a computed `$page` parameter (1-based) into the pagination closure, so Laravel's `paginate($limit, ['*'], 'page', $page)` can be used directly.
- Add a "Pagination types" documentation page covering offset, `paginate()`, `cursorPaginate()`, and remote API styles.

## 0.1.1 - 2026-08-24

- Declare `illuminate/contracts` requirement explicitly (`^11.28|^12.0|^13.0`)
- Add documentation site built with docsmith (source in `md/`, published via GitHub Pages)
- Rewrite README and documentation pages
- Fix test suite failing on environments without a coverage driver by removing the unconditional coverage config from `phpunit.xml.dist`
- Modernize the CI matrix: PHP 8.3 / 8.4 against Filament 5.x, plus Filament 4.x and Windows jobs

## 0.1.0 - 2026-08-24

Initial release.

- `InfiniteSelect` form component extending Filament's `Select` with offset-based lazy loading
- Configurable pagination: `perPage()`, `preloadFirstPage()`, `searchDebounce()`, `scrollThreshold()`
- Options provided via `getOptionsWithPaginationUsing()` closure receiving `$offset`, `$limit`, `$search` / `$query` (plus standard Filament injection)
- Alpine component ships as a registered Filament asset (`x-load`), works in panels and headless Livewire forms
- Supports single and multiple selection, server-side search with debouncing
- Scroll position restore, error/loading states, observer cleanup on teardown
- Nested `Arrayable` results converted automatically
- Requires PHP 8.2+, Filament v4 or v5

**Note:** after installing or updating, run `php artisan filament:assets` to publish the JavaScript asset.
