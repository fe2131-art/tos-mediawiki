# MediaWiki for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[MediaWiki](https://github.com/wikimedia/mediawiki)
— the wiki software that runs Wikipedia — for
TerraMaster NAS devices running TOS 7.0+.

Single container (Apache) with the SQLite
database option, so no external database is
needed. Configuration (`LocalSettings.php`),
uploaded images and the SQLite database live in
the app folder. Packaged from the official Docker
Hub image, `mediawiki:1.47.0` (amd64 + arm64).

## License

MediaWiki is released under the
**GPL-2.0-or-later** license; see
`upstream-LICENSE.txt`.

## First run

Open the app immediately after installing and run
the web installer: choose SQLite, create the
administrator account, then download the generated
`LocalSettings.php` and place it in the app
folder's `config/` directory (the wiki starts
without a restart). Until the installer is
finished, anyone who can reach the app could set
it up first. SQLite suits small wikis; file
uploads are disabled by default and extensions
cannot be added. WARNING: the connection is
unencrypted HTTP, so use it only on a trusted LAN
and never expose it to the internet. The first
download is about 354 MB.

## Package contents

The submitted package (`mediawiki-fe2131art.tar.gz`,
one per architecture) contains `config.ini`,
`docker-compose.yml`, `mediawiki-fe2131art.lang`
and `mediawiki-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
