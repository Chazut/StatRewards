# StatRewards

<img src="branding/stat-rewards.png" alt="StatRewards orbital supply parcel" width="88" />

![Stars](https://img.shields.io/github/stars/Chazut/StatRewards?style=flat-square&label=STARS&color=007ec6)
![Issues](https://img.shields.io/github/issues/Chazut/StatRewards?style=flat-square&label=ISSUES&color=44cc11)
![Downloads](https://img.shields.io/github/downloads/Chazut/StatRewards/total?style=flat-square&label=DOWNLOADS&color=44cc11)

StatRewards gives your raid stats a payoff. Traders send loot by in-game mail when you reach repeatable milestones. The default setup includes **46 milestones**, from surviving raids and killing bosses to treating injuries and looting bodies.

## Installation

1. Pick the [release ZIP](https://github.com/Chazut/StatRewards/releases) for **SPT 4.1.x** or **SPT 5.0.x**. Stop the server and extract the ZIP next to `EscapeFromTarkov.exe`. The mod runs on the server.
2. Start the server and load your profile. StatRewards records the thresholds you've already reached. Future thresholds earn rewards.
3. Send any message to **StatRewards** in your in-game friends list to see your 10 closest milestones and how far you are from each one.

When upgrading an existing installation, replace only `SPT_Runtime/user/mods/StatRewards/StatRewards.dll` to keep your settings and progress. The ZIP includes the default `config/mod_config.jsonc`. Keep the `progress/` folder local to each installation.

## When a trader sends a parcel

StatRewards checks your stats when you return to the menu after a raid. These examples use the default settings.

| Milestone | Repeats every | Sender | Parcel |
| --- | --- | --- | --- |
| Survivor | 15 PMC raids survived | Prapor | 2 draws from roubles, barter items and weapons |
| Boss Hunter | 3 boss kills | Jaeger | 3 draws from weapons, gear, keys and roubles |
| Die Hard | 20 deaths | Therapist | 2 draws from meds, gear and roubles |

For example, if you install with 27 PMC raids survived, your next **Survivor** parcel is due at 30, then 45. Crossing several thresholds for the same milestone between checks puts those rewards into one trader message.

## How loot is picked

Each milestone has a weighted pool and a number of draws per payout. With **Varied parcels** on by default, a parcel prefers categories it hasn't used yet and avoids repeating an item while other items are available. For example, a three-draw pool with meds, ammo and roubles gives one of each when all three are available. A pool containing only meds can still give several different medical items.

Weights choose between eligible entries. Turning **Varied parcels** off makes each draw independent. The weapon category gives guns with their default presets, and the ammo category gives full stacks.

## Configure rewards

Open **StatRewards** in the SPT web menu as an administrator, or visit `/statrewards` on your server. Search by milestone name or stat, then choose what to change.

| Setting | What it controls |
| --- | --- |
| **Milestone interval multiplier** | Changes reward frequency across the board. At `2`, Survivor takes 30 successful raids instead of 15. |
| **Base interval** | Changes how often one milestone pays out. Set it to `0` to pause that milestone. |
| **Draws and reward pool** | Choose how many draws go in a parcel, then set categories, specific items, quantities and weights. |
| **Milestone name and trader mail** | Choose the sender and write the message the player receives. |

Choose **Preview parcel** to sample up to six draws using your server's item database. Save your settings and restart the server to apply them.

### Custom milestones and optional preset

To add a milestone, copy an entry in the [default configuration](config/mod_config.jsonc) and give it a unique `id`. The ID is how StatRewards tracks that milestone across sessions. Use `stat_key` to select a profile counter and `stat_subkey` for a qualifier, such as `ExitStatus` with `Survived`. The `divisor` converts the raw counter into the units you want to reward. See the [profile stat reference](DESIGN.md#available-profile-stats).

The ZIP also includes a [random loot preset](addons/random_loot/mod_config.jsonc). Its 48 milestones each draw three times from the same pool. To use it, back up your active config, copy the preset over `config/mod_config.jsonc`, then restart the server.

## Build and test

Both targets share one source tree. Use the .NET 10 SDK and the server from the target installation. Run these commands from the repository root.

### SPT 5.0

```powershell
$spt = 'D:\Games\SPT5\SPT_Runtime'
dotnet build src/StatRewards -c Release -p:SPTVersion=5.0 "-p:SPT_DIR=$spt" -p:DeployMod=false
dotnet run --project tests/StatRewards.Checks -c Release -p:SPTVersion=5.0 "-p:SPT_DIR=$spt" -p:DeployMod=false -- $spt
```

Copy `src/StatRewards/bin/5.0/Release/net10.0/StatRewards.dll` into `user/mods/StatRewards` under the runtime. Copy the config and optional preset folders on first install. Keep `progress` local to each installation.

### SPT 4.1

Set `$spt` to your SPT 4.1 runtime. The checks use your installation's items and presets in memory, without loading profiles.

```powershell
$spt = 'D:\Games\SPT-4.1\SPT_Runtime'
dotnet build src/StatRewards -c Release -p:SPTVersion=4.1 "-p:SPT_DIR=$spt" -p:DeployMod=false
dotnet run --project tests/StatRewards.Checks -c Release -p:SPTVersion=4.1 "-p:SPT_DIR=$spt" -p:DeployMod=false -- $spt
```

[Release notes](RELEASE_NOTES_v2.0.0.md) · [Report an issue](https://github.com/Chazut/StatRewards/issues) · [MIT license](LICENSE)
