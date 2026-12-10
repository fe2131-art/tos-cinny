# cinny for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for cinny 5.0.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/cinnyapp/cinny
Help / documentation: https://cinny.in/
Publisher: fe2131-art

## Package contents

The submitted package (`cinny-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `cinny-fe2131art.lang`, `cinny-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the browser connects to the chosen Matrix homeserver (default matrix.org; the list also offers mozilla.org and unredacted.org, and custom homeservers are allowed), sending login credentials and messages there; featured/explore content in config/config.json may query the listed servers and communities through the homeserver. The administrator can change this in config/config.json in the app data folder. Root-start exemption: the official ajbura/cinny image declares no user and its nginx master process starts as root by default (workers drop to the nginx user, uid 101, and it binds port 80); the wrapper also needs root to seed and apply config/config.json

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the browser connects to the chosen Matrix homeserver (default matrix.org; the list also offers mozilla.org and unredacted.org, and custom homeservers are allowed), sending login credentials and messages there; featured/explore content in config/config.json may query the listed servers and communities through the homeserver. The administrator can change this in config/config.json in the app data folder.
