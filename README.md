# Hashtag Maker

Paste messy tags. Copy clean hashtags. A tiny native Mac app built with [Tauri 2](https://tauri.app) (system WebKit, no bundled browser, a few MB).

Fonts are bundled, so it works fully offline. Settings (theme, font, always-add tags) are saved on your device.

## Run it yourself (macOS)

```bash
# 1. One-time tools
xcode-select --install
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
# Node.js 18+ is also needed: https://nodejs.org  (or: brew install node)

# 2. Get the code and install
cd ~/Downloads/hashtag-maker
npm install

# 3. Try it live
npm run dev

# 4. Build the real app
npm run build
```

The first build takes a few minutes (Rust compiles everything once). After that it is quick.

Your app and installer land here:

```
src-tauri/target/release/bundle/macos/Hashtag Maker.app
src-tauri/target/release/bundle/dmg/Hashtag Maker_1.0.0_aarch64.dmg   (x64 on Intel Macs)
```

## Install it

```bash
cp -R "src-tauri/target/release/bundle/macos/Hashtag Maker.app" /Applications/
open -a "Hashtag Maker"
```

Or open the `.dmg` and drag the app into Applications.

### If macOS says it "can't be opened"

The app is not signed with a paid Apple developer certificate, so Gatekeeper may complain about copies you download from GitHub. Fix it once:

```bash
xattr -cr "/Applications/Hashtag Maker.app"
```

Apps you build yourself on your own Mac normally open without this.

## Put it on GitHub

With the GitHub CLI (`brew install gh`, then `gh auth login` once):

```bash
cd ~/Downloads/hashtag-maker
git init -b main
git add .
git commit -m "Hashtag Maker"
gh repo create hashtag-maker --public --source=. --push
```

Without the CLI: create an empty repo called `hashtag-maker` on github.com, then:

```bash
cd ~/Downloads/hashtag-maker
git init -b main
git add .
git commit -m "Hashtag Maker"
git remote add origin https://github.com/YOUR-USERNAME/hashtag-maker.git
git push -u origin main
```

### Let GitHub build the .dmg for you

`.github/workflows/release.yml` builds a universal (Apple Silicon + Intel) macOS app. Tag a version and push it:

```bash
git tag v1.0.0
git push origin v1.0.0
```

A draft release with the `.dmg` appears under the repo's Releases page.

## Project layout

```
src/index.html        the whole app (HTML, CSS, JS)
src/fonts/            bundled fonts (offline)
src-tauri/            Tauri shell (Rust), config and icons
app-icon.png          icon source; run `npm run icons` after changing it
```

## Notes

- Paste button uses Tauri's clipboard plugin, so there is no browser "Paste" bubble.
- Extra themes: Bento Light and Bento Dark (from the LuLu Rules design style). Extra font: Hanken Grotesk.
