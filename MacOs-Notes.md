# Matt Does Dotfiles!

My wiki for notes and resources and I play more with MacOs

# Startup Key Combos

<kbd>R</kbd> - Boots into Recovery Mode

# Homebrew

## First you must make sure you have the XCode CLI tools installed:

```sh
$ xcode-select --install

# Accept user agreement
$ sudo xcodebuild -license accept
```

## To Install Homebrew:

```ruby
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Commonly Used Commands

```sh
# lists formuas free of dependancies
$ brew leaves

# search formulas description for foo
$ brew search --desc foo
```

## Brew Bundle

```sh
# creates a global Brewfile for the system at $HOME/.Brewfile
$ brew bundle dump --global

# Checks installed formula to your global brewfile and informs you what will be (un)/installed before it does so
$ brew bundle cleanup --global --dryrun
```

## Finder

#### Show Hidden Files

```sh
# Show All
defaults write com.apple.finder AppleShowAllFiles true

# Restore Default File Visibility
defaults write com.apple.finder AppleShowAllFiles false
```

#### Remove Protected Flag

```sh
sudo chflags -R nouchg /path/to/file/or/folder
```

#### Show Full Path in Finder Title

```sh
defaults write com.apple.finder _FXShowPosixPathInTitle -bool true
```

#### Path Bar

```sh
# Show
defaults write com.apple.finder ShowPathbar -bool true

# Hide (Default)
defaults write com.apple.finder ShowPathbar -bool false
```

### Hardware Information

#### List All Hardware Ports

```sh
networksetup -listallhardwareports
```

#### Remaining Battery Percentage

```sh
pmset -g batt | egrep "([0-9]+\%).*" -o --colour=auto | cut -f1 -d';'
```

#### Remaining Battery Time

```sh
pmset -g batt | egrep "([0-9]+\%).*" -o --colour=auto | cut -f3 -d';'
```

#### Show Connected Device's UDID

```sh
system_profiler SPUSBDataType | sed -n -e '/iPad/,/Serial/p' -e '/iPhone/,/Serial/p'
```

#### Show Current Screen Resolution

```sh
system_profiler SPDisplaysDataType | grep Resolution
```

#### Show CPU Brand String

```sh
sysctl -n machdep.cpu.brand_string
```

### Infrared Receiver

```sh
# Status
defaults read /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled

# Enable (Default)
defaults write /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled -int 1

# Disable
defaults write /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled -int 0
```

## Safari

### To use backspace to go back a page

```sh
# Enable
defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2BackspaceKeyNavigationEnabled -bool YES

# Disable
defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2BackspaceKeyNavigationEnabled -bool NO
```

### Enable Develop Menu and Web Inspector

```sh
defaults write com.apple.Safari IncludeInternalDebugMenu -bool true && \
defaults write com.apple.Safari IncludeDevelopMenu -bool true && \
defaults write com.apple.Safari WebKitDeveloperExtrasEnabledPreferenceKey -bool true && \
defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2DeveloperExtrasEnabled -bool true && \
defaults write -g WebKitDeveloperExtras -bool true
```

## Spotlight

### Turn Spotlight indexing off:

```sh
$ sudo mdutil -a -i off
```

### Erase the current index for all volumes:

```sh
$ sudo mdutil -E /
```

### To turn spotlight indexing back on:

```sh
$ sudo mdutil -a -i on
```

### Search via Spotlight

```sh
mdfind -name 'searchterm'
```

### Show Spotlight Indexed Metadata

```sh
mdls /path/to/file
```

### SSH

#### Permanently Add Private Key Passphrase to SSH Agent

> Prior to macOS Sierra, ssh would present a dialog asking for your passphrase and would offer the option to store it into the keychain. This UI was deprecated some time ago and has been removed.
>
> Instead, a new UseKeychain option was introduced in macOS Sierra allowing users to specify whether they would like for the passphrase to be stored in the keychain. This option was enabled by default on macOS Sierra, which caused all passphrases to be stored in the keychain.
>
> This was not the intended default behavior, so this has been changed in macOS 10.12.2. ([Source](https://developer.apple.com/library/archive/technotes/tn2449/_index.html))

```sh
ssh-add -K /path/to/private_key
```

Then add to `~/.ssh/config`:

```sh
Host server.example.com
    IdentityFile /path/to/private_key
    UseKeychain yes
```

#### Remote Login

```sh
# Enable remote login
sudo launchctl load -w /System/Library/LaunchDaemons/ssh.plist

# Disable remote login
sudo launchctl unload -w /System/Library/LaunchDaemons/ssh.plist
```

### Wi-Fi

#### Join a Wi-Fi Network

```sh
networksetup -setairportnetwork en0 WIFI_SSID WIFI_PASSWORD
```

#### Scan Available Access Points

Create a symbolic link to the airport command for easy access:

```sh
sudo ln -s /System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport /usr/local/bin/airport
```

Run a wireless scan:

```sh
airport -s
```

#### Show Current SSID

```sh
/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I | awk '/ SSID/ {print substr($0, index($0, $2))}'
```

#### Show Local IP Address

```sh
ipconfig getifaddr en0
```

#### Show Wi-Fi Connection History

```sh
defaults read /Library/Preferences/SystemConfiguration/com.apple.airport.preferences | grep LastConnected -A 7
```

#### Show Wi-Fi Network Passwords

Exchange SSID with the SSID of the access point you wish to query the password from.

```sh
security find-generic-password -D "AirPort network password" -a "SSID" -gw
```

#### Turn on Wi-Fi Adapter

```sh
networksetup -setairportpower en0 on
```

## Time Machine

### Prevent TM from prompting to use new HD's as a backup volume:

```sh
sudo defaults write /Library/Preferences/com.apple.TimeMachine DoNotOfferNewDisksForBackup -bool true
```

### Verify Backups:

```sh
$ sudo tmutil verifychecksums /path/to/backup
```

### List local snapshots:

```sh
$ tmutil listlocalsnapshots /
```

### Temporarily speeds up backups:

```sh
$ sudo sysctl debug.lowpri_throttle_enabled=0
```

## Misc

### AirDrop

```sh
# Enable AirDrop over Ethernet and on Unsupported Macs
defaults write com.apple.NetworkBrowser BrowseAllInterfaces -bool true

# Enable (Default)
defaults remove com.apple.NetworkBrowser DisableAirDrop

# Disable
defaults write com.apple.NetworkBrowser DisableAirDrop -bool YES
```

#### Disable Sudden Motion Sensor

Leaving this turned on is useless when you're using SSDs.

```sh
sudo pmset -a sms 0
```

### Location of startup items:

```
/System/Library/LaunchAgents/
/System/Library/LaunchDaemons/
/Library/LaunchAgents/
/Library/LaunchDaemons/
```

### Enable 3 finger drag via CLI:

```sh
defaults -currentHost write NSGlobalDomain com.apple.trackpad.threeFingerSwipeGesture -int 1
```

### Software Update

#### Install All Available Software Updates

```sh
sudo softwareupdate -ia
```

---

# Resources

- [Apple Hardware Test](https://github.com/upekkha/AppleHardwareTest)
- [Awesome Mac](https://github.com/jaywcjlove/awesome-mac)
- [Awesome Mac CLI](github.co/herrbischoff/awesome-macos-command-line)
- [The Eclectic Light Company](https://eclecticlight.co)
- [Pondini Mirror Site](http://www.baligu.com/pondini/TM/Home.html)