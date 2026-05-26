# Chrome Balanced

`Chrome Balanced.app` is a lightweight macOS launcher for Google Chrome.
It keeps Chrome itself untouched, but starts it with a separate low-memory profile and a smaller process footprint.

## Requirements

- macOS
- Google Chrome installed at `/Applications/Google Chrome.app`

## Install

Copy `Chrome Balanced.app` to `~/Applications` or `/Applications`, then open it.

On first launch it automatically:

- Creates the profile directory at `~/.config/chrome-balanced/profile`.
- Creates or refreshes `~/bin/chrome-balanced`.
- Creates or refreshes `/usr/local/bin/chrome-balanced` when that directory is writable.
- Falls back to `/opt/homebrew/bin/chrome-balanced` when Homebrew's bin directory is writable.

## What It Does

Chrome is launched with:

```text
--user-data-dir=~/.config/chrome-balanced/profile
--disable-background-mode
--disable-notifications
--process-per-site
--renderer-process-limit=2
--enable-features=HighEfficiencyModeAvailable
--force-fieldtrials=MemorySaver/Enabled
```

GPU is enabled by default.

## Optional Modes

Disable GPU for lower memory use:

```bash
CHROME_BALANCED_DISABLE_GPU=1 chrome-balanced
```

Disable images:

```bash
CHROME_BALANCED_NO_IMAGES=1 chrome-balanced
```

Change renderer limit:

```bash
CHROME_BALANCED_RENDERERS=4 chrome-balanced
```

Use a custom profile path:

```bash
CHROME_BALANCED_PROFILE="$HOME/.config/chrome-balanced-work/profile" chrome-balanced
```

## Notes

Opening the original `Google Chrome.app` still uses the normal Chrome profile.
Opening `Chrome Balanced.app` uses the separate balanced profile.
