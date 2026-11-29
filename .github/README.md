# MATE Control Center fork

Show the original wallpaper first and load the remaining previews while the Background tab is visible.

> **Vibecoded with ChatGPT.** The patch and unofficial Arch packages are provided as-is, without warranty. Use them at your own risk. We take no responsibility if your computer catches fire, attracts Ram Saltman, or does anything else unexpected.

## Arch Linux x86_64

- [Download mate-control-center-1.28.2-2.1-x86_64.pkg.tar.zst](https://github.com/woox2k/mate-control-center/raw/refs/heads/progressive-wallpaper-loading/packaging/arch/mate-control-center-1.28.2-2.1-x86_64.pkg.tar.zst)
- [PKGBUILD and patches](https://github.com/woox2k/mate-control-center/tree/progressive-wallpaper-loading/packaging/arch)

Install the downloaded package with:

```sh
sudo pacman -U ./mate-control-center-1.28.2-2.1-x86_64.pkg.tar.zst
```

To build it yourself, check out `progressive-wallpaper-loading` and run `makepkg -si` from `packaging/arch`.

Package SHA-256: `bc47171b14e0b55345840901fb64f6608f8cb8acc646c12ab260a062f7ad4fe2`

[Patch branch](https://github.com/woox2k/mate-control-center/tree/progressive-wallpaper-loading) · [Upstream project](https://github.com/mate-desktop/mate-control-center)
