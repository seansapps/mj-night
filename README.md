# Mahjong Night

Hong Kong–style mahjong for playing with family online. One person creates a room, everyone else joins with a 4-letter code. No accounts and no install. Empty seats are filled by bots.

**Play:** open the GitHub Pages link for this repo (Settings → Pages shows it).

## How it works
- The person who creates the room is the **host**. Their browser runs the rules and connects directly to the other players' browsers (WebRTC via [PeerJS](https://peerjs.com)'s free public servers). Keep the host's page open and on screen during the game; a computer is best. If the host reloads, they can rejoin the same code and the game resumes.
- Each player only receives their own tiles, so hands stay private.
- Tile appearance (5 colour themes, traditional or easy-read faces, size) is a per-player setting.
- The host sets play money per point, minimum faan, faan limit, half- or full-spicy payouts, and who pays on a discard win.

## Rules summary
Standard HK old-style: chow from the player on your left only, pung/kong from anyone, Mahjong beats pung beats chow. Flowers replaced from the back of the wall. Dealer stays on a win or a draw. See the in-game **Rules** button for the full faan table.

Everything is in `index.html`: one self-contained file.
