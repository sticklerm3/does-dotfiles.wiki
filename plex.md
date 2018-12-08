# Plex

Various notes, config options and resources for configuring or troubleshooting Plex Media Server, all in one place!

## Plex Media Server

### PMS CLI

PMS has a CLI scanner built in, it can be found at `/Applications/Plex\ Media\ Server.app/Contents/MacOS/Plex\ Media\ Scanner` assuming that PMS is intalled to `/Applications/`. Add `alias pms="/Applications/Plex\ Media\ Server.app/Contents/MacOS/Plex\ Media\ Scanner"` to your `.bash_profile` or `.zshrc` to have an alias instead of typing the full path. 

#### General Syntax

```sh
$ /path/to/Plex Media Scanner --command
```

#### From the help page:

```
Plex Media Scanner (c) 2010-2014 Plex Development Team.

  -h, --help           Display this message.
  -v, --verbose        Show more output.
  -p, --progress       Show special progress output.
  --log-file-suffix    Specify suffix for log file.

 Actions:

  -r, --refresh        Refresh the metadata.
  -a, --analyze        Analyze media information.
  --analyze-deeply     Fully read and perform deep media analysis.
  -b, --index          Generate a media index file.
  -s, --scan           Scan for new media.
  -i, --info           Get information.
  -l, --list           List.
  -g, --generate       Regenerate thumbnails/fanart.
  -t, --tree           Show a section tree.
  -w, --reset          Delete all media out of a section.
  -n, --add-section  --type <type:1,2,8> --agent  --location  --lang  Add a new section.
  -D, --del-section    Delete a section.

 Items to which actions apply:

  -c, --section        A library section ID.
  -o, --item           An item ID.
  -d, --directory      A directory path.
  -f, --file           A file.

 Modifiers to actions:

  -x, --force          Force an operation (e.g. refresh).
  --no-thumbs          Do not regenerate thumbs when analyzing.
  --chapter-thumbs-only   Only generate chapter thumbnails during generate pass
  --thumbOffset  Percent offset into video for thumbnail image generated during media analysis.
  --artOffset    Percent offset into video for fanart image generated during media analysis.
```
### Examples

> I will be using `pms` instead of `/path/to/Plex Media Scanner/` below. If you created a different alias, or didn’t at all, the full path will need to be used. 

#### To get a list of your libraries and their ID’s:

```sh
$ pms --list
   29: Movies
   31: Music
   30: TV Shows
```
#### List the items in a library:


```sh
$ pms --tree --section 29
* A Bug's Life [1998]
   * /Users/exampleuser/Movies/Media/Movies/A Bug's Life (1998).mkv
* Cars [2006]
   * /Users/exampleuser/Movies/Media/Movies/Cars (2006).mkv
* Enchanted [2007]
   * /Users/exampleuser/Movies/Media/Movies/Enchanted (2007).mkv
...
```
#### Scan and refresh a library:

```sh
$ pms --scan --refresh ---section 29
```

#### Generate video thumbnails for item ID 147

```sh
$ pms --index --item 147
```

### Plugins

Plugin Locations(mac): `~/Library/Application Support/Plex Media Server/Plug-ins`

### Transferring Libraries to a new device

Copy library data from the source library. On Mac, open Finder and go to  `~/Library/Application Support/Plex Media Server/`. Additional settings are contained in a .plist at `~/Library/Preferences/com.plexapp.plexmediaserver.plist`

## plexamp keyboard commands

**space** - _toggle play/pause_

`l`- show lyrics _(that’s a lowercase "L")_

`esc` - hide lyrics, play queue, or discovery

`/` - toggle the visualizer on or off

`,` - previous visualizer

`.` - next visualizer

> There are other keybinds or general keys that are available even when Plexamp is not the focused app.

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


## Resources

### Official

- [Plex CLI Doc](https://support.plex.tv/articles/201242707-plex-media-scanner-via-command-line/)
- [Support Articles](https://support.plex.tv/articles/)

### From the Community

- [Export Tool](https://github.com/ukdtom/ExportTools.bundle)