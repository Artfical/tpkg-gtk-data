# gtk-data

What GTK 3 programs look for in share/: the Adwaita icon theme (PNG sizes 16 to 48, with the symbolic icons GTK draws arrows and buttons with) and the shared MIME database. tos-x puts it on XDG_DATA_DIRS.

A package for [tOS](https://github.com/Artfical/tOS), installed with `tpkg`:

```
sudo tpkg install gtk-data
```

| | |
|---|---|
| Version | 1.0 |
| Licence | LGPL-3.0-or-later or CC-BY-SA-3.0 (Adwaita icons), GPL-2.0-or-later (shared-mime-info) |
| Upstream | https://www.gtk.org |
| Needs | none |
| Needs tOS build | 657 or newer |
| Size | 1346345 bytes (3597944 unpacked) |
| SHA-256 of the `.tpkg` | `04372799a82de17714519dea3981c2efd730c4cd96a5b12966894c46f17b5ff5` |

## Commands it adds

| Command | Runs |
|---|---|
| - | - |

## Download

The package file (`gtk-data-1.0.tpkg`) and the sources it was built from are the assets of the
[v1.0 release](https://github.com/Artfical/tpkg-gtk-data/releases/tag/v1.0).
Git holds only the text: `meta.json`, the licences and `NOTICE.txt` (how it was built and what was changed).

Sources in the release:
- (none: see the upstream page above)

Check a download: `sha256sum gtk-data-1.0.tpkg` must give the hash above.

## Signatures

Packages are signed by Artfical's package server (Ed25519) and tOS checks the signature before it installs one.
The signature is made when the server hands a package out, so it is not kept here, and the signing key is never published.
`tpkg install` is the supported way to install; a `.tpkg` taken from here has the hash above but not the server's signature.

## Licence

The package is made of other people's software, under their licences: LGPL-3.0-or-later or CC-BY-SA-3.0 (Adwaita icons), GPL-2.0-or-later (shared-mime-info). The licence texts are in this
repository (`LICENSE*`, `UNLICENSE`), and `NOTICE.txt` says how it was built. The sources above are the
corresponding source. `meta.json` and this README are free to copy.

Package problems (build, files, versions): open an issue here. Problems in the software itself belong upstream.
Security reports: see [SECURITY.md](https://github.com/Artfical/tOS/blob/main/SECURITY.md).
