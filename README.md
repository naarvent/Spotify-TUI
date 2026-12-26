# Spotify-TUI has moved to [spt-tui](https://github.com/naarvent/spt-tui)

**Everything is now at https://github.com/naarvent/spt-tui.** This repository is no longer updated.

## Why

- **The name.** Spotify is a trademark that this project has no right to use in its name, so it is now called **spt-tui**.
- **Spotify's rules.** The old code and releases did not follow Spotify's current rules for developers, so they have been removed. spt-tui starts from a clean history and, for Spotify, uses only its official Web API with your own developer app.

## Where to go

- [Code and README](https://github.com/naarvent/spt-tui)
- [Download the latest release](https://github.com/naarvent/spt-tui/releases/latest)
- [Installation guide](https://github.com/naarvent/spt-tui/wiki/Installation)
- [Wiki](https://github.com/naarvent/spt-tui/wiki)
- [Report a problem](https://github.com/naarvent/spt-tui/issues)

## Coming from 1.0

The package has a new name, so install it again:

```bash
pipx uninstall spotify-tui
pipx install "spt-tui[ytmusic,subsonic] @ git+https://github.com/naarvent/spt-tui.git"
```

On Windows, download the new installer from the releases page. The old `Spotify_TUI` folder under Documents is no longer read: see [Data folder](https://github.com/naarvent/spt-tui/wiki/Installation#data-folder).
