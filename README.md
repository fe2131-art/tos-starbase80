# starbase80 for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for starbase80 1.6.7,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/notclickable-jordan/starbase-80
Help / documentation: https://github.com/notclickable-jordan/starbase-80
Source repository: https://github.com/fe2131-art/tos-starbase80
Publisher: fe2131-art

## Package contents

The submitted package (`starbase80-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `starbase80-fe2131art.lang`, `starbase80-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-starbase80#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-starbase80 (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the server itself sends nothing anywhere and there is no telemetry. Your browser loads an icon from cdn.jsdelivr.net only if your config.json uses a Dashboard Icons name, a selfh.st name (selfhst- prefix) or a Material Design name (mdi- prefix), and loads any absolute icon URL you put in the config. The seeded example uses no external icon. Links open only when clicked. config.json and your icons stay in the app data folder only. Root-start exemption: the entrypoint wrapper must seed config.json in the app data folder and hand the page-build and nginx folders to the image's node user (1000), then drops to user 1000 with setpriv for the build and nginx itself

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the server itself sends nothing anywhere and there is no telemetry. Your browser loads an icon from cdn.jsdelivr.net only if your config.json uses a Dashboard Icons name, a selfh.st name (selfhst- prefix) or a Material Design name (mdi- prefix), and loads any absolute icon URL you put in the config. The seeded example uses no external icon. Links open only when clicked. config.json and your icons stay in the app data folder only.
