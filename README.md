# amp-templates

Custom CubeCoders AMP Generic-module templates for games that CubeCoders doesn't ship. AMP on the homelab games VM loads them from this repo.

## Load the templates in AMP

1. In ADS, open **Configuration**, then **Instance Deployment**.
2. Add `Mimeworks/amp-templates:main` to **Configuration Repositories**.
3. Click **Fetch Latest**. The templates then appear in the application list when you create an instance.

## Templates

| Template | Files | Notes |
|---|---|---|
| s&box | `sboxserver.kvp`, `sboxserver*.json` | Linux only. Server app 1892930. About 8 GB download. |

## s&box notes

- s&box updates often, and players on another version can't join. Add a scheduled **Update and restart** task to the instance.
- Players connect through the Steam relay by default, so port forwarding is optional. To join, run `status` in the AMP console to get the lobby ID, then run `connect <lobbyId>` in the s&box client console.
- s&box no longer ships the Steam client library. The update stages copy `linux64/steamclient.so` into `.steam/sdk64` under the instance's base directory, which the template sets as `HOME`.
- The s&box download includes a stock `config/users.json`, so each update wiped the admin list. The update stages copy `config/users.json` to `users.keep.json` before the download and copy it back after. Edit `config/users.json` as usual; the copy follows it. On a fresh install both copy steps are skipped.
- AMP counts players from the console: a `Name [SteamID] is connected` line adds a player and `... disconnected` removes one. Names containing `: ` aren't matched, so chat lines can't add fake players. The player limit shows as 64, Puddle Pond's cap.
- AMP stops the server by sending `quit`, so it shuts down cleanly. If you type `quit` in the console yourself, AMP treats it as a crash and starts the server again. An existing instance keeps its own copy of this setting: stop the AMP instance, set `App.ExitMethod=String` in its `GenericModule.kvp`, then start the instance and the server.
- For a persistent Steam ID, put `+net_game_server_token <token>` in **Custom Arguments**. Get a token at <https://steamcommunity.com/dev/managegameservers> with app ID 590830.

Reference: [s&box dedicated server docs](https://sbox.game/dev/doc/networking/dedicated-servers/).
