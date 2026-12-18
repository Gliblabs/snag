# Getting Snag onto other people's Macs

## The problem
A Mac app that isn't signed and notarized by Apple shows a scary warning the first time someone opens it. That is the single biggest thing that will make people give up, so it's worth planning for.

## Options, from free to polished

1. **Free: unsigned zip on GitHub Releases.**
   Works, but users must go to System Settings, Privacy & Security, and click Open Anyway once (on macOS 15 and newer the old right-click Open trick no longer skips the warning). Say this clearly in the README (it already does).
   Power users can also run `xattr -cr /Applications/Snag.app` in Terminal to clear the quarantine flag.

2. **Free-ish: build from source.**
   Anyone with Xcode can build and run it. Fine for developers, not for normal people.

3. **$99 a year: Apple Developer Program, then sign and notarize.**
   Removes the warning completely. This is what makes an app feel "real". Worth doing once Snag has a few real users. Xcode does most of it: Product, Archive, Distribute App, Developer ID, then Notarize.

4. **After option 3: Homebrew cask.**
   Lets people install with `brew install --cask snag`. As of September 2026, Homebrew's official cask repository no longer accepts or keeps casks that aren't signed with a Developer ID and notarized, and it no longer helps users get around Gatekeeper (Workbrew's write-up of Homebrew 5.0 says this). So an unsigned Snag cannot go in. Official casks also have a popularity bar (I haven't confirmed the exact numbers, check Homebrew's "Acceptable Casks" page before submitting).

5. **After option 3: automatic updates with Sparkle.**
   Sparkle is the standard open-source update framework for Mac apps. It adds "Check for updates" and installs new versions itself. It needs signing to be useful.

## Other things that matter for a public release
- Put a version number in the About card and keep it in step with the GitHub release tag.
- Test on a clean Mac (or a new user account) so you see the real first-launch experience: tool setup, the Gatekeeper warning, the Downloads folder permission.
- Test on both Apple Silicon and Intel if you can. The app's own tools download the right build for the Mac.
- Keep a short "Known limits" list in the README so people don't file bugs for things that can't work (Instagram profiles, logged-in-only content).

## Legal notes (not legal advice)
- yt-dlp, ffmpeg and Deno are downloaded by the app on first launch, not shipped in your repo, which keeps your licensing simple. Credit them in the README (it does).
- Many sites' terms of service forbid downloading. Keep the README's responsible-use note and don't market Snag for piracy.
- Keep the app free of ads and trackers. It's part of why people will trust it.

## The Mac App Store: realistic answer is no (for this version of Snag)

Apple's App Review Guidelines (quoted from developer.apple.com) block it in three separate ways:

- **5.2.3 Audio/Video Downloading:** apps "should not ... include the ability to save, convert, or download media from third-party sources (such as Apple Music, YouTube, SoundCloud, Vimeo, etc.) without explicit authorization from those sources." Snag's whole purpose is this, and YouTube hasn't authorized it. This alone would get it rejected.
- **2.4.5(iv):** Mac App Store apps "may not download or install standalone apps, kexts, additional code, or resources to add functionality." Snag downloads yt-dlp, ffmpeg and Deno on first launch.
- **2.4.5(i):** Mac App Store apps must be sandboxed. Snag runs with the sandbox off so it can launch those tools.

Even a rewritten sandboxed version would still hit 5.2.3. Don't spend the $99 hoping for the App Store. Spend it on Developer ID signing and notarization instead, which fixes the Gatekeeper warning and unlocks Homebrew.

## Recommended path
1. Now: GitHub Releases with the unsigned zip and the Open Anyway steps.
2. When people start using it: join the Apple Developer Program ($99/yr), sign and notarize.
3. Then: Homebrew cask (official, once it meets their rules) and Sparkle updates.
4. Skip the Mac App Store.
