# FernandoX7 Homebrew Tap

Official Homebrew tap for [GitTurtle](https://gitturtle.com/) on Apple Silicon macOS.

## Install GitTurtle

```sh
brew install --cask fernandox7/tap/gitturtle
```

- **Requirements:** Apple Silicon Mac (`arm64`) running macOS 12 Monterey or later. Intel Macs are not supported.
- **Provenance:** Installs the Developer ID–signed, Apple-notarized `.dmg` published on [GitTurtle Releases](https://github.com/FernandoX7/GitTurtle/releases), verified by SHA-256 checksum.
- **In-app updates:** This cask declares `auto_updates true`, so GitTurtle's built-in signed Sparkle updater handles updates without conflicting with routine `brew upgrade` runs. Pass `brew upgrade --cask --greedy gitturtle` if you explicitly want Homebrew to replace the bundle.

## Uninstall

Remove only `/Applications/GitTurtle.app` while keeping your preferences and repositories:

```sh
brew uninstall --cask gitturtle
```

Remove the app along with GitTurtle's macOS support, preference, cache, and saved-state directories (never touches user Git repositories):

```sh
brew uninstall --cask --zap gitturtle
```

## Links

- Website: <https://gitturtle.com/>
- Source code & releases: <https://github.com/FernandoX7/GitTurtle>
- Cask maintenance & release process: <https://github.com/FernandoX7/GitTurtle/blob/main/packaging/homebrew/README.md>
