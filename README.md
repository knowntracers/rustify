<img src="icon.png" width="96" alt="Rustify icon">

# Rustify

An unofficial Spotify client for Windows, written in Rust. Small, fast, and
not built on Electron.

Rustify is a personal project. It is not made by, endorsed by or affiliated
with Spotify. You need your own Spotify account, and Spotify only allows
playback for Premium accounts.

## Download

Get **RustifySetup.exe** from the
[latest release](https://github.com/knowntracers/rustify/releases/latest) and
run it. Windows may show a "Windows protected your PC" notice because the
setup file is not code-signed: choose **More info**, then **Run anyway**.

## Updates

Rustify updates itself. The installed app looks here for a newer version,
downloads it in the background and installs it when you close the app. Your
login and settings are kept. You can turn this off under
**Settings → Updates**.

Every update is signed, and the app only installs one whose signature matches
the key built into it.
