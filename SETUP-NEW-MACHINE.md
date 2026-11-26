# Setting up HSCR on a new Mac

Steps to move HSCR development from the old Mac to a new one: code, server
access, firmware toolchain, and the local-only files git does not carry.

**This file deliberately contains no passwords or keys.** The repository is
public, and anything pushed to it stays in its history permanently, even
after the file is deleted. Secrets move separately, in an encrypted archive
(step 1), and never through git, email or chat.

---

## 1. On the OLD Mac: pack the secrets and local-only files

These files are not in git and must be carried across by hand:

| What | Where (old Mac) | Why |
|---|---|---|
| HSCR server SSH key | `~/.ssh/hscr_online`, `~/.ssh/hscr_online.pub` | Access to hscr.online (cPanel host) |
| MyPlace server SSH key | `~/.ssh/myplacezm`, `~/.ssh/myplacezm.pub` | Access to the MyPlace domains (separate host) |
| SSH config | `~/.ssh/config` | Host aliases `hscr` and `myplacezm` (address, user, port, key) |
| Backend DB credentials | `backend/hscr-db.php` | Live MySQL credentials for the backend API |
| Local DB credentials | `hscr-db.local.php` | Local XAMPP database settings |
| Watch settings | `Watchy_HSCR/settings.h`, `Waveshare_HSCR/settings.h` | Per-device table number and WiFi name (gitignored) |
| Business documents | `work/` | Investor pitch, director letter (kept out of the public repo on purpose) |
| Arduino libraries | `~/Documents/Arduino/libraries/` | Several were hand-installed or patched (see step 5) |

Other keys in `~/.ssh` (`agrokemm`, `tag_deploy`) belong to other projects.
Bring them only if you still use those projects.

From the repository folder on the old Mac, create one **password-protected**
archive (you will be asked for a password; use a strong one and keep it in
your password manager, not alongside the archive):

```sh
cd /Applications/XAMPP/xamppfiles/htdocs/hscr_system
zip -er ~/Desktop/hscr-transfer.zip \
  ~/.ssh/config ~/.ssh/hscr_online ~/.ssh/hscr_online.pub ~/.ssh/myplacezm ~/.ssh/myplacezm.pub \
  backend/hscr-db.php hscr-db.local.php \
  Watchy_HSCR/settings.h Waveshare_HSCR/settings.h \
  work \
  ~/Documents/Arduino/libraries
```

Move `hscr-transfer.zip` to the new Mac by **USB drive or AirDrop only**.

## 2. On the NEW Mac: get the code

1. Install Xcode command-line tools (provides git): `xcode-select --install`
2. Install XAMPP, so the project lives at the same path as before:
   `/Applications/XAMPP/xamppfiles/htdocs/`
3. Clone the repository:

   ```sh
   cd /Applications/XAMPP/xamppfiles/htdocs
   git clone https://github.com/therealsamuelmk/hscr_system.git
   cd hscr_system
   ```

4. Sign in to GitHub so you can push. Easiest is the GitHub CLI:
   `brew install gh` then `gh auth login`.
5. Set your commit identity:

   ```sh
   git config --global user.name "Samuel Mkandawire Mbwani"
   git config --global user.email "<your GitHub email>"
   ```

## 3. Restore the secrets

Unpack the archive (the paths inside it are relative to where it was made, so
unpack into a temporary folder first):

```sh
mkdir ~/hscr-restore && cd ~/hscr-restore
unzip ~/Desktop/hscr-transfer.zip
```

Then put each piece back:

```sh
# SSH keys and config
mkdir -p ~/.ssh/cm
cp -n Users/*/.ssh/config Users/*/.ssh/hscr_online* Users/*/.ssh/myplacezm* ~/.ssh/
chmod 700 ~/.ssh ~/.ssh/cm
chmod 600 ~/.ssh/config ~/.ssh/hscr_online ~/.ssh/myplacezm
chmod 644 ~/.ssh/hscr_online.pub ~/.ssh/myplacezm.pub

# Project files that git doesn't carry
REPO=/Applications/XAMPP/xamppfiles/htdocs/hscr_system
cp backend/hscr-db.php "$REPO/backend/"
cp hscr-db.local.php "$REPO/"
cp Watchy_HSCR/settings.h "$REPO/Watchy_HSCR/"
cp Waveshare_HSCR/settings.h "$REPO/Waveshare_HSCR/"
cp -R work "$REPO/"

# Arduino libraries
mkdir -p ~/Documents/Arduino
cp -R Users/*/Documents/Arduino/libraries ~/Documents/Arduino/
```

(`cp -n` will not overwrite an existing `~/.ssh/config` on the new Mac. If
one already exists, merge the `Host hscr` and `Host myplacezm` blocks into it
by hand.)

Check `git status` in the repo: none of these files should show up as
changes, because they are all gitignored.

## 4. Test server access

```sh
ssh hscr 'echo ok; hostname'
ssh myplacezm 'echo ok; hostname'
```

Both should print `ok`. Keep the two connections separate, as before:
`hscr` is only for HSCR (hscr.online and info.hscr.online), and `myplacezm`
is only for the MyPlace domains.

The first connection asks you to confirm the host's fingerprint; type `yes`.
If you get "Permission denied (publickey)", re-check the `chmod` lines above.
If the old key is lost entirely, generate a new one
(`ssh-keygen -t ed25519 -f ~/.ssh/hscr_online`) and add the `.pub` file in
cPanel → SSH Access → Manage SSH Keys (then authorize it), using your cPanel
login.

Your cPanel and Namecheap account passwords are not stored in any of these
files. Keep them in your password manager.

## 5. Firmware toolchain (watches)

1. Install **Arduino IDE 2.x**. Its bundled command-line tool lives at
   `/Applications/Arduino IDE.app/Contents/Resources/app/lib/backend/resources/arduino-cli`.
2. In Arduino IDE → Settings, add this board-manager URL:
   `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
3. Install the ESP32 core at exactly **version 3.3.11** (the version all
   firmware was built and tested with). Install `GxEPD2` and `ArduinoJson` from
   the Library Manager if they didn't come across with the libraries folder.
4. The AMOLED watch libraries are **not** from the Library Manager. They came
   from Waveshare's repo
   (github.com/waveshareteam/ESP32-S3-Touch-AMOLED-2.06,
   `examples/arduino/libraries/`). If you restored the libraries folder in
   step 3 you already have them. Otherwise copy these from that repo into
   `~/Documents/Arduino/libraries/`:
   - `Arduino_GFX` → rename the folder to `GFX_Library_for_Arduino`
     (must be version 1.6.0; older versions show wrong colours on this screen)
   - `Arduino_DriveBus`, `SensorLib`, `XPowersLib`
   - `board_config/pin_config.h` → into a folder named `Mylibrary`

### Building and flashing

AMOLED watch (Waveshare ESP32-S3-Touch-AMOLED-2.06):

```sh
CLI="/Applications/Arduino IDE.app/Contents/Resources/app/lib/backend/resources/arduino-cli"
FQBN="esp32:esp32:esp32s3:FlashSize=32M,PartitionScheme=app5M_fat24M_32MB,PSRAM=opi,USBMode=hwcdc,CDCOnBoot=cdc"
"$CLI" compile --fqbn "$FQBN" Waveshare_HSCR
"$CLI" upload -p /dev/cu.usbmodem* --fqbn "$FQBN" Waveshare_HSCR
```

E-paper Watchy (upload **must** be 115200 baud):

```sh
"$CLI" compile --fqbn "esp32:esp32:esp32:FlashSize=4M,PartitionScheme=huge_app,UploadSpeed=115200" Watchy_HSCR
```

There are two physically identical AMOLED watches. Before flashing, check
which one is plugged in:

- Table 1 has chip MAC `28:84:85:90:f9:2c`.
- The other is table 3.
- Read the MAC with `esptool read-mac`, or check the boot log for
  `softAP "HSCR-Table-N"`.

`Waveshare_HSCR/settings.h` is normally set to `TABLE_NUMBER 3`. Change it to
`1` only while flashing table 1, then set it back.

## 6. Other tools used by the asset scripts

```sh
python3 -m pip install Pillow "qrcode[pil]" websocket-client
```

Pillow is used for the icon and background conversion, `qrcode` for the
table QR cards, and `websocket-client` for headless-Chrome rendering. Google
Chrome must be installed for the logo and screenshot rendering scripts.

## 7. Clean up (do this once everything above works)

1. Delete the transfer archive and the unpacked copy on the new Mac:

   ```sh
   rm -P ~/Desktop/hscr-transfer.zip
   rm -rf ~/hscr-restore
   ```

2. Delete the archive from the old Mac and from the USB drive you used. Then
   empty the Trash on both Macs.
3. Before you wipe or give away the old Mac, remove its keys from the
   servers' authorized keys (cPanel → SSH Access) only if you made **new**
   keys on the new Mac. If you copied the same keys across, leave them.
4. Delete this guide from the repository:

   ```sh
   git rm SETUP-NEW-MACHINE.md
   git commit -m "Remove new-machine setup guide after migration"
   git push
   ```
