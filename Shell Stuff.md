# Shell Stuff

These instructions are to install shells via Homebrew. If Homebrew is not already installed use the script below to install. For installation options, go to [Homebrew's webpage](https://brew.sh/) or the Homebrew section of Mac-Os-Notes.md.

```ruby
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Use [Mackup](https://github.com/lra/mackup) to restore most of my dotfiles with the command `mackup restore` when on a computer with Dropbox installed. For a computer without my own Dropbox configured, im currently wroking on a dotfile repo so i can clone my settings into it.

## fish

_The friendly interactive shell_

Install with `brew install fish`. I can restore my config, functions and omf files with `mackup restore`.

#### To change fish to your default shell:

```sh
echo $(brew --prefix)/bin/fish | sudo tee -a /etc/shells
chsh -s $(brew --prefix)/bin/fish
```

### Oh My Fish

You can get started right away with the default setup by running this in your terminal:

```sh
curl -L https://get.oh-my.fish | fish
```

### My Fish Functions

<<<<<<< HEAD
Using Mackup, functions will be restored to their default installation location (`~/.config/fish/functions`). If your Dropbox is unavailable, use git:

```sh
git clone git@github.com:sticklerm3/my-mac-fish-functions.git $HOME/.config/fish/Functions
```

- **afk:** locks your screen for when youre going away from keyboard.
- **airlink:** makes a symbolic link to usr/local/sbin for the hidden mac airport command.
- **airscan:** scans network using the airport command.
- **brewup:** thourough brew update & cleanup.
- **dscleanup:** recursively deletes .DS_Store files.
- **fastbackup:** temporarily speeds up backups.
- **flushdns:** DNS Flush.
- **fucktrash:** say "fuck you" to trash!
- **fuckyou**: say fuck you to a directory or file (`rm -Rf`).
- **lscleanup:** cleans up launch services to remove doubles from recents menus.
- ** manp:** opens a manpage in preview creating a PDF of it.
- **shutitdown:** Dealbreaker! Shut it down!
- **spotoff:** disables Spotlight indexing.
- **spoton:** enables Spotlight indexing.
- **sysupdater:** a way to update various software packages, all from one command!
- **tmstatus:** wrapper for the undocumented command `tmutil status`.
- **yt:** youtube-dl shortcut.
- **ytx:** youtube-dl shortcut to extract audio.
=======
-   **afk:** locks your screen for when youre going away from keyboard.
-   **airlink:** makes a symbolic link to usr/local/sbin for the hidden mac airport command.
-   **airscan:** scans network using the airport command.
-   **brewup:** thourough brew update & cleanup.
-   **dscleanup:** recursively deletes .DS_Store files.
-   **fastbackup:** temporarily speeds up backups.
-   **flushdns:** DNS Flush.
-   **fucktrash:** say "fuck you" to trash!
-   **fuckyou**: say fuck you to a directory or file (`rm -Rf`).
-   **lscleanup:** cleans up launch services to remove doubles from recents menus.
-   **manp:** opens a manpage in preview creating a PDF of it.
-   **shutitdown:** Dealbreaker! Shut it down!
-   **spotoff:** disables Spotlight  indexing.
-   **spoton:** enables Spotlight indexing.
-   **sysupdater:** a way to update various software packages, all from one command!
-   **tmstatus:** wrapper for the undocumented command `tmutil status`.
-   **yt:** youtube-dl shortcut.
-   **ytx:** youtube-dl shortcut to extract audio.
>>>>>>> 5e6104d638403aaa3a4852c6b8dfdfd2c723ef9c

## zsh

Intall with homebrew: `brew install zsh`. The following script will copy the path to the installed shell to `/etc/shells` and then change your default shell to the new installed version:

```ruby
sudo -s 'echo /usr/local/bin/zsh >> /etc/shells' && chsh -s /usr/local/bin/zsh
```

**NOTE: You must log out and back in for these changes to take effect!**

#### Homebrew installed zsh add ons:

- `brew install zsh-autosuggestions`
- `brew install zsh-lovers`
- `brew install zsh-syntax-highlighting`
- `brew install zsh-history-substring-search`

Add these lines to the bottom of your `.zshrc` to enable the formulas installed above:

```zsh
source /usr/local/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
source /usr/local/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source /usr/local/share/zsh-history-substring-search/zsh-history-substring-search.zsh
```

### oh-my-zsh

Oh-my-zsh is a plugin manager for the zsh shell. To install, paste the script below into your terminal.

```shell
$ sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

#### My oh-my-zsh custom plugins

**noreallyjustfuckingstopalready** - Resets the DNS cache correctly for whichever version of MacOS (or OS X) youre on. To install:

```zzh
cd ~/.oh-my-zsh/custom/plugins
git clone git@github.com:eventi/noreallyjustfuckingstopalready.git
```

Then add to your plugins list in your `.zshrc`:

```zsh
plugins+=(noreallyjustfuckingstopalready)
```

**zsh-better-npm-completion** - Better completion for `npm`

```zsh
git clone https://github.com/lukechilds/zsh-better-npm-completion ~/.oh-my-zsh/custom/plugins/zsh-better-npm-completion
```

Then load as a plugin in your `.zshrc`

```zsh
plugins+=(zsh-better-npm-completion)
```

**zsh-autosuggestions** - fish like autosuggestions for zsh

Clone this repository into `$ZSH_CUSTOM/plugins` (by default `~/.oh-my-zsh/custom/plugins`)

```zsh
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

Add the plugin to the list of plugins for Oh My Zsh to load (inside `~/.zshrc`):

```zsh
plugins=(zsh-autosuggestions)
```

**zsh-completions**

Clone the repository inside your oh-my-zsh repo:

```zsh
git clone https://github.com/zsh-users/zsh-completions ~/.oh-my-zsh/custom/plugins/zsh-completions
```

Enable it in your `.zshrc` by adding it to your plugin list and reloading the completion:

```zsh
plugins=(… zsh-completions)
autoload -U compinit && compinit
```
