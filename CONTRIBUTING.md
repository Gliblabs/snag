# Contributing to Snag

Thanks for helping. Small fixes and big ideas are both welcome.

## Reporting a bug

Use **Report a problem** inside the app (Settings or the About card). It collects the details for you and opens a GitHub issue. Or [open an issue](../../issues/new/choose) yourself and include:

- the link that failed (if it's not private)
- what you expected and what happened
- your macOS version and the Snag version

## Suggesting a feature

Open an issue using the **Feature request** template. Say what you're trying to do, not just what to build.

## Code changes

1. Fork the repo and make a branch.
2. Open the project in Xcode and press Cmd+R to run it.
3. Keep changes small and focused. One pull request, one idea.
4. Describe what changed and how you tested it.

### Where things live

- `ContentView.swift`: the main screen, queue, history and download logic
- `SettingsView.swift`: Settings, About and the Report a problem page
- `Tools.swift`: themes, link lookups and the tool downloader (yt-dlp, ffmpeg, Deno)
- `MyApp.swift`: the app entry point

## Style

- Plain, readable Swift. Short functions with clear names.
- Error messages say what went wrong and what to do next, in plain words.
- No trackers, no analytics, no accounts. Ever.
