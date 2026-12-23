# NBA LIVE 19 · UnfairPolicies Live Run

**[Download the player launcher](https://github.com/DameMadeThat/UnfairPolicies-Live-Run/releases/latest/download/UnfairLive-Players.zip)** · [Release notes](https://github.com/DameMadeThat/UnfairPolicies-Live-Run/releases/latest)

Play **3v3 and 5v5** with invited players on one US East server. Each player chooses their own shot feedback. The host controls the court rotation, rules and experimental CPU lineups.

### Getting started

1. Extract **UnfairLive-Players.zip** and run **UnfairLive.exe**. Enter your name and browse to **patch.big** in your complete NBA LIVE 19 game folder.
2. Leave **Auto** selected to download and verify the game engine on first use, or select **Use my Native** and browse to your existing **NBALive19.exe**.
3. Choose **Join Live Run**. If you’re new, create a build in The One, save it, close LIVE and choose Join again.
4. Use **Connect with Steam** to set up your Ashburn connection, or activate your existing WireGuard invite. Choose **The One → Live Run** to play.

### Level 100

On Join, UnfairLive brings recognized Ashburn builds below level 100 up to 100. New builds made during play receive the boost on the next Join. Live Run and Pro-Am account skill levels start at 100. Your overall ratings, play style, skill points and Head-to-Head rank stay the same.

### Player controls

| Setting | Options |
| --- | --- |
| Green release | LIVE default, Fireworks, Grenade |
| Shot meter | LIVE default, Curve, Voltage, No meter |
| One Court | Shootaround, CPU 1v1 |
| Graphics | Fast Load (default), Low memory, Native default |
| Restore original | Bring back the HUD and indicator preference from before the change |

Click a setting to cycle through the choices. Custom effects use the game's shot indicator. Close LIVE and open the launcher again to apply changes or check for a signed update.

### CPU lineup check

UnfairLive syncs the host’s CPU lineup when you join. You can keep your separate Native roster. If the host changes the lineup during startup, relaunch to sync the new picks.

### Requirements

Windows x64, your own supported US CUSA11355 base executable, compatible Ashburn game data, at least 2 GB free for setup and session content, and [WireGuard for Windows](https://www.wireguard.com/install/). Auto downloads about 22 MB from the [official runtime release](https://github.com/danilenko22/NBA-LIVE-19-PS4-PORT-WINDOWS/releases/tag/nba19-v0.1.0) and checks the download before using it. You don’t need a separate Native installation for Auto.

### Profiles and updates

**Use my Native** can import a saved player on the first launch. **Auto** can start fresh. Both use the same Ashburn profile under `%LOCALAPPDATA%\UnfairPolicies\LiveRunTest`. Later launches keep your test progress. Allow space for the copy and backups. Your player name and match data go to the game host. Keep saves, tunnel exports and private keys off public issue reports.

The Windows launcher checks GitHub and the private Ashburn update service for signed releases. The included signature verifies launcher updates and is separate from Windows publisher signing.

Independent community project. No game installation or server credentials are distributed here. Unaffiliated with EA, the NBA and the Native port maintainer.
