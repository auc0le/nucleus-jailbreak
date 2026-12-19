# Nucleus N1001R31 Intercom → Base Android: USB "Jailbreak" How-To

This guide converts a stock **Nucleus N1001R31** wall intercom (goldtek `cu11501` board, Rockchip RK3128, Android 5.1.1) into a clean, general-purpose Android panel — **over USB only, with no root and no flashing**. Everything below uses the device's own ADB access plus standard Android package/settings commands, and is reversible except where explicitly marked.

> **Read the Security Warnings section before putting this device on your network.**

---

## 1. What you need

- A Nucleus N1001R31 (vendor is defunct; the cloud services are dead).
- A USB cable to the device's USB port.
- A Linux host with `adb` (package `android-tools-adb` or similar).
  - Plain Linux is simplest. We used **WSL2 + [usbipd-win](https://github.com/dorssel/usbipd-win)**, which works but adds friction: every time the device re-enumerates (reboots, mode changes) you may need to re-attach it. From an **elevated** Windows prompt:

    ```text
    usbipd list                      # find the BUSID for VID 2207 (Rockchip)
    usbipd bind --busid <BUSID>      # once per device identity (admin)
    usbipd attach --wsl --busid <BUSID>   # after every re-enumeration (no admin)
    ```

- The device shows up with **USB vendor ID `2207`** (Fuzhou Rockchip). In normal operation it presents as `2207:0010` (mass storage + ADB); in bootloader (rockusb) mode as `2207:310c`.

**Key fact that makes all of this possible:** the stock firmware ships with **ADB enabled at every boot, with no RSA authentication** (`ro.adb.secure=0`), running as the unprivileged `shell` user. Plug in, `adb devices`, and you're in — no exploit needed. (That same fact is a security liability; see §10.)

```bash
adb devices            # should list the unit by serial
adb shell getprop ro.build.fingerprint
# goldtek/cu11501/cu11501:5.1.1/LMY47V/...:user/release-keys
```

---

## 2. Full eMMC backup first (optional, strongly recommended)

Nothing below *requires* a backup, but some steps are only reversible by reflashing from one. The 8 GB eMMC dumps in ~15 minutes.

### Tooling: rkdeveloptool (pine64 fork)

If your distro doesn't package it, build from source:

```bash
sudo apt-get install -y git build-essential cmake pkg-config libusb-1.0-0-dev
git clone https://gitlab.com/pine64-org/quartz-bsp/rkdeveloptool.git
cd rkdeveloptool
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j4
# binary at build/rkdeveloptool
```

> Quirk: this fork's `pack` command parses `config.ini` with **0-based** loader entries (`LOADER0=FlashData`, `LOADER1=FlashBoot`), while Rockchip's RKBOOT `.ini` files are 1-based. Only matters if you pack rkbin loaders (see MaskROM caveat below).

### Enter rockusb loader mode and dump

```bash
adb reboot bootloader           # device re-enumerates as 2207:310c
./rkdeveloptool ld              # expect: ... Loader
./rkdeveloptool rfi             # flash info: 7456 MB = 15,269,888 sectors (Samsung eMMC)
```

Read in 1 GiB chunks (`read <start-sector> <num-bytes> <file>`), concatenate, and **do the whole dump twice**, comparing SHA-256:

```bash
# 7 chunks of 1 GiB + final 301,989,888 bytes = 7,818,182,656 bytes total
for i in 0 1 2 3 4 5 6; do
  ./rkdeveloptool read $((i*2097152)) 1073741824 chunk_$i.bin
done
./rkdeveloptool read 14680064 301989888 chunk_7.bin
cat chunk_*.bin > dump-1.img && rm chunk_*.bin
# ...repeat for dump-2.img, then:
sha256sum dump-1.img dump-2.img   # must match
```

### Critical caveats

- **The stock loader remaps addresses:** loader-mode LBA 0 = physical sector 8192. Your dump therefore **starts at physical 4 MiB** — the IDB area (DDR init + miniloader at physical sector 64) is *not captured* — and the **last 4 MiB of the image is zero padding** (reads past the physical end return zeros). All 14 partitions *are* fully captured, since they physically start at 4 MiB; the `PARM` parameter block sits at file offset 0 and `mtdparts` offsets equal file offsets.
- **MaskROM is the "proper" way to capture the first 4 MiB, but it wedged our board.** Booting rkbin loaders (`rk3128` v2.12 and `rk3126` v2.09 MINIALL packs) to RAM from MaskROM hung the SoC every time over usbipd/WSL2 — recovery is a power cycle, flash is untouched. If you need the IDB, try a native Linux host or Rockchip's Windows tools; otherwise the loader-mode dump is a perfectly usable backup of every partition.
- **READ ONLY.** Never run `write`, `write-partition`, `write-partition-table`, `write-parameter`, `erase-flash`, or `upgrade-loader`. One stray write can brick a device you cannot buy a replacement firmware for.

When done: `./rkdeveloptool reset` reboots back to Android.

---

## 3. Know what you're working with (recon)

Facts about this device that shape every later step:

| Fact | Consequence |
|---|---|
| Android 5.1.1 (LMY47V), `user`/release-keys, `ro.debuggable=0` | ADB is non-root; no `adb root` |
| Kernel 3.10, pre-Treble, vendor defunct | No OS upgrades, ever (see §10) |
| No device admins registered | Nothing fights package removal |
| `com.nucleus.android.home` is the **only** HOME app | Install a launcher *before* touching it |
| SystemUI is a gutted "SimpleSystemUI" — **no status bar, no navigation bar** | You must provide your own Back/Home (see VirtualSoftKeys) |
| Default IME is AOSP LatinIME (vendor keyboard exists but isn't default) | Keyboard survives cleanup — after a fix (§6) |
| 1 GB RAM, quad Cortex-A7 (32-bit `armeabi-v7a`), Mali-400, **1 GB `/data`** | Choose small, old-API-friendly apps |
| 14-partition Rockchip layout, `/data/app` holds vendor app updates | Some "apps" are updated system apps (§5) |

Useful recon commands: `pm list packages -f`, `dumpsys package <pkg>`, `getprop`, `dumpsys activity activities | grep mResumedActivity`.

---## 4. Install the replacement UI **first**

Order matters: the device has exactly one home app and no navigation bar. Install replacements before removing anything.

Grab from F-Droid (check each app's page for the current API-22-compatible version):

- **KISS Launcher** — `fr.neamar.kiss` (requires Android 5.0+)
- **VirtualSoftKeys** — `tw.com.daxia.virtualsoftkeys` (requires 4.4+; draws Back/Home/Recents via an accessibility service)

```bash
adb install fr.neamar.kiss_231.apk
adb install tw.com.daxia.virtualsoftkeys_10.apk
```

Enable VirtualSoftKeys' accessibility service from the shell (no UI digging needed):

```bash
adb shell settings put secure enabled_accessibility_services \
  tw.com.daxia.virtualsoftkeys/tw.com.daxia.virtualsoftkeys.service.ServiceFloating
adb shell settings put secure accessibility_enabled 1
```

VirtualSoftKeys tips:

- **Swipe up** from the bottom trigger strip to summon the bar; **swipe down on the bar** to dismiss it.
- The **"Disappear"** timer defaults to *Permanent* (bar stays over your apps). Set it to ~3s in the app's settings — and note settings are **separate per orientation** (the app shows which config, Portrait or Landscape, you're editing).
- If its config screen ever claims a "Service error", re-run the two `settings put` lines above (or toggle it in Settings → Accessibility).

---

## 5. Remove the vendor apps (order matters)

### 5a. The five `/data` apps — plain uninstall

`pm disable-user` is **denied to shell on this build**, so uninstalling is the tool. These five are ordinary (or so it appears — see 5b) installed apps; uninstalling also wipes their data/tokens:

```bash
adb uninstall com.nucleuslife.screensaver
adb uninstall com.nucleuslife.alexa
adb uninstall com.nucleuslife.ringapp
adb uninstall com.nucleuslife.nucleusshell
adb uninstall com.nucleuslife.main        # the kiosk UI — do this one LAST
```

After removing `main`, press Home (`adb shell input keyevent 3`). Android shows the launcher chooser: pick **KISS** → **Always**.

### 5b. The gotcha: resurrecting system apps

**`NucleusShell` and `NucleusScreensaver` are *updated system apps*.** The `adb uninstall` above only removed their `/data` updates — on the next reboot the factory copies in `/system/app` come back to life (NucleusShell even throws its setup activity over your new launcher). Remove the factory copies, plus the remaining vendor system apps, with per-user uninstall:

```bash
adb shell pm uninstall --user 0 com.nucleuslife.nucleusshell
adb shell pm uninstall --user 0 com.nucleuslife.screensaver
adb shell pm uninstall --user 0 com.nucleuslife.softwateupdate   # (sic — vendor's typo)
adb shell pm uninstall --user 0 com.nucleuslife.keyboard
adb shell pm uninstall --user 0 android.rockchip.update.service
adb shell pm uninstall --user 0 com.goldtek.NucleusUtility
```

Notes:

- **Remove `android.rockchip.update.service`.** It can silently flash an `update.img` from inserted SD/USB media — a foot-gun on an orphaned device.
- **Keep `com.nucleus.android.home` installed** as an emergency fallback HOME (if your launcher ever breaks, the device still boots to *something*). Just clear its data: `adb shell pm clear com.nucleus.android.home`. KISS holds the "Always" preference, so it stays inert.
- ⚠️ **`--user 0` removals of system apps are effectively one-way on 5.1.** There is no `cmd package install-existing` on this Android version; undoing one means reflashing from your §2 backup. Only remove what's listed.

Reboot and verify: device boots to KISS, `adb shell ps | grep -i nucleus` shows nothing (the keyboard's IME service may linger until §6 is done), `pm list packages | grep nucleus` shows only `com.nucleus.android.home`.

---

## 6. Fix the soft keyboard (required after §5)

**Symptom:** no soft keyboard appears anywhere (including Wi-Fi password dialogs). `adb shell dumpsys input_method` shows `mCurMethodId=null`, and the boot log shows:

```text
W/InputMethodManagerService: Unknown input method from prefs: com.nucleuslife.keyboard/.NucleusSoftKeyboard
```

**Root cause:** the on-disk `default_input_method` secure setting still names the removed vendor keyboard. Worse, `system_server` on this build caches that value at boot and doesn't refresh its cache properly, so fixes applied via `ime set` appear to work, then silently revert — and don't survive reboots.

**The fix that sticks** (use shell `settings put`, *not* only `ime set`):

```bash
adb shell settings put secure default_input_method com.android.inputmethod.latin/.LatinIME
adb shell "settings put secure input_methods_subtype_history 'com.android.inputmethod.latin/.LatinIME;-1'"
adb shell settings put secure enabled_input_methods com.android.inputmethod.latin/.LatinIME
# optional belt-and-braces:
adb shell settings put secure show_ime_with_hard_keyboard 1
adb shell ime set com.android.inputmethod.latin/.LatinIME
```

Mind the quoting on the second line — the `;` must reach the device intact, or the device shell eats everything after it.

Verify: `adb shell dumpsys input_method | grep mCurMethodId` → `com.android.inputmethod.latin/.LatinIME`, and tapping any text field pops the AOSP keyboard. If it ever regresses (we saw a kiosk app's first run knock it loose), re-run the block above.

### 6b. Make the fix survive reboots (the ghost comes back every boot)

Later testing showed the vendor firmware **re-seeds the removed keyboard as `default_input_method` in the first seconds of every boot** (the writer is baked into goldtek's SystemUI/framework and can't be removed without reflashing). The settings values above persist fine, but each boot the ghost overwrites them, Android half-corrects, and the IME is left unbound (`mCurMethodId=null`) until something jolts it. To make the panel self-heal with no PC attached:

1. Install the FOSS **Automation** app (`com.jens.automation2`, F-Droid) — v1.8.8 (versionCode 149) is known-good on this device, and the app declares `WRITE_SECURE_SETTINGS`, which shell may grant on 5.1:
   ```bash
   adb install com.jens.automation2_149.apk   # from https://f-droid.org/packages/com.jens.automation2/
   adb shell pm grant com.jens.automation2 android.permission.WRITE_SECURE_SETTINGS
   ```
2. In the app: Control center → Settings → enable **Start at system boot** (without this the rule never fires — the service isn't running yet at boot). Back on the Overview tab, switch the service **ON**. While you're in Settings, also enable **Log to console (logcat)** — it's the only way to see what the rule actually did at boot (`adb logcat -d | grep -i jens`).
3. Create a rule (name it e.g. `FixKeyboardAtBoot`), trigger **Device starts**, with these actions **in order** (the flip + late retry are both load-bearing):
   1. Run script or executable: `/system/bin/ime`, parameters `set jp.co.omronsoft.openwnn/.OpenWnnJAJP`
   2. Set system setting: Secure / String / `default_input_method` = `jp.co.omronsoft.openwnn/.OpenWnnJAJP`
   3. Set system setting: Secure / String / `default_input_method` = `com.android.inputmethod.latin/.LatinIME`
   4. Run script or executable: `/system/bin/ime`, parameters `set com.android.inputmethod.latin/.LatinIME`
   5. Wait before next action: `45000` (ms — lets a boot-launched kiosk app finish starting, which otherwise undoes the fix)
   6. Run script or executable: `/system/bin/ime`, parameters `set com.android.inputmethod.latin/.LatinIME`

4. Test it **without rebooting first**: long-press the rule → **Run manually**, then check `adb shell dumpsys input_method | grep mCurMethodId` → should read `com.android.inputmethod.latin/.LatinIME` (the manual run includes the 45 s wait, so give it a minute).
5. Reboot and verify the same way. At boot the rule log should show all six actions and `Rule 'FixKeyboardAtBoot' finished`.

Notes from hard experience:
- The app **cannot** run the `settings` CLI (that needs a shell-only permission) and it **cannot** execute scripts from `/sdcard` (no exec bit there — the action fails silently). It *can* run system binaries with arguments, which is why every step uses `/system/bin/ime` directly.
- The app's API-based "Set system setting" writes report `Result: true` but don't wake the input-method service by themselves — the `ime` CLI goes over binder and is honored, thanks to the granted `WRITE_SECURE_SETTINGS`.
- The value flip (OpenWnn → LatinIME) defeats same-value no-op optimizations: a write that doesn't change the stored value never notifies anyone.
- The delayed step 6 wins the race against boot-launched apps — a kiosk app's startup window landing after the fix will knock the IME binding loose again, so the retry ~45 s in is what makes it stick.

Verified: cold boot → keyboard works with no PC connected.

---

## 7. Black wallpaper (optional)

The vendor framework **stubbed the static-wallpaper path**: the stock nucleus-logo image is baked into `framework-res` as the default, and any normal "set wallpaper" flow completes without error but changes nothing. The **live-wallpaper path still works**, which gives a clean workaround:

1. Make a solid black JPEG (use **JPEG, not PNG** — the system cropper's EXIF code chokes on PNGs):

   ```bash
   ffmpeg -y -f lavfi -i color=black:s=1280x1280 -frames:v 1 -q:v 2 black.jpg
   adb push black.jpg /sdcard/black.jpg
   adb shell am broadcast -a android.intent.action.MEDIA_SCANNER_SCAN_FILE -d file:///sdcard/black.jpg
   ```

2. Install **Slideshow Wallpaper** (`io.github.doubi88.slideshowwallpaper`) — but use an **old version from the F-Droid *archive* repo** (e.g. versionCode 6, `https://f-droid.org/archive/io.github.doubi88.slideshowwallpaper_6.apk`). Current F-Droid builds — and most modern AndroidX wallpaper apps — crash on Android 5.1.

3. In the app: add `/sdcard/black.jpg` as the only image, then **Preview → Set wallpaper**. One static image means nothing ever animates or cycles.

Keep `black.jpg` on `/sdcard` — the wallpaper reads it from there.

---

## 8. A modern(ish) browser: Firefox 143.0.4

**Firefox 143.0.4 (October 2025) is the last browser engine this device can ever run** — Firefox 144 raised the minimum to Android 8. It's enormously newer than the alternatives trapped on this device (system WebView: 2017; last compatible Chrome: v95, 2021).

Get the official 32-bit build from Mozilla's archive:

```text
https://ftp.mozilla.org/pub/fenix/releases/143.0.4/android/fenix-143.0.4-android-armeabi-v7a/fenix-143.0.4.multi.android-armeabi-v7a.apk
```

```bash
adb install fenix-143.0.4.multi.android-armeabi-v7a.apk
```

- The APK is ~114 MB and the install eats ~300 MB of the 1 GB `/data` partition — plan accordingly.
- Expect deliberate-not-snappy performance on the quad-A7/1 GB hardware; it's fine for a page or two.
- **Install uBlock Origin** from Firefox's Add-ons menu — on this hardware it's a performance feature as much as a privacy one.
- Optionally remove the 2017 stock browser so nothing else ever handles links (same one-way caveat as §5b):

  ```bash
  adb shell pm uninstall --user 0 com.android.browser
  ```

---

## 9. Optional: Fully Kiosk Browser

If you want the device locked to a single web app with kiosk conveniences (boot autostart, screen always on, remote admin), **Fully Kiosk Browser** installs and runs on 5.1 — we used v1.59.2 from the official site (fully-kiosk.com).

```bash
adb install Fully-Kiosk-Browser-v1.59.2.apk
```

Quick Start screen: set **Start URL** to `http://<your-server>/`, leave **Fullscreen Mode** on, **Show Action Bar** and **Show Address Bar** off, then *Start Using Fully*.

Then swipe in from the **left edge** → **Settings** and enable:

| Section | Setting |
|---|---|
| Web Content | Autoplay Audio |
| Device Management | Keep Screen On |
| Device Management | Launch on Boot |

**Caveats:**

- Fully renders pages with the device's **frozen 2017 system WebView**. Modern web apps (current JS frameworks, new CSS) may render broken or not at all. Test your target page first. Firefox (§8) has the modern engine but **no kiosk mode** — the closest substitute there is Android **screen pinning** (Settings → Security → Screen pinning) plus the site's own fullscreen.
- Fully's first run coincided with the soft keyboard breaking for us (the §6 regression). If the keyboard vanishes after setting up Fully, re-run the §6 fix block.

---

## 9b. Bonus: control the RGB status LED

The front RGB status LED (the vendor used green/red/purple states) is driven by three GPIOs through the goldtek driver node `cu11501_sensor_gpio_ctrl`. The driver exposes them in sysfs:

```
/sys/kernel/cu11501_sensor_gpio_ctrl/r_led    # write 1 = on, 0 = off
/sys/kernel/cu11501_sensor_gpio_ctrl/g_led
/sys/kernel/cu11501_sensor_gpio_ctrl/b_led
/sys/kernel/cu11501_sensor_gpio_ctrl/light_det   # ambient light detect, read-only use
```

Purple = red + blue together. Values clamp to 0/1 (writing `2` reads back as `1`), so there is **no hardware blink** — the vendor blinked it in software, and so can you.

**The SELinux twist:** these files carry a custom label (`sysfs_gt_gpio`), and the adb `shell` domain can't even `stat` them (enforcing denials in dmesg). But the dumped sepolicy contains `allow untrusted_app sysfs_gt_gpio:file { open read write }` — **any installed app may drive the LED; only the adb shell can't.** So route writes through an app:

1. Drop a control script where apps can read it (apps may read `/data/local/tmp` files and exec `/system/bin/sh`):
   `adb push led.sh /data/local/tmp/led.sh && adb shell chmod 644 /data/local/tmp/led.sh`

   ```sh
   #!/system/bin/sh
   # RGB LED control. Usage: led.sh [cmd]; no arg = read cmd from /sdcard/led_cmd.txt
   base=/sys/kernel/cu11501_sensor_gpio_ctrl
   out=/sdcard/led_state.txt
   pidf=/sdcard/led_blink.pid
   c="$1"
   [ -z "$c" ] && c=$(cat /sdcard/led_cmd.txt 2>/dev/null)
   # stop any running blinker
   if [ -f "$pidf" ]; then kill $(cat "$pidf") 2>/dev/null; rm -f "$pidf"; fi
   set_rgb() { echo $1 > $base/r_led; echo $2 > $base/g_led; echo $3 > $base/b_led; }
   case "$c" in
     green)  set_rgb 0 1 0;;
     red)    set_rgb 1 0 0;;
     purple) set_rgb 1 0 1;;
     blue)   set_rgb 0 0 1;;
     white)  set_rgb 1 1 1;;
     off)    set_rgb 0 0 0;;
     blink-green|blink-red|blink-purple)
       col=${c#blink-}
       case "$col" in
         green)  R=0; G=1; B=0;;
         red)    R=1; G=0; B=0;;
         purple) R=1; G=0; B=1;;
       esac
       ( while : ; do set_rgb $R $G $B; sleep 1; set_rgb 0 0 0; sleep 1; done ) &
       echo $! > "$pidf"
       ;;
     *) echo "bad cmd: $c" > $out; exit 1;;
   esac
   echo "cmd=$c r=$(cat $base/r_led) g=$(cat $base/g_led) b=$(cat $base/b_led) light=$(cat $base/light_det)" > $out
   ```

   It writes its result (and the current ambient-light reading) to `/sdcard/led_state.txt` so you can verify from adb, and the no-argument form reads the command word from `/sdcard/led_cmd.txt` — handy for a single generic rule driven from the shell.
2. In the same **Automation** app from §6b, add one rule per command: trigger **Broadcast received** with a custom action like `panel.LED_GREEN`, action **Run script or executable** `/system/bin/sh` with parameter `/data/local/tmp/led.sh green`.
3. Bulk-create the rules by using Control center → **Export configuration**, editing `Automation_settings.xml` (fields inside `ActionParameter2` are delimited by the literal string `ap2split`), and **Import configuration**. Put the XML files in a *subfolder* of internal storage — the SAF picker can't select the storage root for import. **Force-stop and restart the app (service ON) after any broadcast-trigger change** — the receiver only registers actions at service start.

Then from anywhere with adb:

```bash
adb shell am broadcast -a panel.LED_GREEN     # also _RED _PURPLE _BLUE _WHITE _OFF
adb shell am broadcast -a panel.LED_BLINK_RED # also _BLINK_GREEN _BLINK_PURPLE
```

And from a web page displayed in Fully Kiosk (PLUS license, with Advanced Web Settings → **Enable JavaScript Interface** on):

```js
fully.broadcastIntent('intent:#Intent;action=panel.LED_GREEN;end');
```

The ambient light sensor is also reachable two ways: `light_det` above is world-readable in sysfs, and the board registers a standard Android light sensor (type 5), which a Fully-hosted page can poll with `fully.getSensorValue(5)`.

---

## 10. ⚠️ Security warnings — read this

This device **cannot be patched. Ever.**

- The OS security level is frozen somewhere between **April 2015 and May 2017** (AOSP 5.1.1_r3 base, vendor build from 2017). It's pre-Treble, the kernel is a closed vendor binary, and the vendor is gone — there is no upgrade path and no patch mechanism.
- The system **WebView is frozen at 2017** and cannot be updated (single-provider on 5.1, vendor-signed).
- Even **Firefox 143.0.4 is itself end-of-life** — it will never receive another security update. It's "a browser from late 2025," not a maintained browser.
- **ADB is open and unauthenticated** over USB. Anyone with physical access to the USB port owns the device in seconds. SELinux is permissive. Treat the port like a logged-in root console.

**Mitigations — treat it like the IoT device it is:**

- Put it on an **isolated VLAN or IoT SSID**: no inbound connections from anywhere, outbound restricted to only the host(s) it actually needs (plus NTP). This substitutes for a decade of missing patches and is the single most important step.
- **Never browse the open web on it.** Pin it to services you control.
- Install APKs **only from F-Droid's official repo or vendors' official download sites**, fetched over HTTPS. Android 5–8 is vulnerable to the Janus APK-forgery bug, so random APK mirror sites are a concrete risk here.
- **Leave Bluetooth off** (stock state; this build predates the BlueBorne fixes).
- Don't put accounts, credentials, or cameras pointed at private spaces on it without accepting the above.

**And one operational landmine:**

> ### Never factory reset this device
>
> `persist.sys.usb.config=mass_storage,adb` — the setting that gives you ADB at every boot — **lives in `/data`**. A factory reset wipes `/data`, reverting USB to the firmware default of `none`. With no settings UI shortcut, no navigation bar, and no OTA, **you would permanently lose ADB access** and with it every ability this guide depends on. Clean up with `pm uninstall` / `pm clear`, never with a wipe.

---

## Appendix: quick rollback reference

| What you did | How to undo |
|---|---|
| `adb install <app>` | `adb uninstall <pkg>` |
| `adb uninstall` of a pure /data app | `adb install` its APK again (pull APKs before removing: `adb pull /data/app/<pkg>-1/base.apk`) |
| `pm uninstall --user 0` of a system app | **Reflash from your §2 backup only** — no soft undo on 5.1 |
| `settings put ...` | `settings put` the old value (record output of `settings list secure` first — note: `settings list` doesn't exist on 5.1; `settings get` each key you plan to touch) |
| Launcher preference | Settings → Home, or clear KISS's "Always": `pm clear` the package that holds it |

Before you start, snapshot state for your future self:

```bash
adb shell pm list packages -f  > packages-before.txt
adb shell getprop              > props-before.txt
```
