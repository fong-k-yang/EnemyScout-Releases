# EnemyScout updates

## 0.0.0.9 - Public Beta 9

- Beta 9 turns on crash checking and private report sharing by default. Saved preferences are preserved. Disable either under Settings > Diagnostics.
- On restart, matching EnemyScout crashes can send the UTC hour, version, job and zone IDs, view, combat state, exception category and recognized methods through Cloudflare to private GitHub issues. Cloudflare sees the connection IP. Reports exclude raw logs and names.
- Turn off Automatically share crash reports to keep previews local. Turning off Check for crashes on startup disables both and clears local reports. Previously sent reports remain private.

**SHA-256** for EnemyScout-0.0.0.9.zip

EB5778D68DD587B47DD89BBBCAED6CD5B4C49FB90DC3D985D8A70F97D6D71406

## 0.0.0.8 - Public Beta 8

- Beta 8 adds optional crash previews and private reporting under Settings > Diagnostics. Both are off by default.
- On restart, EnemyScout checks new Dalamud crash logs for EnemyScout stack frames. A match does not establish the cause.
- Sharing sends the plugin version, UTC hour, zone and job IDs, view, combat state, exception category and recognized methods through Cloudflare to private GitHub issues. Cloudflare sees the connection IP. Reports exclude names and raw logs.

**SHA-256** for EnemyScout-0.0.0.8.zip

219497C7AAA6E20A41A2EB0784BE136DD22C1560F1B0501F30E5D78BA093A078

## 0.0.0.7 - Public Beta 7

- Beta 7 addresses a crash during tank aggro tracking. Compact mode now uses party and enemy IDs captured during the live scan.
- Automatic switching between Missing Aggro and Full Aggro remains enabled for tanks in combat.

**SHA-256** for EnemyScout-0.0.0.7.zip

9039B48A4F54B8A54A1D6388872837846DF196A7F5B81E3333D35A9D8CD0F22E

## 0.0.0.6 - Public Beta 6

- Beta 6 aligns the outlines on Sort and Distance in compact mode. The new Required Addons tab shows addon status and a Download button for missing addons.
- Download opens the Dalamud installer for vnavmesh or optional Lifestream. Confirm installation in Dalamud.

**SHA-256** for EnemyScout-0.0.0.6.zip

8B5FC38F0B323BC2946228B85FF8B6D41352F80216E827D8B29462917C74F2FE

## 0.0.0.5 - Public Beta 5

- Beta 5 fixes the missing installer icon after installation by including the EnemyScout icon URL in the packaged manifest.

**SHA-256** for EnemyScout-0.0.0.5.zip

D178A7AC0BF6FCB5E718C716F17A419621947DD598D11383C740D354678F17FC

## 0.0.0.4 - Public Beta 4

- Beta 4 adds a Target / Teleport dropdown in compact mode with unlocked aetherytes grouped by region. Diagnostic commands are now available only in Dev Tools.
- Search by aetheryte, zone or region. Select a destination to teleport.
- Regular installs keep /enemyscout and /esct. The developer build also includes the EnemyScout icon.

**SHA-256** for EnemyScout-0.0.0.4.zip

2441D3235614CC9B38B073BA437E28740841FA021725ED3B86C6E2795AB3EEA1

## 0.0.0.3 - Public Beta 3

- Beta 3 automatically switches between Missing Aggro and Full Aggro for tanks in compact mode during combat. Other jobs keep the normal list.
- The tank view includes detected enemies targeting party members and ignores search, hunt rank and distance filters during combat. Normal filters return after combat. Full mode is unchanged.

**SHA-256** for EnemyScout-0.0.0.3.zip

0DB3C90B539EDD831609CFA8D6EB899F4A95B9DF8AA5EAB1DC0B43B366F0EBB5

## 0.0.0.2 · Public Beta 2

- Added the Updates tab in full mode with links to the changelog, public comments and bug reports.
- Added a Dalamud feed for installation and future updates.
- To switch from the private ZIP, disable the development copy before installing from the feed.

**SHA-256** for EnemyScout-0.0.0.2.zip

F59FDC889F95FC7739CA9461C725BD0267562F7B0ADCEC2E5C8A340D0C9B63E2

## 0.0.0.1 · Private Beta 1

- Included compact and full views, target selection, HP and cast bars, nearby player counts, and cached sightings.
- Changed how EnemyScout reads Occult Crescent levels and compact cast timing after crashes in earlier builds. Stability testing continues.

[Leave feedback or report a problem](https://github.com/fong-k-yang/EnemyScout-Releases/issues)


