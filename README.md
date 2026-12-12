# foliospace for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for foliospace 1.15,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/funland/foliospace-Library
Help / documentation: https://github.com/funland/foliospace-Library/blob/v1.15/COMPOSE-QUICKSTART.md
Source repository: https://github.com/fe2131-art/tos-foliospace
Publisher: fe2131-art

## Package contents

The submitted package (`foliospace-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `foliospace-fe2131art.lang`, `foliospace-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-foliospace#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-foliospace (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this server sends nothing to the developers and there is no telemetry; the catalog, reading progress, favorites, notes, profiles, access token hash and your media files stay in the app data folder on this NAS only. Game cover matching against Libretro thumbnails (thumbnails.libretro.com) is enabled by default for game libraries and requests cover artwork by game title; it can be turned off in the game catalog settings. Movie and TV metadata matching through TMDB stays off until you configure your own TMDB API Read Access Token, and optional Hasheous hash-based game metadata lookup is opt-in. No shared API key is shipped with this package. Root-start exemption: The upstream image has no USER: its entrypoint chowns the config folder to the foliospace user (100:101) on every start and then drops privileges to that user with su-exec before starting the server. Running as 100:101 would skip the chown and could leave the app data config folder unwritable. No privileged mode, extra capabilities or docker socket are used.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this server sends nothing to the developers and there is no telemetry; the catalog, reading progress, favorites, notes, profiles, access token hash and your media files stay in the app data folder on this NAS only. Game cover matching against Libretro thumbnails (thumbnails.libretro.com) is enabled by default for game libraries and requests cover artwork by game title; it can be turned off in the game catalog settings. Movie and TV metadata matching through TMDB stays off until you configure your own TMDB API Read Access Token, and optional Hasheous hash-based game metadata lookup is opt-in. No shared API key is shipped with this package.
