# homebrew-dayline

The Homebrew tap for [Dayline](https://github.com/fr1j0/dayline): your GitHub Projects work, one click away in the Mac menu bar.

## Install

```sh
brew tap fr1j0/dayline
brew trust fr1j0/dayline
brew install --cask dayline
xattr -dr com.apple.quarantine /Applications/Dayline.app
```

The last line is needed because Dayline isn't signed with an Apple Developer ID yet, and macOS blocks unsigned apps.

## Update

```sh
brew upgrade --cask dayline
xattr -dr com.apple.quarantine /Applications/Dayline.app
```

Then quit Dayline and open it again.

## Uninstall

```sh
brew uninstall --cask dayline         # the app
brew uninstall --zap --cask dayline   # the app, its settings and its cache
```

Sign out in Dayline first to delete your GitHub token from the Keychain.

## The cask

`Casks/dayline.rb` is written by Dayline's release workflow. Change [its template](https://github.com/fr1j0/dayline/blob/main/packaging/dayline.rb) instead.
