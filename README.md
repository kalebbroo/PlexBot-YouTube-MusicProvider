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

1. Open YouTube in a browser. Check the active account in the profile menu and switch to your dedicated account if needed. Being signed into another Google service does not guarantee YouTube selected the same account.
2. Set `PLUGINS_YOUTUBE_OAUTH_INITIALIZE=VR` in PlexBot's root `.env`, then rerun the installer to recreate the containers.
3. Follow the device instructions in `docker logs -f LavaLink` privately. Select the same account. Never share the log, sign-in code or token.
4. Remove the initialization line and set `PLUGINS_YOUTUBE_OAUTH_VR_0` to the VR refresh token in `.env`. Recreate the containers again.
5. Check that the token refreshed, then test a public link and the problem link with `/play`. Watch for advancing playback and a later skip. Compare with the same links on YouTube.

For optional TV playback, authorize `TV` separately with `PLUGINS_YOUTUBE_OAUTH_INITIALIZE=TV`. Keep the VR token. Replace the initialization line with `PLUGINS_YOUTUBE_OAUTH_TV_0` set to the TV refresh token. Include `TV` after `ANDROID_VR` in the clients list and recreate the containers. See the [Docker guide](https://github.com/kalebbroo/PlexBot/blob/main/Docs/Setup/Docker-Guide.md#optional-tv-fallback) for an example.

## Troubleshooting

### 8. If it stops working

Check the client order, plugin version and per-client failure lines. A successful refresh does not guarantee playback. In 2.0.0-rc.1, a missing-token warning can be misleading. TV may report signature extraction errors even when Android VR works. See [YouTube playback failures](https://github.com/kalebbroo/PlexBot/blob/main/Docs/Guides/Troubleshooting.md#youtube-playback-failures) before replacing credentials.

## License and links

- License: MIT. See [LICENSE](LICENSE).
- youtube-plugin: https://github.com/lavalink-devs/youtube-source (README and releases)
- Lavalink: https://github.com/lavalink-devs/Lavalink
- PlexBot: https://github.com/kalebbroo/PlexBot
