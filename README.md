> [!WARNING]
> **This repository is archived and no longer maintained.**
> The Hammer ID fix now lives in **[GameFixes_mm](https://github.com/SlynxCZ/GameFixes_mm)**, one Metamod:Source plugin that bundles all of my CS2 server fixes. Each fix is turned on or off on its own in the config.
> Release binaries here were built against an older Metamod and may not load on current Metamod builds (plugin API 18).

## Migrating to GameFixes_mm

1. Remove `addons/hammer_id_fix/` and `addons/metamod/hammer_id_fix.vdf` from your server.
2. Install the latest **[GameFixes_mm release](https://github.com/SlynxCZ/GameFixes_mm/releases)**.
3. Enable the `hammer_id` block in `addons/game_fixes/game_fixes.ini`:

   ```
   "hammer_id"
   {
   	"enable"	"1"
   }
   ```

Issues and PRs go to [GameFixes_mm](https://github.com/SlynxCZ/GameFixes_mm).

---

# HammerIdFix

**Metamod plugin for fixing broken `CUtlString m_sUniqueHammerID` schema values on CS2 servers.**
