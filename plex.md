# Plex

## Plex Media Server

## plexamp keyboard commands

**space** - _toggle play/pause_

`l`- show lyrics _(that’s a lowercase “L”)_

`esc` - hide lyrics, play queue, or discovery

`/` - toggle the visualizer on or off

`,` - previous visualizer

`.` - next visualizer

_There are other keybinds or general keys that are available even when Plexamp is not the focused app._

### Universal Commands

**Media keys ⏪⏯⏩- previous/next track and play/pause toggle** (general media keys for the macOS platform)

**Bring Plexamp to the foreground and focus search**
Mac: `Shift+Command+Space`

**Rate the currently playing track 1-5 stars (0 clears the current rating)**
Mac `Shift+Command+Control+Option+0-5`

**Volume Up or Down**
Mac: `Command+Option+Up` / `Command+Option+Down`

## Tautulli

### Preferred Installation method:

```sh
$ cd /Applications
$ git clone https://github.com/Tautulli/Tautulli.git
$ cd Tautulli
$ python Tautulli.py
```

Tautulli will be loaded in your browser or listening on <http://localhost:8181>.

### Installing as a daemon

Tested on Mac OS X 10.11.3. Assumes Tautulli is installed to `/Applications/Tautulli`

If you need to specify a version of Python, edit `com.Tautulli.tautulli.plist`

-   Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
-   `cp /Applications/Tautulli/init-scripts/init.osx ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`
-   To start Tautulli run `launchctl load ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`
-   To stop Tautulli run `launchctl unload ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`

## Plex Connect
