# Matrix theme for ARGVUS

Official ARGVUS Dark theme, `matrix`, with its Sticky and Spaced variants.

[![CI](https://github.com/argvus/argvus-theme-matrix/actions/workflows/ci.yml/badge.svg)](https://github.com/argvus/argvus-theme-matrix/actions/workflows/ci.yml)
[![Release](https://github.com/argvus/argvus-theme-matrix/actions/workflows/release.yml/badge.svg)](https://github.com/argvus/argvus-theme-matrix/actions/workflows/release.yml)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Language: Shell](https://img.shields.io/badge/Shell-POSIX-4EAA25?logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Platform: Arch Linux | Wayland](https://img.shields.io/badge/platform-Arch%20Linux%20%7C%20Wayland-1793D1?logo=archlinux&logoColor=white)](https://archlinux.org/)
[![Pull requests](https://img.shields.io/github/issues-pr/argvus/argvus-theme-matrix)](https://github.com/argvus/argvus-theme-matrix/pulls)
[![Issues](https://img.shields.io/github/issues/argvus/argvus-theme-matrix)](https://github.com/argvus/argvus-theme-matrix/issues)
[![Last commit](https://img.shields.io/github/last-commit/argvus/argvus-theme-matrix)](https://github.com/argvus/argvus-theme-matrix/commits/main)

## Theme identity

| Field | Value |
| --- | --- |
| Theme ID | `matrix` (Spaced variant: `matrix-spaced`) |
| Display name | Matrix |
| Mode | `dark` |
| Default highlight | `#82FB9C` |
| GTK color scheme | `prefer-dark` |
| Package | `argvus-theme-matrix` |
| Default wallpaper | `/usr/share/backgrounds/argvus/abstract/dark/matrix-abstract-dark.jxl` |
| Additional wallpaper | `/usr/share/backgrounds/argvus/landscape/dark/matrix-landscape-dark.jxl` |

The values above are the ones declared in
`src/usr/share/argvus/themes/matrix/theme.toml`, the manifest that the
desktop reads. The manifest is the source of truth; this page describes it.

## Installing

The package depends on `argvus` and `argvus-appearance`, so pacman installs them with it.

```sh
sudo pacman -S argvus-theme-matrix
```

Select the theme in the Control Center (Appearance > Themes), or run
`argvus theme-switch matrix`.

## Files

The package installs the theme manifest,
`/usr/share/argvus/themes/matrix/theme.toml` (schema 2: name, category, wallpaper and
the palette), the templates it overrides under `overrides/` when it has any, and its
wallpapers under `/usr/share/backgrounds/argvus`. The files of every component are
rendered from the palette by the component's own templates when the theme is applied,
for Sticky and Spaced alike. `argvus theme check src/usr/share/argvus/themes/matrix`
renders them all and reports any error.

## Development

Validate with `make validate` before building. The design rules are in
[DEVELOPMENT.md](DEVELOPMENT.md); the ARGVUS documentation for themes is in
`argvus/docs/en/user-guide/appearance.md` of the `argvus` repository.

## Contributing and policies

- [CONTRIBUTING.md](https://github.com/argvus/.github/blob/main/CONTRIBUTING.md) — contribution workflow
- [SECURITY.md](https://github.com/argvus/.github/blob/main/SECURITY.md) — private vulnerability reports
- [Code of Conduct](https://github.com/argvus/.github/blob/main/policies/CODE_OF_CONDUCT.md) — community standards
- [AI usage policy](https://github.com/argvus/.github/blob/main/policies/IA_USAGE.md) — rules for AI-assisted contributions

## License

GPL-3.0-only. See [LICENSE](LICENSE).
