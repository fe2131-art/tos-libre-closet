# libre-closet for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for libre-closet 0.6,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/lazztech/libre-closet
Help / documentation: https://github.com/lazztech/libre-closet
Source repository: https://github.com/fe2131-art/tos-libre-closet
Publisher: fe2131-art

## Package contents

The submitted package (`libre-closet-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `libre-closet-fe2131art.lang`, `libre-closet-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-libre-closet#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GNU Affero General Public License v3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-libre-closet (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry and no update check. When the user opens the weather forecast on the outfit calendar, the app sends the location's latitude and longitude to api.open-meteo.com (forecast, no API key) and nominatim.openstreetmap.org (place label, User-Agent LibreCloset); no account or personal data is sent, and the calls happen only on that user action. The web UI loads a logo image from cdn.hugeicons.com. No external database or service is required; SQLite and local file storage are used by default.

## Licence

Upstream licence: GNU Affero General Public License v3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry and no update check. When the user opens the weather forecast on the outfit calendar, the app sends the location's latitude and longitude to api.open-meteo.com (forecast, no API key) and nominatim.openstreetmap.org (place label, User-Agent LibreCloset); no account or personal data is sent, and the calls happen only on that user action. The web UI loads a logo image from cdn.hugeicons.com. No external database or service is required; SQLite and local file storage are used by default.
