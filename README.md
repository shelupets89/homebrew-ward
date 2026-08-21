# homebrew-ward

Homebrew tap for [Ward](https://github.com/shelupets89/ward), a macOS menu-bar utility.

```bash
brew install shelupets89/ward/ward && ward
```

`ward` is the second half because Homebrew's install sandbox is not permitted to write to `/Applications`; chaining it makes that one line to paste rather than two things to do. See below.

Use the fully-qualified name. Homebrew auto-trusts a formula you name in full; `brew tap` followed by `brew install ward` is refused as coming from an untrusted tap.

## Why this builds from source

Ward has no Apple Developer ID, so it cannot be notarized. Anything downloaded arrives carrying `com.apple.quarantine`, which is what makes macOS check an app with Gatekeeper when you open it — and for an unnotarized app that check produces a dialog offering only *Move to Trash* and *Done*. There is no Open button in it.

Compiling on your own machine sidesteps that rather than fighting it. Nothing is downloaded, so nothing is quarantined, so the check never runs. `brew upgrade ward` then covers updates with no Sparkle, no signing keys and no appcast.

This is a workaround, and the README does not pretend otherwise. Notarization remains the real fix.

## Two things worth knowing

**Homebrew cannot put the app in `/Applications`.** Its install sandbox is not permitted to write there, and no formula-side mechanism reaches it either. So the formula installs a small `ward` command into `bin` — the one directory Homebrew *does* link onto your `PATH` — and that writes the symlink:

```bash
ward
```

Running it again is harmless: it re-opens Ward and reports the link is already in place. It will not touch a `Ward.app` it did not put there, so an existing DMG install is left alone rather than replaced.

The link points at the version-independent path, so upgrades need no relink. `brew uninstall ward` leaves it dangling, and nothing else cleans it up:

```bash
rm /Applications/Ward.app
```

**The Accessibility grant does not survive an upgrade.** Ward is ad-hoc signed, and macOS ties a grant to the exact binary. Every upgrade recompiles into one it considers a different app — measured, not assumed. Cleaning Mode needs re-granting afterwards.

## Maintenance

`Formula/ward.rb` is written only by [Ward's release workflow](https://github.com/shelupets89/ward/blob/main/.github/workflows/release.yml), which renders it from a reviewed template, proves it installs, and checks the result carries no quarantine attribute — all before publishing here. Don't hand-edit it; the next release will overwrite it.
