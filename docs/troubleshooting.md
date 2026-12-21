# Troubleshooting

Before anything else: make sure you have the latest version (**Settings → About**).

## Replay does not save

- Check that **Instant replay** is on (the Record page shows it running).
- If **Only while a game is running** is on, the buffer pauses on the desktop. Turn it off to test.
- Free space: EZE stops recording if less than about 1.5 GB is left on the drive. Free some space or choose another folder.
- If you use **Hide Mode → Private programs** and one was in front for the whole moment, there is nothing to save.

## Black, frozen or stuttering video

- Windows sometimes takes the screen away from all recorders (a UAC prompt, the lock screen, a game switching display mode). EZE notices and starts the capture again by itself.
- Try another **Encoder** in **Settings → EZE Record → Picture**, or lower the frame rate or resolution.
- On laptops with two graphics cards, make sure Windows runs EZE on the same card as the game.

## No sound, or only part of it

- Check **PC sound** and **Microphone** are on and the meters move.
- Choose the right speaker/headset and microphone in **Sound**.
- Switch the **Sound engine** (Automatic / Windows / browser).
- If push-to-talk is on, your voice is only recorded while the key is held.

## A hotkey does nothing

Another program (Discord, a game, the GPU overlay) may already use it. Choose a different combination in **Settings → EZE Record → Hotkeys**.

## The phone cannot open the page

- The phone and PC must be on the same Wi-Fi network.
- Guest networks often block devices from seeing each other; use your main network.
- Allow EZE in Windows Firewall when Windows asks.

## Windows SmartScreen blocks the installer

Click **More info**, then **Run anyway**.

## Live (beta) does not connect

- Paste the stream key again from Twitch (**Creator Dashboard → Settings → Stream**).
- Try a lower quality if your upload is slow.
- Start with **Test stream** on and check the result in Twitch Inspector.

## Still stuck

Open **Problem or idea** in the app, describe what happened and tick **Attach the app's log**. The log leaves out your clips and your Windows user name. You can also ask in the [Discord](https://discord.gg/ezecore).
