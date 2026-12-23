# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.11] - 2026-12-23

### Changed

- Base image updated to `bfren/nginx-php`
  [10.0.11](https://github.com/bfren/docker-nginx-php/blob/v10.0.11/CHANGELOG.md), which includes `tzdata`, so setting
  `BF_TZ` no longer needs network access when the container starts. The nginx and PHP versions are unchanged.

## [3.0.10] - 2026-12-21

### Security

- PHP updated to [8.3.38](https://www.php.net/ChangeLog-8.php#8.3.38),
  [8.4.29](https://www.php.net/ChangeLog-8.php#8.4.29) and [8.5.14](https://www.php.net/ChangeLog-8.php#8.5.14), which
  each fix 15 vulnerabilities. These images move to Alpine 3.25.
- The PHP 8.2 images still have PHP 8.2.35, without the 12 security fixes in 8.2.36 or the 15 in 8.2.37 - when this
  version was released, Alpine 3.22 had neither. Use PHP 8.3 or later to get them. PHP 8.2 security support ends on
  2026-12-31.
- Base image updated to `bfren/nginx-php`
  [10.0.10](https://github.com/bfren/docker-nginx-php/blob/v10.0.10/CHANGELOG.md), which stops anything running as
  `www`, such as a vulnerable PHP application, from using nginx to become root in the container. It also fixes the
  hourly clean-up of old PHP sessions, and moves to Nushell 0.118.0.

## [3.0.9] - 2026-12-16

### Security

- Base image updated to `bfren/nginx-php`
  [10.0.9](https://github.com/bfren/docker-nginx-php/blob/v10.0.9/CHANGELOG.md), which updates nginx to 1.30.9 for PHP 8.3,
  8.4 and 8.5, fixing six vulnerabilities. It also fixes a use-after-free in BusyBox `awk` (CVE-2026-38753) in every
  image.
- The PHP 8.2 images do not have the fixes in nginx 1.30.9, or the 12 security fixes in PHP 8.2.36 - when this version
  was released, Alpine 3.22 had neither. Use PHP 8.3 or later to get them.

## [3.0.8] - 2026-12-09

### Changed

- Baïkal updated to 0.13.1.
- Base image updated to `bfren/nginx-php`
  [10.0.8](https://github.com/bfren/docker-nginx-php/blob/v10.0.8/CHANGELOG.md), which moves to `bfren/nginx` 9.1.1.

## [3.0.7] - 2026-12-06

### Changed

- Base image updated to `bfren/nginx-php`
  [10.0.7](https://github.com/bfren/docker-nginx-php/blob/v10.0.7/CHANGELOG.md), which moves to `bfren/nginx` 9.1.0
  and `bfren/alpine-s6` 7.1.0.

## [3.0.6] - 2026-12-03

### Changed

- Base image updated to `bfren/nginx-php`
  [10.0.6](https://github.com/bfren/docker-nginx-php/blob/v10.0.6/CHANGELOG.md), which updates nginx to 1.30.8 for
  PHP 8.3, 8.4 and 8.5.

## [3.0.5] - 2026-11-25

### Added

- `docker-compose.yml` - the Quickstart example as a file you can copy.

### Changed

- Base image updated to `bfren/nginx-php` 10.0.5, which moves to `bfren/nginx` 9.0.4 and `bfren/alpine-s6` 7.0.3 -
  see the [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).

### Fixed

- README: the Quickstart is now numbered steps, and upgrading from `/specific` is now a list of steps.

## [3.0.4] - 2026-11-20

### Changed

- Base image updated to `bfren/nginx-php` 10.0.4, which updates PHP to 8.3.37, 8.4.28 and 8.5.13 - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).

## [3.0.3] - 2026-11-18

### Changed

- Base image updated to `bfren/nginx-php` 10.0.3, which moves to `bfren/nginx` 9.0.3 and nginx 1.30.7 - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).

## [3.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/nginx-php` 10.0.2, which moves to `bfren/nginx` 9.0.2 and Nushell 0.117.0 - your own
  Nushell scripts may need changes - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).

### Security

- The Baikal download is checked against its SHA-256 hash before it is installed, so the build fails if the file
  has been changed.

## [3.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/nginx-php` 10.0.1, which moves to Alpine 3.22.8 and 3.24.4 (with security fixes) and
  rebuilds BusyBox, figlet and Nushell - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).

## [3.0.0] - 2026-11-05

### Changed

- **Breaking:** base image updated to `bfren/nginx-php` 10.0.0 - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

[3.0.11]: https://github.com/bfren/docker-baikal/compare/v3.0.10...v3.0.11
[3.0.10]: https://github.com/bfren/docker-baikal/compare/v3.0.9...v3.0.10
[3.0.9]: https://github.com/bfren/docker-baikal/compare/v3.0.8...v3.0.9
[3.0.8]: https://github.com/bfren/docker-baikal/compare/v3.0.7...v3.0.8
[3.0.7]: https://github.com/bfren/docker-baikal/compare/v3.0.6...v3.0.7
[3.0.6]: https://github.com/bfren/docker-baikal/compare/v3.0.5...v3.0.6
[3.0.5]: https://github.com/bfren/docker-baikal/compare/v3.0.4...v3.0.5
[3.0.4]: https://github.com/bfren/docker-baikal/compare/v3.0.3...v3.0.4
[3.0.3]: https://github.com/bfren/docker-baikal/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/bfren/docker-baikal/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/bfren/docker-baikal/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/bfren/docker-baikal/compare/v2.0.7...v3.0.0
