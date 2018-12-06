# Matt Does Dotfiles!

My wiki for notes and resources and I play more with MacOs

## To install XCode command line tools:

    xcode-select --install

## To Install Homebrew:

```ruby
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Spotlight

 To turn Spotlight indexing off: `sudo mdutil -a -i off`

## Time Machine

Prevent TM from prompting to use new HD's as a backup volume:

    sudo defaults write /Library/Preferences/com.apple.TimeMachine DoNotOfferNewDisksForBackup -bool true

Verify Backups:

    $ sudo tmutil verifychecksums /path/to/backup

List local snapshots:

    tmutil listlocalsnapshots /

Temporarily speeds up backups:

    sudo sysctl debug.lowpri_throttle_enabled=0

## Misc

Enable 3 finger drag via CLI:

    defaults -currentHost write NSGlobalDomain com.apple.trackpad.threeFingerSwipeGesture -int 1
