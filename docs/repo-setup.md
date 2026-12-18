# GitHub setup checklist

**Repo name:** snag

**About (the short line at the top right):**
Free, open-source Mac app to download video, audio, pictures and GIFs from a link. No ads, no accounts.

**Topics:** macos, swift, swiftui, yt-dlp, video-downloader, youtube-downloader, tiktok-downloader, mp3, open-source, no-ads

**Social preview:** upload `assets/social-preview.png` (Settings, then Social preview).

**First release:**
1. In Xcode: Product, then Archive, then Distribute App, then Copy App.
2. Zip the app as `Snag.zip`.
3. On GitHub: Releases, then Draft a new release, tag `v1.0.0`, title "Snag 1.0.0", paste the 1.0.0 notes from CHANGELOG.md, attach `Snag.zip`.

**Then update the placeholders in the app** (Tools.swift, `enum AppLinks`):
- `github`: your repo link
- `coffee`: your Buy Me a Coffee link

**Also replace** `Gliblabs` and `your-name` in README.md, CONTRIBUTING.md and `.github/ISSUE_TEMPLATE/config.yml`.
