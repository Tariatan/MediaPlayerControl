# MediaPlayerControl

An Android home screen widget for controlling [MPC-HC](https://github.com/clsid2/mpc-hc) (Media Player Classic - Home Cinema) remotely via its built-in web interface.

## How it works

MPC-HC exposes an HTTP command API on a configurable port. The widget sends fire-and-forget HTTP requests to that endpoint whenever a button is tapped, with no app to open — control lives right on the home screen.

## Controls

| Section | Buttons |
|---|---|
| Playback | Play, Pause, Rewind, Fast-forward, Previous chapter, Next chapter |
| Subtitles | Toggle on/off, Previous track, Next track |
| Audio | Previous track, Next track |

## Setup

1. In MPC-HC open **View → Options → Player → Web Interface** and enable it (default port **13579**).
2. Edit `MPCHCWEBURL` in `MediaControlWidget.java` to point at your player's host and port:
   ```java
   private static final String MPCHCWEBURL = "http://<host>:13579/command.html?wm_command=";
   ```
3. Build and install the APK, then add the **MediaPlayerControl** widget to your home screen.

## Screenshot

![Widget on home screen](widget.jpg)

## Requirements

- Android 7.0+ (API 24)
- MPC-HC running on a host reachable from the device (same LAN or VPN)
