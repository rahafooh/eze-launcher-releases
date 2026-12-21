# Instant replay

Instant replay keeps the last moments of your screen ready to save. When something happens, press a key and it becomes a clip.

## How it works

While replay is on, EZE records your screen into short pieces on disk and keeps only the newest ones, enough to cover the length you chose. When you press the save key, it joins those pieces into an MP4 without encoding them again, so saving takes a second or two and keeps the full quality. The next replay starts where the last one ended, so you never get the same moment twice.

## Turn it on

1. Open **Record**.
2. Turn on **Instant replay**.
3. Set **How far back**: from 10 seconds up to 20 minutes (the default is 60 seconds).
4. Optional: **Only while a game is running** pauses the buffer on the desktop.

![Replay settings](../assets/docs/replay-settings.png)
<!-- Screenshot: the replay switch and length on the Record page. -->

## Save a replay

Press **Alt+F10** (change it under **Settings → EZE Record → Hotkeys**). The clip is saved to:

```
Videos\EZE Record\<game name>\<game name> <date> <time>.mp4
```

Clips recorded on the desktop go to `Videos\EZE Record\Desktop`. You can choose another main folder in **Settings → EZE Record → Saving & space**.

## Tips

- **Bookmarks:** press **Alt+F6** at a moment you want to find later. It shows on the clip's timeline.
- **Longer replay, more disk space:** the buffer lives on disk, so a 20-minute replay at high quality needs more free space than a 30-second one.
- **Recording while replay runs:** you can start a full recording at any time; the replay keeps working.
- **Hide Mode:** keep private programs out of your replays. See [Settings](settings.md#hide-mode).
- **From your phone:** EZE Remote (on the Phone page) has a *Save replay* button.

## If a replay does not save

See [Troubleshooting](troubleshooting.md#replay-does-not-save).
