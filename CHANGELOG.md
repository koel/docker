# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Since this docker image only has one tag which is `latest`, there are no versions. However we'll write changes with the date at which they occured.

## Unreleased
### Added
- The compose files now run background jobs on Redis and [Reverb](https://reverb.laravel.com) for live updates and the remote controller, each in its own container from the same image (`command: queue`, `command: reverb`). Koel and the queue share new `artifacts` and `cache` volumes. If you update your copy of these files, fill in the new `<reverb_app_key>` and `<reverb_app_secret>`. See [Background jobs and live updates](README.md#background-jobs-and-live-updates). Existing setups keep working as they are.
- The image now includes the `redis` PHP extension, and Apache forwards `/app/` and `/apps/` to a `reverb` container when there is one. The `pcntl` extension is included too, but only the `queue` and `reverb` containers load it.

### Fixed
- On Linux, Koel can now write to a mounted `.env` that belongs to your own user. Before, it couldn't save `APP_KEY` there and stopped, even with the right group and permissions.

## 2026-12-26
### Fixed
- The Docker Compose files now keep `.env`, and with it `APP_KEY`, when the container is recreated. Before, recreating the container or updating the image made a new `APP_KEY`, and Koel failed with "The MAC is invalid" (koel/koel#3140). Run `touch .env` next to the compose file before the first `docker compose up`; on Linux, also run `sudo chgrp 33 .env && chmod 660 .env` so that the container can write to it. If Koel already runs from an older copy of these files, first copy its `.env` out with `docker compose -f docker-compose.mysql.yml cp koel:/var/www/html/.env .env` (or the PostgreSQL file). If you set `APP_KEY` in the compose file instead, keep it there and just create an empty `.env`. If you already hit the error, look for the old `APP_KEY` in a backup or an old container and put it back in `.env`, or in the compose file if you set it there. Only if it is lost, start again with an empty database.
- Koel now waits until the database is ready, so a slow first start of the database no longer makes Koel exit.

### Removed
- `sql/init.sql`, which nothing used.

## 2026-10-28
### Fixed
- Database migrations now run on container start when Koel is configured through environment variables (with `APP_KEY` set) instead of a mounted `.env` file. Before, the start-up script skipped them, so upgrading could leave the database out of date and Koel showing a 500 error (koel/koel#3040).

## 2026-09-09
### Fixed
- Koel now creates the manifests (the files that let you install Koel as an app) at `/manifest.json` and `/manifest-remote.json`. The `start_url` value comes from `APP_URL`. The name comes from your custom name on Koel Plus. Before this change, the files held a placeholder address `https://your.koel.host`. You do not have to edit or bind-mount the file. To keep a manifest that you wrote, bind-mount it over `/var/www/html/public/manifest.json`, and Koel serves your file instead.

## 2026-05-22
### Fixed
- ⚠ Image storage path moved to follow koel/koel#2479. If you're upgrading from a previous release, update your `docker-compose.yml` so the `image_storage` volume binds to `/var/www/html/storage/app/public/images` instead of `/var/www/html/public/img/storage`. Existing data in your `image_storage` volume / host bind transfers over automatically when you switch the mount point — files inside the volume don't move, only the mount path inside the container does.
- Apache now follows symlinks under the document root, fixing the `Symbolic link not allowed or link target not accessible: /var/www/html/public/storage` error introduced when the new image path was symlinked.

> ⚠ **Heads-up if you already upgraded to a 9.3.x image before this fix.** koel/koel's `koel:init` ran a one-time `migrateLegacyImages` step that *moved* files (destructive) from `public/img/storage/` into the in-container `storage/app/public/images/`. On Docker that target was ephemeral, so the files were wiped on the next image pull and your `image_storage` volume / host bind is now empty. There's nothing this fix can do to recover that — restore from backup if you have one, or let koel re-fetch album / artist art from your source media on the next scan.

## 2022-04-15
### Changed
- ⚠ BREAKING CHANGE: Image name has changed, it is now [`phanan/koel`](https://hub.docker.com/r/phanan/koel) instead of `hyzual/koel`.
- Koel: 5.1.13 -> 5.1.14

## 2022-03-10
### Changed
- Bump PHP version to 7.4.28

## 2022-01-18
### Changed
- Koel: 5.1.12 -> 5.1.13

## 2021-12-30
### Changed
- Koel: 5.1.8 -> 5.1.12
- Bump PHP version to 7.4.27

## 2021-11-08
### Changed
- Koel: 5.1.5 -> 5.1.8
- Bump PHP version to 7.4.25
- Bump ffmpeg version to 4.1.8

## 2021-09-27
### Changed
- Bump PHP version to 7.4.24

## 2021-09-07
### Changed
- Bump PHP version to 7.4.23

## 2021-08-29
### Changed
- Bump PHP version to 7.4.22

### Fixed
- Fixed a bug that prevented transcoding songs whose path had non-ascii characters in them. Thanks to [glynnt](https://github.com/glynnt) !

## 2021-07-27
### Changed
- Bump PHP version to 7.4.21
- Bump to Koel v5.1.5

## 2021-06-07
### Changed
- Bump PHP version to 7.4.20

## 2021-05-22
### Added
- Support of PostgreSQL

### Changed
- Bump to Koel v5.1.4
