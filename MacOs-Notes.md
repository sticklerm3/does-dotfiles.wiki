---
tags: []
---

# macOS stuff

My notes on macOS including resources, CLI stuff, referances and more!

<details>
  <summary><strong>Table of Contents</strong></summary>

<!-- TOC -->

- [macOS stuff](#markdown-header-macos-stuff)
  - [Boot/Startup](#markdown-header-bootstartup)
    - [Startup Key Combos](#markdown-header-startup-key-combos)
    - [Boot Options](#markdown-header-boot-options)
    - [Less commonly used boot-args](#markdown-header-less-commonly-used-boot-args)
    - [Location of startup items:](#markdown-header-location-of-startup-items)
  - [Finder](#markdown-header-finder)
    - [Keyboard Commands](#markdown-header-keyboard-commands)
    - [Universal Commands](#markdown-header-universal-commands)
    - [Show Hidden Files](#markdown-header-show-hidden-files)
  - [Hardware Information](#markdown-header-hardware-information)
    - [Useful Links](#markdown-header-useful-links)
  - [Browsers](#markdown-header-browsers)
    - [Safari](#markdown-header-safari)
    - [Firefox](#markdown-header-firefox)
  - [Spotlight](#markdown-header-spotlight)
    - [Turn Spotlight indexing off:](#markdown-header-turn-spotlight-indexing-off)
    - [Erase the current index for all volumes:](#markdown-header-erase-the-current-index-for-all-volumes)
    - [To turn spotlight indexing back on:](#markdown-header-to-turn-spotlight-indexing-back-on)
    - [Search via Spotlight](#markdown-header-search-via-spotlight)
    - [Show Spotlight Indexed Metadata](#markdown-header-show-spotlight-indexed-metadata)
  - [SSH](#markdown-header-ssh)
    - [Permanently Add Private Key Passphrase to SSH Agent](#markdown-header-permanently-add-private-key-passphrase-to-ssh-agent)
    - [Remote Login](#markdown-header-remote-login)
  - [Wi-Fi<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->](#markdown-header-wi-fi-toc-depthfrom1-depthto6-withlinks1-updateonsave1-orderedlist0-)
    - [Join a Wi-Fi Network](#markdown-header-join-a-wi-fi-network)
    - [Scan Available Access Points](#markdown-header-scan-available-access-points)
    - [Run a wireless scan:](#markdown-header-run-a-wireless-scan)
    - [Show Current SSID](#markdown-header-show-current-ssid)
    - [Show Local IP Address](#markdown-header-show-local-ip-address)
    - [Show Wi-Fi Connection History](#markdown-header-show-wi-fi-connection-history)
    - [Show Wi-Fi Network Passwords](#markdown-header-show-wi-fi-network-passwords)
    - [Turn on Wi-Fi Adapter](#markdown-header-turn-on-wi-fi-adapter)
    - [Sniff wireless traffic on network](#markdown-header-sniff-wireless-traffic-on-network)
  - [Disk Utility](#markdown-header-disk-utility)
    - [`diskutil`](#markdown-header-diskutil)
  - [Time Machine](#markdown-header-time-machine)
    - [Using `tmutil`](#markdown-header-using-tmutil)
  - [Misc](#markdown-header-misc)
    - [AirDrop](#markdown-header-airdrop)
    - [Enable 3 finger drag via CLI:](#markdown-header-enable-3-finger-drag-via-cli)
    - [Software Update](#markdown-header-software-update)
  - [Resources](#markdown-header-resources)

<!-- /TOC --></details>

---

## Boot/Startup

### Startup Key Combos

<kbd>C</kbd> - Start up from a bootable CD, DVD, or USB thumb drive (such as macOS install media)  
<kbd>D</kbd> - Start up in Apple Hardware Test (AHT)  
<kbd>CMD</kbd>+<kbd>ALT</kbd>+<kbd>P</kbd>+<kbd>R</kbd> - Reset NVRAM ; Press until you hear startup sound a second time.  
<kbd>ALT</kbd> - Start up in Startup Manager, where you can select an macOS volume or network volume to start from.  
<kbd>Eject</kbd> or <kbd>F12</kbd> - Ejects any removable media, such as an optical disc. Alternatively, you can hold the mouse or trackpad button.  
<kbd>N</kbd> - Attempt to start up from a compatible network server (NetBoot).  
<kbd>T</kbd> - Start up in Target Disk Mode.  
<kbd>SHIFT</kbd> - Start up in Safe Boot mode and temporarily disable login items.  
<kbd>CMD</kbd>+<kbd>V</kbd> - Start up in Verbose mode.  
<kbd>CMD</kbd>+<kbd>S</kbd> - Start up in Single-User mode.  
<kbd>ALT</kbd>+<kbd>N</kbd> - Start from a NetBoot server using the default boot image.  
<kbd>CMD</kbd>+<kbd>R</kbd> - Start from the macOS Recovery System; Available on Macs that ship with macOS Lion or newer. Some CPUs require an EFI BootROM update to support this feature.  
<kbd>CMD</kbd>+<kbd>ALT</kbd>+<kbd>R</kbd> - Download and start macOS Recovery System. A network connection is required for this to work.

> For the best experience with startup keys, press the keys immediately after the startup tone plays.

### Boot Options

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

$ sudo nvram -d name
```

### Less commonly used boot-args

#### "reverse clamshell" mode

> When you close the display but connect the system to an external monitor and keyboard the system will stay awake. After running this command, when connecting an external monitor, the internal display will be disabled, which can be beneficial in some situations such as those where you are mirroring your desktop but wish to run the external display at a higher resolution than your laptop can run.

```sh
$ sudo nvram boot-args="iog=0x0"
```

#### Kernel Debugging

> This is a combination of kernel debugging features that will show you extra information about the kernel's processes, which can be exceptionally useful if a system is experiencing kernel panics.

```sh
$ sudo nvram boot-args="debug=0x144"
```

[Source](https://www.cnet.com/news/boot-argument-options-in-os-x/)

#### Working with Darwin boot arguments

**edit this file to manually edit boot-args**

```sh
/Library/Preferences/SystemConfiguration/com.apple.Boot.plist
```

### Location of startup items:

```
# OS X Per-user agents.
/System/Library/LaunchAgents/

# OS X System wide daemons.
/System/Library/LaunchDaemons/

# Per-user agents provided by the administrator.
/Library/LaunchAgents/

# System wide daemons provided by the administrator
/Library/LaunchDaemons/

# Per-user agents provided by the user.
~/Library/LaunchAgents/
```

## Finder

### Keyboard Commands

<kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>R</kbd> - Opens AirDrop  
<kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>A</kbd> - Opens the Applications folder  
<kbd>cmd</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> - Opens Computer  
<kbd>cmd</kbd>+<kbd>Shift</kbd>+<kbd>H</kbd> - Opens your Home folder  
<kbd>cmd</kbd>+<kbd>Option</kbd>+<kbd>L</kbd> - Opens Downloads  
<kbd>cmd</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> - Opens iCloud Drive  
<kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>D</kbd> - Opens the Desktop Folder  
<kbd>cmd</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> - Opens Documents  
<kbd>cmd</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> - Opens Library  
<kbd>cmd</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> - Opens Network  
<kbd>cmd</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> - Opens Recents  
<kbd>cmd</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> - Opens Utilities

### Universal Commands

<kbd>cmd</kbd>+<kbd>,</kbd> - Opens preferences  
<kbd>cmd</kbd>+<kbd>space</kbd> - Toggles Spotlight  
<kbd>cmd</kbd>+<kbd>tab</kbd> - Toggles application switcher  
<kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>.</kbd> - Show hidden files in Finder

### Show Hidden Files

```sh
# Show All
$ defaults write com.apple.finder AppleShowAllFiles true

# Restore Default File Visibility
$ defaults write com.apple.finder AppleShowAllFiles false
```

> **Alternatively you can press <kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>.</kbd> to quickly show hidden files rather than issuing a terminal command**

**Remove Protected Flag**

```sh
$ sudo chflags -R nouchg /path/to/file/or/folder
```

**Show Full Path in Finder Title**

```sh
$ defaults write com.apple.finder _FXShowPosixPathInTitle -bool true
```

**Path Bar**

```sh
# Show
$ defaults write com.apple.finder ShowPathbar -bool true

# Hide (Default)
$ defaults write com.apple.finder ShowPathbar -bool false
```

## Hardware Information

**List All Hardware Ports**

```sh
$ networksetup -listallhardwareports
```

**Remaining Battery Percentage**

```sh
$ pmset -g batt | egrep "([0-9]+\%).*" -o --colour=auto | cut -f1 -d';'
```

**Remaining Battery Time**

```sh
$ pmset -g batt | egrep "([0-9]+\%).*" -o --colour=auto | cut -f3 -d';'
```

**Show Connected Device's UDID**

```sh
$ system_profiler SPUSBDataType | sed -n -e '/iPad/,/Serial/p' -e '/iPhone/,/Serial/p'
```

**Show Current Screen Resolution**

```sh
$ system_profiler SPDisplaysDataType | grep Resolution
```

**Show CPU Brand String**

```sh
$ sysctl -n machdep.cpu.brand_string
```

**Infrared Receiver**

```sh
# Status
$ defaults read /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled

# Enable (Default)
$ defaults write /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled -int 1

# Disable
$ defaults write /Library/Preferences/com.apple.driver.AppleIRController DeviceEnabled -int 0
```

**Display Serial Number**

```sh
$ system_profiler SPHardwareDataType|grep "Serial Number (system)" |awk '{print $4}'
```

**Disable Sudden Motion Sensor**  
_Leaving this turned on is useless when you're using SSDs._

```sh
$ sudo pmset -a sms 0
```

### Useful Links

- [Apple Hardware Test - Github][599cb5b0]

## Browsers

### Safari

**To use backspace to go back a page:**

```sh
# Enable
$ defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2BackspaceKeyNavigationEnabled -bool YES

# Disable
$ defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2BackspaceKeyNavigationEnabled -bool NO
```

**Enable Develop Menu and Web Inspector**

```sh
$ defaults write com.apple.Safari IncludeInternalDebugMenu -bool true && \
defaults write com.apple.Safari IncludeDevelopMenu -bool true && \
defaults write com.apple.Safari WebKitDeveloperExtrasEnabledPreferenceKey -bool true && \
defaults write com.apple.Safari com.apple.Safari.ContentPageGroupIdentifier.WebKit2DeveloperExtrasEnabled -bool true && \
defaults write -g WebKitDeveloperExtras -bool true
```

### Firefox

Many Mozilla apps have a hidden CLI interface feature built within them. The following example will `cd` into the application then start the profile manager.

```sh
$ cd /Applications/Firefox.app/Contents/MacOS
$ ./firefox -ProfileManager
```

To save some time and typing create an alias to the location.

```sh
ln -s /Applications/Firefox.app/Contents/MacOS/firefox-bin /usr/local/bin/firefox

$ alias firefox="/Applications/Firefox.app/Contents/MacOS/firefox"
```

#### Keyboard Shortcuts

http://mzl.la/16NAhwz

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
$ mdfind -name 'searchterm'
```

### Show Spotlight Indexed Metadata

```sh
$ mdls /path/to/file
```

## SSH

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
$ sudo systemsetup -setremotelogin on

# Disable remote login
$ sudo systemsetup -setremotelogin off
```

## Wi-Fi<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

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

### Sniff wireless traffic on network

```sh
$ airport sniff 1
```

## Disk Utility

### `diskutil`

_Taken from the man-page for `diskutil` in High Sierra_

```
Usage:  diskutil [quiet] <verb> <options>, where <verb> is as follows:

     list                 (List the partitions of a disk)
     info[rmation]        (Get information on a specific disk or partition)
     listFilesystems      (List file systems available for formatting)
     activity             (Continuous log of system-wide disk arbitration)

     u[n]mount            (Unmount a single volume)
     unmountDisk          (Unmount an entire disk (all volumes))
     eject                (Eject a disk)
     mount                (Mount a single volume)
     mountDisk            (Mount an entire disk (all mountable volumes))

     enableJournal        (Enable HFS+ journaling on a mounted HFS+ volume)
     disableJournal       (Disable HFS+ journaling on a mounted HFS+ volume)
     moveJournal          (Move the HFS+ journal onto another volume)
     enableOwnership      (Exact on-disk User/Group IDs on a mounted volume)
     disableOwnership     (Ignore on-disk User/Group IDs on a mounted volume)

     rename[Volume]       (Rename a volume)

     verifyVolume         (Verify the file system data structures of a volume)
     repairVolume         (Repair the file system data structures of a volume)

     verifyDisk           (Verify the components of a partition map of a disk)
     repairDisk           (Repair the components of a partition map of a disk)

     eraseDisk            (Erase an existing disk, removing all volumes)
     eraseVolume          (Erase an existing volume)
     reformat             (Erase an existing volume with same name and type)
     eraseOptical         (Erase optical media (CD/RW, DVD/RW, etc.))
     zeroDisk             (Erase a disk, writing zeros to the media)
     randomDisk           (Erase a disk, writing random data to the media)
     secureErase          (Securely erase a disk or freespace on a volume)

     partitionDisk        ((re)Partition a disk, removing all volumes)
     resizeVolume         (Resize a volume, increasing or decreasing its size)
     splitPartition       (Split an existing partition into two or more)
     mergePartitions      (Combine two or more existing partitions into one)

     appleRAID <verb>     (Perform additional verbs related to AppleRAID)
     coreStorage <verb>   (Perform additional verbs related to CoreStorage)
     apfs <verb>          (Perform additional verbs related to APFS)
```

## Time Machine

### Using `tmutil`

#### Enabling/Disabling Time Machine

```sh
# enables backups
$ sudo tmutil enable

# disables backups
$ sudo tmutil disable
```

#### List all available backups

```sh
$ tmutil listbackups
```

#### List local snapshots

```sh
$ tmutil listlocalsnapshots /
```

#### Get information about the current Time Machine destination

```sh
$ tmutil destinationinfo
```

#### Get information about the currently running backup

```sh
$ tmutil status
```

#### Exclude a folder from backup.

```sh
$ tmutil addexclusion /Users/elliot/Downloads
```

#### To find excluded files using `mdfind`

```sh
$ sudo mdfind "com_apple_backup_excludeItem = 'com.apple.backupd'"
```

[Source][7b6d2d35]

[7b6d2d35]: https://apple.stackexchange.com/questions/25779/on-os-x-what-files-are-excluded-by-rule-from-a-time-machine-backup "ThinkDifferent"

#### Include a folder that was previously excluded.

```sh
$ tmutil removeexclusion /Users/Batman/Downloads
```

#### Prevent TM from prompting to use new HD's as a backup volume

```sh
$ sudo defaults write /Library/Preferences/com.apple.TimeMachine DoNotOfferNewDisksForBackup -bool true
```

#### Verify Backups

```sh
$ sudo tmutil verifychecksums /path/to/backup
```

#### Temporarily speeds up backups

```sh
$ sudo sysctl debug.lowpri_throttle_enabled=0
```

#### Inherit an existing backup history

```sh
$ sudo tmutil inheritbackup "/Volumes/Time Machine/Backups.backupdb/My Mac"
```

**From the `tmutil` man page:**

> Machine directories and sparsebundles are owned by one computer at a time, and are tracked by unique identifiers rather than computer name, host name, or ethernet address. The `inheritbackup` verb reassigns the identity of the specified item, reconfiguring it so the current host recognizes it during backups. **When inheriting a sparsebundle, the machine directory within will also be claimed.**
> Inheriting is typically only one step in the process of configuring a backup for use by a machine. You may also need to use `setdestination`, `associatedisk`, or both, depending on the situation.
> One machine can own multiple machine directories and sparsebundles, but it is ill-advised for them to reside in the same place. In such a situation, which will be chosen during a backup is undefined. As a result, `inheritbackup` will attempt to detect possible identity collisions before making changes.

#### Associate a volume with an existing machine backup

```sh
$ sudo tmutil associatedisk -a "/Volumes/Macintosh HD" "/Volumes/Macintosh HD/Backups.backupdb/My Mac/Latest/Macintosh HD"
```

**From the `tmutil` man page:**

> **A concrete example of when and how you would use associatedisk:**  
> After having problems with a volume, you decide to erase it and manually restore its contents from a Time Machine backup or copy of another nature. (I.e., not via Time Machine System Restore or Migration Assistant.) On your next incremental backup, the data will be copied anew, as though none of it had been backed up before.
> Technically, it is true that the data has not been backed up, given the new UUID. However, this is probably not what you want Time Machine to do. You would then use associatedisk to reconfigure the backup so it appears that this volume has been backed up previously:
>
> ```sh
> $ thermopylae: ̃ thoth$ sudo tmutil associatedisk [-a] "/Volumes/MyNewStuffDisk" "/Vol- umes/Chronoton/Backups.backupdb/thermopylae/Latest/MyStuff"
> ```
>
> The result of the above command would associate the snapshot volume `MyStuff` in the specified snapshot with the source volume `MyNewStuffDisk`. The snapshot volume would also be renamed to match. The `−a` option tells associatedisk to find all snapshot volumes in the same machine directory that match the identity of `MyStuff`, and then perform the association on all of them.

#### Make a backup of the current Time Machine LaunchDaemon

```sh
$ sudo cp /System/Library/LaunchDaemons/com.apple.backupd-auto.plist /System/Library/LaunchDaemons/com.apple.backupd-auto.plist.original
```

#### Helpful resources

- [Pondini Mirror Site](http://www.baligu.com/pondini/TM/Home.html)
- [Timedog](https://github.com/nlfiedler/timedog)

## Misc

### AirDrop

```sh
# Enable AirDrop over Ethernet and on Unsupported Macs
$ defaults write com.apple.NetworkBrowser BrowseAllInterfaces -bool true

# Enable (Default)
$ defaults remove com.apple.NetworkBrowser DisableAirDrop

# Disable
$ defaults write com.apple.NetworkBrowser DisableAirDrop -bool YES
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

## Resources

- [Apple Hardware Test Downloads][599cb5b0]
- [Awesome Mac](https://github.com/jaywcjlove/awesome-mac)
- [Awesome Mac CLI](github.co/herrbischoff/awesome-macos-command-line)
- [The Eclectic Light Company](https://eclecticlight.co)
- [Web Interface for creating .plist for launchd tasks](http://launched.zerowidth.com)
- [How to mount a Time Capsule volume under GNU/Linux](https://ineed.coffee/418/how-to-automatically-mount-and-umount-apple-time-capsule-on-linux/)
- [How to mount and ISO filesystem in GNU/Linux](https://www.cyberciti.biz/tips/how-to-mount-iso-image-under-linux.html)
- [How to mount DMG images within a GNU/Linux](http://slopjong.de/2013/01/22/mount-apple-disk-images-dmg-in-linux/)
- [Debian EFI mode boot on a Macbook Pro, without rEFIt](https://glandium.org/blog/?p=2830)
- [launchd.plist generator](http://launched.zerowidth.com)
- [Diagnosing & Treating Time Machine Problems in Terminal](https://eclecticlight.co/2017/02/16/diagnosing-and-treating-time-machine-problems-in-terminal/)

  [599cb5b0]: https://github.com/upekkha/AppleHardwareTest "AHT"
