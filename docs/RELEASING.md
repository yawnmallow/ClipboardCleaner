# Releasing

- Never change or delete a published tag, release or download. If something is wrong, make a new version.
- No force-push and no `git push --tags`.
- Only the owner publishes.

## Prepare

1. Set `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in `project.pbxproj`. Each one appears twice.
2. Write `docs/releases/v<version>.md`. Say that the app is ad hoc signed and not notarized, link [Apple's instructions](https://support.apple.com/en-us/102445), and list what was not tested.
3. Update the screenshot if the window changed.
4. Merge to `main` and wait for the build check to pass.

## Build and pack

On a Mac, from a clean checkout of `main`, with the new version number:

```sh
version=X.Y.Z
app=build/release/Build/Products/Release/ClipboardCleaner.app
zip=ClipboardCleaner-v$version-macOS-unnotarized.zip
```

Build the app as described in the [README](../README.md#build-from-source), then:

```sh
codesign --verify --deep --strict "$app"
lipo -archs "$app/Contents/MacOS/ClipboardCleaner"
mkdir build/package
ditto "$app" build/package/ClipboardCleaner.app
cp LICENSE build/package/
ditto -c -k --sequesterRsrc build/package "build/$zip"
(cd build && shasum -a 256 "$zip" > "$zip.sha256")
```

`lipo` should list `x86_64` and `arm64`. Unzip the file and try that copy. Opening it should clear nothing, the button should clear the clipboard, and quitting should work.

## Publish

```sh
git tag -a "v$version" -m "Clipboard Cleaner $version"
git push origin "v$version"
gh release create "v$version" "build/$zip" "build/$zip.sha256" --verify-tag \
  --title "Clipboard Cleaner $version" --notes-file "docs/releases/v$version.md"
```

Then download the ZIP and the checksum from the release page and run `shasum -a 256 -c` on the checksum file.
