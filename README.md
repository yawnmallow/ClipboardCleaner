<img src="ClipboardCleaner/Assets.xcassets/AppIcon.appiconset/icon_128x128@2x.png" width="80" alt="">

# Clipboard Cleaner

[![macOS build](https://github.com/yawnmallow/ClipboardCleaner/actions/workflows/macos-build.yml/badge.svg?branch=main)](https://github.com/yawnmallow/ClipboardCleaner/actions/workflows/macos-build.yml)

A small Mac app that empties the clipboard. It sits in the menu bar and does nothing else.

This is a learning project. Tips and corrections are welcome.

<img src="docs/images/screenshot.png" width="220" alt="The app window with one button to clear the clipboard and one to quit">

Click the clipboard icon in the menu bar. The top button clears the clipboard, the bottom one quits the app.

## Install

You need macOS 13 or later. The app is built for Apple Silicon and Intel, but it has not been tested on an Intel Mac or on macOS 13 itself.

1. Download the ZIP from the [latest release](https://github.com/yawnmallow/ClipboardCleaner/releases/latest) and unzip it.
2. Move **ClipboardCleaner.app** to **Applications** and open it.

The app is not notarized by Apple, so macOS may block it. If you trust it, Apple explains [how to open it anyway](https://support.apple.com/en-us/102445). Please leave your Mac's security settings on. You can also build the app yourself, see below.

If you want it to start when you log in, add it in System Settings under General > Login Items.

## Build from source

With Xcode installed, run this in the project folder:

```sh
xcodebuild -project ClipboardCleaner.xcodeproj \
  -scheme ClipboardCleaner -configuration Release \
  -destination 'generic/platform=macOS' \
  -derivedDataPath build/release CODE_SIGN_IDENTITY="-" build
```

The app ends up in `build/release/Build/Products/Release`.

## Privacy

The app never reads, saves or sends what you copied. It clears the clipboard only when you press the button. Copies in clipboard managers, other apps or on other devices may remain.

Newer macOS versions can also keep a [clipboard history in Spotlight](https://support.apple.com/guide/mac-help/search-your-clipboard-history-mchl40d5b86b/mac). Whether the app clears that too has not been tested. You can clear it in Spotlight.

## License

[MIT](LICENSE)
