# mediawiki for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for mediawiki 1.47.0-1,
packaged unmodified from the official upstream Docker image.
Official site: https://www.mediawiki.org/
Help / documentation: https://github.com/wikimedia/mediawiki
Source repository: https://github.com/fe2131-art/tos-mediawiki
Publisher: fe2131-art

## Package contents

The submitted package (`mediawiki-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `mediawiki-fe2131art.lang`, `mediawiki-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-mediawiki#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-2.0-or-later licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-mediawiki (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls and sends no data off the NAS by default. MediaWiki's optional pingback — offered in the web installer with the checkbox on by default — would, if left enabled, POST the MediaWiki version, database type, PHP version, operating system, system type, hardware, server software, memory limit, a random installation ID and (since 1.44) the installed-extensions list to https://www.mediawiki.org/beacon (Wikimedia Foundation, processed in the US) shortly after the first page load and monthly thereafter; uncheck the box in the installer to keep it off. See the Wikimedia Foundation pingback privacy statement: https://foundation.wikimedia.org/wiki/MediaWiki_Pingback_Privacy_Statement. External images are off by default; only endpoints configured by the user would be contacted.

## Licence

Upstream licence: GPL-2.0-or-later
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls and sends no data off the NAS by default. MediaWiki's optional pingback — offered in the web installer with the checkbox on by default — would, if left enabled, POST the MediaWiki version, database type, PHP version, operating system, system type, hardware, server software, memory limit, a random installation ID and (since 1.44) the installed-extensions list to https://www.mediawiki.org/beacon (Wikimedia Foundation, processed in the US) shortly after the first page load and monthly thereafter; uncheck the box in the installer to keep it off. See the Wikimedia Foundation pingback privacy statement: https://foundation.wikimedia.org/wiki/MediaWiki_Pingback_Privacy_Statement. External images are off by default; only endpoints configured by the user would be contacted.
