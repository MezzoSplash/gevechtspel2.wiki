# Multiplayer

Everything is peer-to-peer-hosted or dedicated-server hosted; there is no central matchmaking and no account. The host (or the dedicated server) is authoritative: clients never decide hits, deaths or bot actions.

## Version rule

Every peer must run the **same version** as the server, down to the net version baked into the build. If they differ the server refuses you with a message instead of letting you join a broken match. When a release changes map collision or anything on the wire, the net version is bumped — 0.5.19 clients cannot join a 0.5.20 server, and that is on purpose.

Check the version in the menu / title bar before you report "it won't connect".

## Host a match from the menu

**Multiplayer → Host.** Pick map, mode, bots, bot skill, limits and the port (default `7777`). Starting the host also starts the match; the host is a player, not a spectator.

On team modes a listen host gets two bot rows: **Bots with you** and **Bots against you**. That split only exists on a local or listen host — a dedicated server has no owner, so it always balances the bots itself and drops them as humans join.

## Join a match

**Multiplayer → Join** has three ways in:

1. **Server list** — your saved servers plus any found on the LAN, each with status, ping and player count. Type an address and a name and press **Save to list** to keep one; click a server to fill in its address, double-click (or **Join**) to connect. **Refresh** re-queries.
2. **Find LAN** — scans your local network for servers, no typing. This is the one to use at home.
3. **Direct connect** — type the IP (or hostname) in the address field and the port next to it, then **Join**. A **Recent servers** dropdown under the row fills both fields for you; picking one that includes a port sets both.

Everyone in the lobby picks their own **name** and **team** (team modes). The host starts the round.

## Ports and firewall

| Port | Protocol | Purpose |
| --- | --- | --- |
| `7777` | UDP | the game itself |
| `7778` (`port + 1`) | UDP | server-list status, ping, player count |

- **LAN / same machine:** opening nothing is fine.
- **Over the internet:** forward both UDP ports in your router and allow them in your firewall. Joining works with only `7777` open; you just won't show status/ping in the server list.
- A different port moves both: `./run-server.sh 7800` means game `7800`, status `7801`.

Windows: allow the game in the Windows Firewall prompt on first host, or add an inbound UDP rule manually. Linux with `ufw`: `sudo ufw allow 7777/udp && sudo ufw allow 7778/udp`.

## Connect from the command line

```bash
./run.sh -- --connect [IP_ADDRESS]:7777 --name Friend      # Linux / source
gevechtspel.x86_64 -- --connect 192.168.1.20:7777 --name Friend
```

`--connect` takes `host` or `host:port`; without a port it uses `Game.DEFAULT_PORT` (7777). `--name` sets your display name for that session.

## Chat and social

- **T** opens the chat line; the message goes to everyone in the match.
- **Tab** holds the scoreboard: score, kills, deaths, ping per player.
- The HUD shows who joins and leaves in the presence feed above the chat log.
- Discord Rich Presence is supported if Discord is running (see [Credits](https://github.com/MezzoSplash/gevechtspel2/blob/main/CREDITS.md)).

## Related

- [Dedicated Server](Dedicated-Server) — headless hosting, all flags, systemd
- [Troubleshooting](Troubleshooting) — refused, timeouts, "server list is empty"
