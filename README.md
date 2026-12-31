# <img src="docs/brand/icon.png" alt="" width="32" align="absmiddle"> Connect Minimal

GitHub displays [profile/README.md](profile/README.md) on the [organization overview](https://github.com/Connect-Minimal).

Use the [square icon](docs/brand/icon.png) for the organization profile picture and the [wide preview](docs/brand/social-preview.png) for this repository’s social preview.

To refresh the PNGs after editing the SVGs, run these commands with librsvg and Helvetica Neue installed.

```sh
cd docs/brand
rsvg-convert icon.svg -o icon.png
rsvg-convert social-preview.svg -o social-preview.png
```
