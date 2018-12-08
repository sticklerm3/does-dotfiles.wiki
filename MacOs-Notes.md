# Matt Does Dotfiles!

My wiki for notes and resources and I play more with MacOs

# Startup Key Combos

<kbd>C</kbd> - Start up from a bootable CD, DVD, or USB thumb drive (such as macOS install media)

<kbd>D</kbd> - Start up in Apple Hardware Test (AHT)

<kbd>CMD</kbd>+<kbd>ALT</kbd>+<kbd>P</kbd>+<kbd>R</kbd> - Reset NVRAM
Press until you hear startup sound a second time.

<kbd>ALT</kbd> - Start up in Startup Manager, where you can select an macOS volume or network volume to start from.

<kbd>Eject</kbd> or <kbd>F12</kbd> - Ejects any removable media, such as an optical disc.
Alternatively, you can hold the mouse or trackpad button.

<kbd>N</kbd> - Attempt to start up from a compatible network server (NetBoot).

<kbd>T</kbd> - Start up in Target Disk Mode.

<kbd>SHIFT</kbd> - Start up in Safe Boot mode and temporarily disable login items.

<kbd>CMD</kbd>+<kbd>V</kbd> - Start up in Verbose mode.

<kbd>CMD</kbd>+<kbd>S</kbd> - Start up in Single-User mode.

<kbd>ALT</kbd>+<kbd>N</kbd> - Start from a NetBoot server using the default boot image.

<kbd>CMD</kbd>+<kbd>R</kbd> - Start from the macOS Recovery System; Available on Macs that ship with macOS Lion or newer. Some CPUs require an EFI BootROM update to support this feature.

<kbd>CMD</kbd>+<kbd>ALT</kbd>+<kbd>R</kbd> - Download and start macOS Recovery System. A network connection is required for this to work.

> For the best experience with startup keys, press the keys immediately after the startup tone plays.

## Boot Options

```sh
# Boot in single user mode without needing cmd+S
$ sudo nvram boot-args="-s"

# Boot into safe mode always
$ sudo nvram boot-args="-x"

# sets verbose startup
$ sudo nvram boot-args="-v"

# resets boot-args
$ sudo nvram boot-args=""

# or

$ sudo nvram -d boot-args
```

## Less commonly used boot-args

### "reverse clamshell" mode

> When you close the display but connect the system to an external monitor and keyboard the system will stay awake. After running this command, when connecting an external monitor, the internal display will be disabled, which can be beneficial in some situations such as those where you are mirroring your desktop but wish to run the external display at a higher resolution than your laptop can run.

```sh
$ sudo nvram boot-args="iog=0x0"
```

### Kernel Debugging

> This is a combination of kernel debugging features that will show you extra information about the kernel's processes, which can be exceptionally useful if a system is experiencing kernel panics.

```sh
$ sudo nvram boot-args="debug=0x144"
```

[Source](https://www.cnet.com/news/boot-argument-options-in-os-x/)

# Homebrew

## brew

**First you must make sure you have the XCode CLI tools installed:**

```sh
$ xcode-select --install

# Accept user agreement
$ sudo xcodebuild -license accept
```

### Installation

```ruby
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Commonly Used Commands

```sh
# install formula
$ brew install formula

# search formulas description for foo
$ brew search --desc formula

# list all intalled formula
$ brew list

# lists formulas free of dependancies
$ brew leaves
```

## brew cask

## brew bundle

```sh
# creates a global Brewfile for the system at $HOME/.Brewfile
$ brew bundle dump --global

# Checks installed formula to your global brewfile and informs you what will be (un)/installed before it does so
$ brew bundle cleanup --global --dryrun
```

# Finder

### Show Hidden Files

```sh
# Show All
$ defaults write com.apple.finder AppleShowAllFiles true

# Restore Default File Visibility
$ defaults write com.apple.finder AppleShowAllFiles false
```

**Alternatively you can press <kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>.</kbd> to quickly show hidden files rather than issuing a terminal command**

### Remove Protected Flag

```sh
$ sudo chflags -R nouchg /path/to/file/or/folder
```

### Show Full Path in Finder Title

```sh
$ defaults write com.apple.finder _FXShowPosixPathInTitle -bool true
```

### Path Bar

```sh
# Show
$ defaults write com.apple.finder ShowPathbar -bool true

# Hide (Default)
$ defaults write com.apple.finder ShowPathbar -bool false
```

# Hardware Information

#### List All Hardware Ports

```sh
$ networksetup -listallhardwareports
```

#### Remaining Battery Percentage

```sh
$ pmset -g batt | egrep "([0-9]+\%).*" -o --colour=auto | cut -f1 -d';'
```

### Remaining Battery Time

```sh
$ pmset -g batt | egrep "([0-9]+\%).*" -o --colour=auto | cut -f3 -d';'
```

### Show Connected Device's UDID

```sh
$ system_profiler SPUSBDataType | sed -n -e '/iPad/,/Serial/p' -e '/iPhone/,/Serial/p'
```

### Show Current Screen Resolution

```sh
$ system_profiler SPDisplaysDataType | grep Resolution
```

### Show CPU Brand String

```sh
$ sysctl -n machdep.cpu.brand_string
```

### Infrared Receiver

```sh
# Status
$ defaults read /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled

# Enable (Default)
$ defaults write /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled -int 1

# Disable
$ defaults write /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled -int 0
```

### Display Serial Number

```sh
$ system_profiler SPHardwareDataType|grep "Serial Number (system)" |awk '{print $4}'
```

# Safari

### To use backspace to go back a page

```sh
# Enable
$ defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2BackspaceKeyNavigationEnabled -bool YES

# Disable
$ defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2BackspaceKeyNavigationEnabled -bool NO
```

### Enable Develop Menu and Web Inspector

```sh
$ defaults write com.apple.Safari IncludeInternalDebugMenu -bool true && \
defaults write com.apple.Safari IncludeDevelopMenu -bool true && \
defaults write com.apple.Safari WebKitDeveloperExtrasEnabledPreferenceKey -bool true && \
defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2DeveloperExtrasEnabled -bool true && \
defaults write -g WebKitDeveloperExtras -bool true
```

# Spotlight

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
$ mdfind -name 'searchterm'
```

### Show Spotlight Indexed Metadata

```sh
$ mdls /path/to/file
```

# SSH

### Permanently Add Private Key Passphrase to SSH Agent

> Prior to macOS Sierra, ssh would present a dialog asking for your passphrase and would offer the option to store it into the keychain. This UI was deprecated some time ago and has been removed.
>
> Instead, a new UseKeychain option was introduced in macOS Sierra allowing users to specify whether they would like for the passphrase to be stored in the keychain. This option was enabled by default on macOS Sierra, which caused all passphrases to be stored in the keychain.
>
> This was not the intended default behavior, so this has been changed in macOS 10.12.2. ([Source](https://developer.apple.com/library/archive/technotes/tn2449/_index.html))

```sh
ssh-add -K /path/to/private_key
```

Then add to `~/.ssh/config`:

```
Host server.example.com
    IdentityFile /path/to/private_key
    UseKeychain yes
```

### Remote Login

```sh
# Enable remote login
$ sudo launchctl load -w /System/Library/LaunchDaemons/ssh.plist

# Disable remote login
$ sudo launchctl unload -w /System/Library/LaunchDaemons/ssh.plist
```

# Wi-Fi

### Join a Wi-Fi Network

```sh
networksetup -setairportnetwork en0 WIFI_SSID WIFI_PASSWORD
```

### Scan Available Access Points

> First create a symbolic link to the airport command for easy access:

```sh
$ sudo ln -s /System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport /usr/local/bin/airport
```

### Run a wireless scan:

```sh
$ airport -s
```

### Show Current SSID

```sh
$ /System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I | awk '/ SSID/ {print substr($0, index($0, $2))}'
```

### Show Local IP Address

```sh
$ ipconfig getifaddr en0
```

### Show Wi-Fi Connection History

```sh
defaults read /Library/Preferences/SystemConfiguration/com.apple.airport.preferences | grep LastConnected -A 7
```

### Show Wi-Fi Network Passwords

> Exchange SSID with the SSID of the access point you wish to query the password from.

```sh
$ security find-generic-password -D "AirPort network password" -a "SSID" -gw
```

### Turn on Wi-Fi Adapter

```sh
$ networksetup -setairportpower en0 on
```

# Time Machine

## Common `tmutil` Commands

### Enabling/Disabling Time Machine

```sh
# enables backups
$ sudo tmutil enable

# disables backups
$ sudo tmutil disable
```

### List all available backups

```sh
$ tmutil listbackups
```

### List local snapshots

```sh
$ tmutil listlocalsnapshots /
```

### Get information about the current Time Machine destination

```sh
$ tmutil destinationinfo
```

### Get information about the currently running backup

```sh
$ tmutil status
```

### Exclude a folder from backup.

```sh
$ tmutil addexclusion /Users/elliot/Downloads
```

### Include a folder that was previously excluded.

```sh
$ tmutil removeexclusion /Users/Batman/Downloads
```

## Advanced `tmutil` commands

### Prevent TM from prompting to use new HD's as a backup volume:

```sh
$ sudo defaults write /Library/Preferences/com.apple.TimeMachine DoNotOfferNewDisksForBackup -bool true
```

### Verify Backups:

```sh
$ sudo tmutil verifychecksums /path/to/backup
```

### Temporarily speeds up backups:

```sh
$ sudo sysctl debug.lowpri_throttle_enabled=0
```

### Inherit an existing backup history

```sh
$ sudo tmutil inheritbackup "/Volumes/Time Machine/Backups.backupdb/My Mac"
```

### Associate a volume with an existing machine backup

```sh
$ sudo tmutil associatedisk -a "/Volumes/Macintosh HD" "/Volumes/Macintosh HD/Backups.backupdb/My Mac/Latest/Macintosh HD"
```

### Make a backup of the current Time Machine LaunchDaemon

```sh
$ sudo cp /System/Library/LaunchDaemons/com.apple.backupd-auto.plist /System/Library/LaunchDaemons/com.apple.backupd-auto.plist.original
```

# Misc

## AirDrop

```sh
# Enable AirDrop over Ethernet and on Unsupported Macs
$ defaults write com.apple.NetworkBrowser BrowseAllInterfaces -bool true

# Enable (Default)
$ defaults remove com.apple.NetworkBrowser DisableAirDrop

# Disable
$ defaults write com.apple.NetworkBrowser DisableAirDrop -bool YES
```

#### Disable Sudden Motion Sensor

_Leaving this turned on is useless when you're using SSDs._

```sh
$ sudo pmset -a sms 0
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
$ defaults -currentHost write NSGlobalDomain com.apple.trackpad.threeFingerSwipeGesture -int 1
```

### Software Update

#### Install All Available Software Updates

```sh
$ sudo softwareupdate -ia
```

---

# Resources

- [Apple Hardware Test](https://github.com/upekkha/AppleHardwareTest)
- [Awesome Mac](https://github.com/jaywcjlove/awesome-mac)
- [Awesome Mac CLI](github.co/herrbischoff/awesome-macos-command-line)
- [The Eclectic Light Company](https://eclecticlight.co)
- [Pondini Mirror Site](http://www.baligu.com/pondini/TM/Home.html)