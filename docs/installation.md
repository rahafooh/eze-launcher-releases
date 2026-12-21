# Installation

## Requirements

- Windows 10 or Windows 11, 64-bit.
- An internet connection to sign in and to receive updates.
- Free disk space for your clips.

A graphics card with a hardware video encoder (NVIDIA NVENC, AMD AMF or Intel Quick Sync) is used automatically when present. Without one, EZE encodes on the processor.

## 1. Download

Open the [latest release](https://github.com/rahafooh/eze-launcher-releases/releases/latest) and download one of the two files under **Assets**:

| File | What it is |
| --- | --- |
| `EZE-LAUNCHER-Setup-<version>.exe` | The installer. Recommended. |
| `EZE-LAUNCHER-Portable-<version>.exe` | Runs without installing. It keeps its data in an `EZE Data` folder next to the file. |

![Release assets](../assets/docs/release-assets.png)
<!-- Screenshot: the Assets list of a release, with the Setup file highlighted. -->

## 2. Install

1. Run `EZE-LAUNCHER-Setup-<version>.exe`.
2. If Windows SmartScreen shows **"Windows protected your PC"**, click **More info**, then **Run anyway**.
3. Choose the install folder or keep the default. The installer is in English and Arabic.
4. Click **Install**, then **Finish**.

The app installs for your Windows account only, so it does not ask for administrator rights. It creates Start menu and desktop shortcuts named **EZE LAUNCHER**.

![Installer](../assets/docs/installer.png)
<!-- Screenshot: the installer's folder page. -->

## 3. Sign in

Open EZE LAUNCHER and sign in with your EZE account, or create a free one from the same screen. The same account works in EZE TWEAKS.

## 4. Updates

The installed app checks this repository for a new version when it starts and every six hours. A new version is downloaded in the background; it is installed when you click **Restart to update**, or the next time EZE starts (EZE closes and opens again by itself). You do not need to download new versions by hand.

The portable version does not update itself; download the new portable file from Releases.

## Uninstall

Open **Windows Settings → Apps → Installed apps**, find **EZE LAUNCHER** and choose **Uninstall**.

Your clips in `Videos\EZE Record` are not deleted. Your settings are kept too, so a later reinstall picks up where you left off.

## Next

[Getting started](getting-started.md)
