# PlexBot YouTube Music Provider

## What it does

This extension adds YouTube to PlexBot as a music source. It plays YouTube through Lavalink's youtube-plugin.

- **Search.** `/search mode:YouTube` searches YouTube and lists the results.
- **Links.** `/play` accepts a YouTube link to a single video or a playlist, and PlexBot queues the tracks.

The extension does not play audio itself. It asks Lavalink, the audio server PlexBot already uses, to look up YouTube.

## Install and update

Enable `youtube.enabled` in PlexBot's `config.fds`. Run `Install/start.sh --build` on Linux or `Install\win-install.bat` on Windows. The installer clones a missing extension and downloads the plugin. Existing clones can be updated with `git -C Extensions/PlexBot-YouTube-MusicProvider pull --ff-only` from the PlexBot root before rebuilding.

## Configuration

The installer merges `lavalink.plugin.yml` into the generated server configuration. This fragment pins youtube-plugin 2.0.0-rc.1 and disables Lavalink's built-in YouTube source. MUSIC handles music searches. ANDROID_VR handles playback first, then WEB and WEBEMBEDDED. Check the loaded plugin version in the bot startup log and the active clients in Lavalink's log.

## Set up OAuth step by step

Sign-in is optional. Use an eligible dedicated account and read [upstream's account risk warning](https://github.com/lavalink-devs/youtube-source/tree/2.0.0-rc.1#using-oauth-tokens).

1. Set `PLUGINS_YOUTUBE_OAUTH_INITIALIZE=VR` in PlexBot's root `.env`, then rerun the installer to recreate the containers.
2. Follow the device instructions in `docker logs -f LavaLink` privately. Never share the log, sign-in code or token.
3. Remove the initialization line and set `PLUGINS_YOUTUBE_OAUTH_VR_0` to the VR refresh token in `.env`. Recreate the containers again.
4. Test a public link and an age-restricted video the account can access. TV tokens only work with the TV client. See the [Docker guide](https://github.com/kalebbroo/PlexBot/blob/main/Docs/Setup/Docker-Guide.md#android-vr-sign-in) for TV migration and remote servers.

## Troubleshooting

Compare the failing client's status in the bot and Lavalink logs. A 403, a bot check, and a WEB signature extraction failure have different causes. See [YouTube playback failures](https://github.com/kalebbroo/PlexBot/blob/main/Docs/Guides/Troubleshooting.md#youtube-playback-failures).

### 8. If it stops working

Check the client order and plugin version after rebuilding. If a refresh token was revoked, repeat the sign-in steps for that client.

## License and links

- License: MIT. See [LICENSE](LICENSE).
- youtube-plugin: https://github.com/lavalink-devs/youtube-source (README and releases)
- Lavalink: https://github.com/lavalink-devs/Lavalink
- PlexBot: https://github.com/kalebbroo/PlexBot
