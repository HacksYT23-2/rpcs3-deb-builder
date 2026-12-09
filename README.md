# rpcs3-deb-builder

Unofficial, automatically built `.deb` packages of [RPCS3](https://rpcs3.net) for Debian/Ubuntu-based Linux. Not affiliated with RPCS3.

## Install

1. Download the latest `.deb` for your architecture from the [Releases](https://github.com/HacksYT23-2/rpcs3-deb-builder/releases) page:
   - `amd64` for most PCs
   - `arm64` for ARM devices

2. Install it:

   ```bash
   sudo apt install ./rpcs3_*_amd64.deb
   ```

   For example: `sudo apt install ./rpcs3_0.0.44+20697_amd64.deb`. Use `arm64` in the filename if you downloaded the ARM build.

## Update

New releases are published automatically. To update, download the newest `.deb` and install it the same way. The package does not update itself.

## Uninstall

```bash
sudo apt remove rpcs3
```

## How it works

A GitHub Actions workflow runs daily at 06:00 UTC and checks the latest upstream RPCS3 Linux release. If that version hasn't been packaged yet, it:

1. Downloads the official RPCS3 AppImage (amd64, plus arm64 when available)
2. Repackages it into a `.deb` with `make-rpcs3-deb.sh`
3. Publishes it as a new release

You can also trigger a build manually from the Actions tab.

## Build it yourself

```bash
git clone https://github.com/HacksYT23-2/rpcs3-deb-builder.git
cd rpcs3-deb-builder
chmod +x make-rpcs3-deb.sh
./make-rpcs3-deb.sh ./rpcs3.AppImage 0.0.1
```

Set `ARCH=arm64` for an ARM build.

## Notes

- This repo contains no PS3 firmware or game files.
- The AppImages come from the official [RPCS3 Linux builds](https://github.com/RPCS3/rpcs3-binaries-linux).
- RPCS3 is GPLv2 and belongs to its authors: [RPCS3/rpcs3](https://github.com/RPCS3/rpcs3)

## License

The scripts and workflow in this repo are licensed under the [MIT License](LICENSE). RPCS3 itself is licensed separately under GPLv2.