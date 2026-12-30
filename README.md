# Dynamic Subtitles: Transcripts

Shared subtitle translations for the [Dynamic Subtitles](https://github.com/Tybonsai/dynamic-subtitles) browser extension.

## Using them

- **With the extension:** nothing to set up. It reads this repository and offers matching subtitles while you watch, or you can browse them in its **Library** tab.
- **Without it:** open `translations/`, pick a show, and download the `.srt` or `.vtt` file for any player that supports subtitles.

## Layout

- `catalog.json`: index of every translation (show, episode, language, platform ID, file paths). The extension reads this first.
- `translations/<show>/<episode>.<language>.<hash>.vtt` and `.srt`: the subtitles.

## Adding translations

From a checkout of the main repository, with this one cloned next to it:

```powershell
python scripts/export_transcripts.py ../dynamic-subtitles-transcripts
```

Then commit and push here.
