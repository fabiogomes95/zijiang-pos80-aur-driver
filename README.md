# pos80-driver

CUPS driver for the Zijiang POS80 thermal printer, packaged for Arch Linux.

## Install

From the AUR, with a helper such as `yay`:

```bash
yay -S pos80-driver
```

Or build it from this repository:

```bash
git clone https://github.com/fabiogomes95/zijiang-pos80-aur-driver.git
cd zijiang-pos80-aur-driver
makepkg -si
```

Then add the printer in CUPS (`http://localhost:631`) and pick the POS80 model.

## Notes

- Requires `cups`. Supports `x86_64` and `i686`.
- The package downloads the manufacturer's Linux driver and installs its filter
  (`rastertozj`) and the POS80 PPD file.
- Based on the [zijiang-pos58-driver](https://aur.archlinux.org/packages/zijiang-pos58-driver)
  package, originally by Alexander Sulfrian.
