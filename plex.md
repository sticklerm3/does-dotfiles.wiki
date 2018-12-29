# Plex

Various notes, config options and resources for configuring or troubleshooting Plex Media Server, all in one place!

<details>

  <summary><strong>Table of Contents</strong></summary>
<!-- TOC -->

- [Plex](#markdown-header-plex)
  - [Plex Media Server](#markdown-header-plex-media-server)
    - [Movies](#markdown-header-movies)
    - [Music](#markdown-header-music)
    - [TV-Shows](#markdown-header-tv-shows)
  - [PMS CLI](#markdown-header-pms-cli)
  - [Plexamp](#markdown-header-plexamp)
    - [Plexamp keyboard commands](#markdown-header-plexamp-keyboard-commands)
    - [Universal Commands](#markdown-header-universal-commands)
  - [Tautulli](#markdown-header-tautulli)
    - [Installation](#markdown-header-installation)
  - [Plex Connect](#markdown-header-plex-connect)
  - [Resources](#markdown-header-resources)
    - [Tautulli](#markdown-header-tautulli_1)

<!-- /TOC -->
</details>

## Plex Media Server

There are 5 kinds of media that Plex scans and organizes.

- Movies
- Music
- TV Shows
- Photos
- Videos (Home & Personal Videos)

### Movies

While plex makes it easier for you to enjoy your media without as much of a hassle as adding the metadata, configuriaton and so on, making sure you store your files and name them correctly is crucial to it finding everything and labeling it correctly. Below is a typical path of folders how media should be arranged.

```
/Media
  /Movies
    movie content
  /Music
    music content
  /TV Shows
    television content
```

> NOTE: It is **strongly suggested** that you keep movies and televsion shows in seperate directories.

#### Naming Conventions

Individual movie files dont need to be locaated in a directory or folder. If its stand alone media, its perfectly fine wherever your `Movies` library folder is located. .For stand-alone movies, the corrent syntax is `MovieTitle (release year).ext`

```
/Movies
  Batman  (1989).mpv
  Batman Begins (2003).mkv
  ...
```

If you have external media with to go with a movie as well (movie posters, subtitles, fanart...) it is best to put the movie with its associated media in nested folders. Name the containing foler the same as the movie file.

```
/Movies/MovieName (release year)/MovieName (release year).ext
```

Below is an examle of a bath using a variety of movie storage methods:

```
/Movies
  /Batman (1989)
    Batman (1989).mkv
  Batman Returns (1992).mkv
  /Batman Begins (2005)
    Batman Begins (2005).mkv
    Batman Begins (2006).mp4
    poster.jpg
...
```

When unsure how to properly name your media, I usually refer to the source the scanning agent uses. More information on how to name movies can be found [here.](https://support.plex.tv/articles/200381023-naming-movie-files/)

#### Movie Agents & Scanners

For movies, the default agent is the `Plex Movie` agent and it gets information from a variety of sources online like [The Movie Database][0e63a4e3], [IMDB][4d99696a], [Rotten Tomatoes][c7989c64], & more. Its [strongly recommended](https://support.plex.tv/articles/200241558-agents/) yo use this as the default and use [The Movie Database][0e63a4e3] agent for specific metadata, since this agent only used the one source. This is also why its important to store your movies and videos seperately since they scan for different criteria.

[0e63a4e3]: https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwj3xpTO-cPfAhUJ04MKHR3lAM8QFjAAegQIAxAC&url=https%3A%2F%2Fwww.themoviedb.org%2Fen&usg=AOvVaw14rqfSbBzQFKOYt-GPRwZf "TMDB"
[4d99696a]: https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=2ahUKEwiHj-bg-cPfAhVs7oMKHVPBAtUQFjAAegQIARAC&url=https%3A%2F%2Fwww.imdb.com%2F&usg=AOvVaw0bfSGQSfl6hZdrs13lj3BU "IMDB"
[c7989c64]: https://www.rottentomatoes.com "RottenTomatoes"

#### Pre-rolls

![](https://media.giphy.com/media/BjJrF7IyjyXUA/giphy.gif)

Pre-roll videos are a short video that you can set to play before a movie, and give that authentic theater experience! More info about pre-roll videos can be found [here.](https://support.plex.tv/articles/202920803-extras/). When configuring your pre-roll video enter the path to prerolls, separates by commas to play multiple vids before movies. Separate with a colon to select which to play at random.

```
/Volumes/Batdrive/Plex Prerolls/MATTFLIX.mp4,/Volumes/Batdrive/Plex Prerolls/Drive-in—OurFeaturePresentation-Colorswirl.divx;/Volumes/Batdrive/Plex Prerolls/PLEXHUB (2017).m4v,/Volumes/Batdrive/Plex Prerolls/Drive-in—OurFeaturePresentation-Colorswirl.divx;
```

### Music

### TV-Shows

## PMS CLI

PMS has a CLI (Command Line Interface) scanner built in, it can be found at `/Applications/Plex\ Media\ Server.app/Contents/MacOS/Plex\ Media\ Scanner` assuming that PMS is intalled to `/Applications/`. Add `alias pms="/Applications/Plex\ Media\ Server.app/Contents/MacOS/Plex\ Media\ Scanner"` to your `.bash_profile` or `.zshrc` to have an alias instead of typing the full path.

#### General Syntax

```sh
$ /path/to/Plex Media Scanner --command
```

**From the help page:**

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

**examples:**

> _I will be using `pms` instead of `/path/to/Plex Media Scanner/` below. If you created a different alias, or didn’t at all, the full path will need to be used._

**To get a list of your libraries and their ID’s:**

```sh
$ pms --list
   29: Movies
   31: Music
   30: TV Shows
```

**List the items in a library:**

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

**Scan and refresh a library:**

```sh
$ pms --scan --refresh —-section 29
```

**Generate video thumbnails for item ID 147**

```sh
$ pms --index --item 147
```

## Plexamp

Plexamp is a desktop based mini-player for Plex inspired by winamp. More information, incluidng the download link can be found [here](https://www.plex.tv/plex-labs/). Easily install on mac with `brew`

```sh
$ brew cask install plexamp
```

### Plexamp keyboard commands

<kbd>Space</kbd> - toggle play/pause  
<kbd>l</kbd> - show lyrics _(that’s a lowercase “L”)_  
<kbd>Esc</kbd> - hide lyrics, play queue, or discovery  
<kbd>/</kbd> - toggle the visualizer on or off  
<kbd>,</kbd> - previous visualizer  
<kbd>.</kbd> - next visualizer

> There are other keybinds or general keys that are available even when Plexamp is not the focused app.

### Universal Commands

<kbd>Shift</kbd> + <kbd>Command</kbd> + <kbd>Space</kbd> - Bring Plexamp to the foreground and focus search  
<kbd>Shift</kbd> + <kbd>Command</kbd> + <kbd>Control</kbd> + <kbd>Option</kbd> + <kbd>0-5</kbd> - Rate the currently playing track 1-5 stars _(0 clears the current rating)_  
<kbd>Command</kbd> + <kbd>Option</kbd> + <kbd>Up</kbd> - Volume Up  
<kbd>Command</kbd> + <kbd>Option</kbd> + <kbd>Down</kbd> - Volume Down  
Media keys ⏪ ⏯ ⏩ - previous/next track and play/pause toggle

## Tautulli

Tautulli is a open source python program that monitors plex usage and so much more. More information can be found at [Tautulli.com](https://tautulli.com). Its open sourced so you can evaluate the code yourself and ensure you arent installing anything harmful or deceitful before you set it up, the repo can be found [here][9d3eaa7e]. For Tautulli support, I find the [wiki][fbc4173b] especially useful. A very basic installation guide is below, read the documentaton for more help.

### Installation

**Preferred Installation method:**

```sh
$ cd /Applications
$ git clone https://github.com/Tautulli/Tautulli.git
$ cd Tautulli
$ python Tautulli.py
```

Tautulli will be loaded in your browser or listening on <http://localhost:8181>.

**Installing as a daemon**

Tested on Mac OS X 10.11.3. Assumes Tautulli is installed to `/Applications/Tautulli`

If you need to specify a version of Python, edit `com.Tautulli.tautulli.plist`

- Make sure Tautulli is shutdown. `Tautulli > Settings > Shutdown`
- `cp /Applications/Tautulli/init-scripts/init.osx ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`
- To start Tautulli run `launchctl load ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`
- To stop Tautulli run `launchctl unload ~/Library/LaunchAgents/com.Tautulli.tautulli.plist`

## Plex Connect

## Resources

- [Export Tool](https://github.com/ukdtom/ExportTools.bundle)
- [Plex CLI Doc](https://support.plex.tv/articles/201242707-plex-media-scanner-via-command-line/)
- [Support Articles](https://support.plex.tv/articles/)
- [Plex Pre-Rolls](https://support.plex.tv/articles/202920803-extras/)

### Tautulli

- [Tautulli Wiki][fbc4173b]
- [Tautulli on Github][9d3eaa7e]

  [fbc4173b]: https://github.com/Tautulli/Tautulli-Wiki/wiki "Tautulli Wiki"
  [9d3eaa7e]: https://github.com/Tautulli/Tautulli "Tautulli Repo"
