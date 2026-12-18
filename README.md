<p align="center">
  <img src="assets/icon.png" width="120" alt="Snag">
</p>

<h1 align="center">Snag</h1>

<p align="center">
  Paste a link. Get the file. No ads, no accounts, no tracking.<br>
  A free, open-source media downloader for macOS.
</p>

<p align="center">
  <a href="https://github.com/Gliblabs/snag/releases/latest">Download</a> ·
  <a href="https://github.com/Gliblabs/snag/issues/new/choose">Report a problem</a> ·
  <a href="https://buymeacoffee.com/your-name">Buy me a coffee</a>
</p>

---

## What it does

Paste a link, pick **Video** or **Audio**, press Download. Snag saves the file to your Mac.

- **Video** as MP4, MKV, WebM, MOV or AVI, up to 4K
- **Audio** as MP3, M4A, Opus, FLAC, WAV or OGG
- **Pictures and GIFs** from direct links, Reddit, Imgur, Giphy, Tenor and Pinterest
- **Whole playlists, channels and TikTok profiles** in one go (it asks you to confirm first)
- **Queue and history** with thumbnails, real progress, speed and time left
- Paste **several links at once**, one per line
- **Themes**, light and dark mode, and a terminal-style font option
- **Nothing to install first**: Snag sets up its own download tools the first time you open it and keeps them updated

It works with YouTube, TikTok, Instagram (single posts and reels), Reddit, X and a long list of other sites.

## Privacy

Snag has no accounts, no ads and no analytics. It doesn't send anything about you anywhere. Links you paste are only used to download the file you asked for.

## Install

1. Download the latest `Snag.zip` from [Releases](https://github.com/Gliblabs/snag/releases/latest).
2. Unzip it and drag **Snag** into your Applications folder.
3. The first time, macOS will say it can't verify the app (Snag isn't from the App Store). Open **System Settings, then Privacy & Security**, scroll down and click **Open Anyway**. You only do this once. On macOS 14 and older, right-clicking the app and choosing **Open** also works.
4. Wait a moment while Snag sets itself up, then paste a link.

Needs macOS 14 or newer.

## Build it yourself

1. Clone this repo.
2. Open `Snag.xcodeproj` in Xcode.
3. Press **Cmd+R**.

The app is written in SwiftUI. There are no package dependencies.

## How it works

Snag is a friendly front end for [yt-dlp](https://github.com/yt-dlp/yt-dlp), [ffmpeg](https://ffmpeg.org) and [Deno](https://deno.com). It downloads those tools into its own folder in `~/Library/Application Support/Snag Media Downloader/` on first launch and updates yt-dlp each time you open the app. They are not bundled with this repository.

## Known limits

- **Instagram profiles can't be downloaded.** Instagram only shows them to signed-in users, and Snag doesn't ask for your login. Single reels and posts work.
- Some Reddit and other links can fail if the site blocks logged-out visitors.
- Private, age-restricted or paid content that needs a login isn't supported.

## Please use it responsibly

Only download things you have the right to download: your own videos, things in the public domain, things whose license allows it, or for personal use where your local law allows it. You are responsible for how you use Snag. Respect creators and the sites' terms of service.

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Support

Snag is free and always will be. If it saved you some time and you'd like to say thanks, you can [buy me a coffee](https://buymeacoffee.com/your-name). Totally optional.

## License

[MIT](LICENSE). The tools Snag downloads (yt-dlp, ffmpeg, Deno) have their own licenses.
