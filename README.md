<p align="center"><img src="./logo.png" alt="Better Selective Combat" width="100%" /></p>

<p align="center">Lets you choose which weapons should bypass <a href="https://modrinth.com/mod/better-combat">Better Combat</a> and use their original combat behavior instead.</p>

<p align="center"><img src="https://cdn.modrinth.com/data/ARaBurjl/images/b739fd47e38f1732bfc102c953e236b2bbdcc977.png" alt="The Runic Claymore with Better Combat enabled above and disabled below, with a torch in the offhand" width="100%" /></p>

<p align="center">
  <a href="https://fabricmc.net/"><img src="https://cdn.jsdelivr.net/gh/intergrav/devins-badges@0a3449fd26bf1375d2c5c26f096c8f30aa358766/assets/cozy/supported/fabric_vector.svg" height="44" alt="Available for Fabric" /></a>
  <a href="https://files.minecraftforge.net/"><img src="https://cdn.jsdelivr.net/gh/intergrav/devins-badges@0a3449fd26bf1375d2c5c26f096c8f30aa358766/assets/cozy/supported/forge_vector.svg" height="44" alt="Available for Forge" /></a>
  <a href="https://neoforged.net/"><img src="https://cdn.jsdelivr.net/gh/intergrav/devins-badges@0a3449fd26bf1375d2c5c26f096c8f30aa358766/assets/cozy/supported/neoforge_vector.svg" height="44" alt="Available for NeoForge" /></a>
</p>

<p align="center">
  <a href="https://modrinth.com/mod/better-selective-combat"><img src="https://cdn.jsdelivr.net/gh/intergrav/devins-badges@0a3449fd26bf1375d2c5c26f096c8f30aa358766/assets/cozy/available/modrinth_vector.svg" height="44" alt="Available on Modrinth" /></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/better-selective-combat"><img src="https://cdn.jsdelivr.net/gh/intergrav/devins-badges@0a3449fd26bf1375d2c5c26f096c8f30aa358766/assets/cozy/available/curseforge_vector.svg" height="44" alt="Available on CurseForge" /></a>
  <a href="https://github.com/wechirok/better-selective-combat/issues"><img src="https://cdn.jsdelivr.net/gh/intergrav/devins-badges@0a3449fd26bf1375d2c5c26f096c8f30aa358766/assets/cozy/documentation/issues_vector.svg" height="44" alt="Report an issue" /></a>
</p>

## Controls

<p align="left">Press <code>.</code> to toggle Better Combat for all your weapons.<br />Press <code>,</code> to toggle Better Combat for the weapon in your main hand.<br />If you’re holding a diamond sword, the change applies to all your diamond swords.</p>

<p align="left">Your choices take effect immediately and save automatically.<br />You can rebind both keys in Controls.</p>

## Multiplayer commands

Server rules apply to everyone. Use `held` for the item in your main hand or replace it with an ID like `minecraft:diamond_sword`.

| Command | Description |
| :--- | :--- |
| `/bsc` | Show the mod version |
| `/bsc help` | Show available commands |
| `/bsc disable <weapon_id>` | Disable Better Combat for a weapon |
| `/bsc disable held` | Disable Better Combat for the held item |
| `/bsc enable <weapon_id>` | Restore Better Combat for a disabled weapon |
| `/bsc enable held` | Restore Better Combat for the held item |
| `/bsc status <weapon_id>` | Check whether a weapon is disabled |
| `/bsc status held` | Check whether the held item is disabled |
| `/bsc list [page]` | List disabled weapons |
| `/bsc reload` | Reload the server configuration |

Operators with permission level 2 or higher can use `disable`, `enable` and `reload`. Other players need the `better_selective_combat.manage` permission through [LuckPerms](https://github.com/LuckPerms/LuckPerms).

## Setup

Install [Better Combat](https://modrinth.com/mod/better-combat). On Fabric, you also need [Fabric API](https://modrinth.com/mod/fabric-api).

> [!NOTE]
> ### Known issues
> To use your offhand with a weapon that normally requires both hands, install this mod on the client and server, then turn off Better Combat for that weapon. If you only install it on the client, the server still enforces the restriction.

## Config

### Server

The server creates `config/betterselectivecombat/server.json` automatically. Use `/bsc disable` and `/bsc enable` to update the list, or edit the file directly.

```json
{
  "disabled_weapons": [
    "minecraft:diamond_sword",
    "examplemod:reallysuperdoopergreatsword"
  ]
}
```

After editing the file, run `/bsc reload`. Players who are already online must reconnect for server rule changes to take effect on their clients.

### Client

Your preferences are saved separately in `config/betterselectivecombat/client.json`.

```json
{
  "enabled": true,
  "ignored_weapons": [
    "minecraft:diamond_sword"
  ]
}
```

The shortcuts update this file immediately. You don’t need to reconnect. Server rules take priority.

<details>
<summary>Building from source</summary>

Clone this repository and use JDK 25 to run the Gradle wrapper from the project root. Gradle selects the Java toolchain for each Minecraft version.

To build for Fabric on Minecraft 1.21.1, run the command for your system.

Linux and macOS

```sh
./gradlew collectReleaseJars -Ptargets=mc1211-fabric
```

Windows (PowerShell)

```powershell
.\gradlew.bat collectReleaseJars -Ptargets=mc1211-fabric
```

For another version or loader, replace `mc1211-fabric` with a target from [build.gradle](build.gradle), such as `mc1201-forge` or `mc1211-neoforge`. Omit `-Ptargets=mc1211-fabric` to build every supported combination.

The finished `.jar` files are in `build/release/`. The [build workflow](.github/workflows/build.yml) uses `buildAll` to run the builds and tests.

</details>

## License

[GNU General Public License v3.0](LICENSE)

<p align="center">
  <a href="https://ko-fi.com/wechirok"><img src="https://cdn.jsdelivr.net/gh/intergrav/devins-badges@0a3449fd26bf1375d2c5c26f096c8f30aa358766/assets/cozy/donate/kofi-singular_vector.svg" height="44" alt="Support me on Ko-fi" /></a>
</p>
