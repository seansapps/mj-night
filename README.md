# Mahjong Night

Hong Kong–style mahjong for playing with family online. One person creates a room, everyone else joins with a 4-letter code. No accounts and no install. Empty seats are filled by bots.

**Play:** https://seansapps.github.io/mj-night/

## How it works
- The person who creates the room is the **host**. Their browser runs the rules; moves travel between browsers through free public MQTT message servers (HiveMQ and EMQX, both used at once for redundancy), so it works on any network. Keep the host's page open and on screen during the game (the page asks the phone to stay awake). If the host reloads, they can rejoin the same code and the game resumes.
- Each player's device only receives their own tiles. Messages pass through public servers unencrypted, so this is family-game privacy, not bank-grade.
- Tile appearance (5 colour themes, traditional or easy-read faces, size) is a per-player setting.
- The host sets play money per point, minimum faan, faan limit, half- or full-spicy payouts, and who pays on a discard win.

## Rules summary
Standard HK old-style: chow from the player on your left only, pung/kong from anyone, Mahjong beats pung beats chow. Flowers replaced from the back of the wall. Dealer stays on a win or a draw. See the in-game **Rules** button for the full faan table.

Everything is in `index.html`: one self-contained file.
