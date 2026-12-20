# NBA LIVE 19 · UnfairPolicies Live Run

**[Download the player launcher](https://github.com/DameMadeThat/UnfairPolicies-Live-Run/releases/latest/download/UnfairLive-Players.zip)** · [Release notes](https://github.com/DameMadeThat/UnfairPolicies-Live-Run/releases/latest)

Play **3v3 and 5v5** with invited players on one US East server. Each player chooses their own shot feedback. The host controls the court rotation, rules and experimental CPU lineups.

### Getting started

1. Set up your own [NBA LIVE 19 Native installation](https://github.com/danilenko22/NBA-LIVE-19-PS4-PORT-WINDOWS/releases/tag/nba19-v0.1.0). Save your player and exit the game.
2. Download and extract **UnfairLive-Players.zip**. Read **WireGuard.txt** for your invite. Send only your WireGuard public key to your host.
3. Activate your tunnel, run **UnfairLive.exe**, enter your name and select **Join Live Run**. In the game, choose **The One → Live Run**.

### Player controls

| Setting | Options |
| --- | --- |
| Green release | LIVE default, Fireworks, Grenade |
| Shot meter | LIVE default, Curve, Voltage |
| Graphics | Balanced, Low memory, Native default |
| Restore original | Bring back the HUD and indicator preference from before the change |

Click a setting to cycle through the choices. Custom effects use the game's shot indicator. Close LIVE and open the launcher again to apply changes or check for a signed update.

### CPU lineup check

Activate WireGuard and open v0.2.2 or later. The launcher applies the host's latest CPU picks and verifies the installed lineup with Ashburn. If the lineup changes during startup, reopen the launcher. For a persistent mismatch, check that you have the matching Native roster update. The comparison covers CPU records and player models. Your save, HUD and inventory stay local.

### Requirements

Windows x64, your own game and working Native runtime with bundled Python, a saved player, [WireGuard](https://www.wireguard.com/install/) and a private invite. Matching roster data is required for custom CPU lineups. The host assigns one seat per device.

### Profiles and updates

The first launch copies your Native player to a separate test profile under `%LOCALAPPDATA%\UnfairPolicies\LiveRunTest`. Later launches keep your test progress. Allow space for the copy and backups. Your player name and match data go to the game host. Keep saves, tunnel exports and private keys off public issue reports.

The Windows launcher checks GitHub and the private Ashburn update service for signed releases. The included signature verifies launcher updates and is separate from Windows publisher signing.

Independent community project. No game installation or server credentials are distributed here. Unaffiliated with EA, the NBA and the Native port maintainer.
