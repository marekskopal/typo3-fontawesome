# Changelog

All notable changes to `ms_fontawesome` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.3] - 2026-12-13

### Added

- TYPO3 v14 extension metadata in `composer.json`: the description is prefixed with the extension title ("Font Awesome - …"), which TYPO3 v14 uses as the extension title, and `extra.typo3/cms` now carries `version` and `Package.providesPackages` in place of the deprecated `ext_emconf.php`.
- GitHub Actions CI workflow running PHPStan and PHPCS, aligned with `typo3-mcp-server`: PHPStan runs on PHP 8.2/8.4 against both TYPO3 ^13.4 and ^14.3, plus a `composer audit` job that fails on any published advisory against a resolved dependency.
- `.gitattributes` that normalises line endings and excludes development files (`.github`, `CLAUDE.md`, PHPStan/PHPCS configuration) from distribution archives.

### Changed

- Development dependencies updated (PHPStan ^2.4, PHPUnit ^12.5, slevomat/coding-standard ^8.32, shipmonk/phpstan-rules ^4.4 and related PHPStan extensions).

### Fixed

- `ext_emconf.php` and `composer.json` (`extra.typo3/cms.version`) declare version 1.1.2, matching the latest release; they still said 1.0.0.

### Security

- Minimum TYPO3 version raised to 13.4.40 / 14.3.12, because TYPO3 13.4.39 / 14.3.11 and older are affected by published security advisories.

## [1.1.2] - 2026-04-25

### Changed

- TYPO3 v14 support now requires the 14.3 LTS release (`^13.4 || ^14.3`).

### Fixed

- Stylesheets are now loaded with `<link rel="preload" as="style">` and switched to `rel="stylesheet"` once loaded, replacing the previous `media="print"` swap. A stylesheet that was already fetched (e.g. from the browser cache) before the `load` handler was attached is switched immediately, so icons no longer stay unstyled.

## [1.1.1] - 2026-01-27

### Added

- Extension icon (`Resources/Public/Icons/Extension.svg`).

## [1.1.0] - 2025-12-24

### Added

- TYPO3 v14 support — `composer.json` accepts `^13.4 || ^14.0` and `ext_emconf.php` 13.4.0–14.4.99.

### Fixed

- The CSP nonce for the inline loader script is now consumed for the `script-src-elem` directive.

## [1.0.1] - 2025-12-07

### Fixed

- CSP nonce lookup uses TYPO3's `ConsumableNonce` request attribute (`consumeInline()`) instead of `ConsumableString`, so the inline loader script receives a valid nonce.

## [1.0.0] - 2025-09-15

Initial release.

### Added

- `FontAwesomeEventListener` (on `BeforeStylesheetsRenderingEvent`) that adds Font Awesome stylesheets to the page header in an asynchronous, non-blocking way: each stylesheet is loaded with `media="print"` and switched to `media="all"` by a small inline script once loaded, with a CSP nonce when one is available.
- Site Set / static TypoScript template **Font Awesome** (`Configuration/Sets/FontAwesome`) with the `plugin.tx_msfontawesome.settings.fontSrc` list of stylesheet URLs, defaulting to Font Awesome 7.0.1 from cdnjs.

### Requirements

- PHP 8.2 or newer.
- TYPO3 13.4 LTS.

[1.1.3]: https://github.com/marekskopal/typo3-fontawesome/releases/tag/v1.1.3
[1.1.2]: https://github.com/marekskopal/typo3-fontawesome/releases/tag/v1.1.2
[1.1.1]: https://github.com/marekskopal/typo3-fontawesome/releases/tag/v1.1.1
[1.1.0]: https://github.com/marekskopal/typo3-fontawesome/releases/tag/v1.1.0
[1.0.1]: https://github.com/marekskopal/typo3-fontawesome/releases/tag/v1.0.1
[1.0.0]: https://github.com/marekskopal/typo3-fontawesome/releases/tag/v1.0.0
