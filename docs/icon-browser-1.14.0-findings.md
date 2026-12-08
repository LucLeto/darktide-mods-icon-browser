# Icon Browser × Darktide 1.14.0: compatibility investigation

**Priority:** P2. Tool mod.
**Scope:** investigation, plus a regeneration of the icon data the owner asked for.
**Date:** 2026-12-08.
**Subject:** Icon Browser 2.1.0 on Darktide 1.14.0, the Sisters Novitiate update (internal archetype `dauntless`).

**Evidence labels:**

| Label | Meaning |
|---|---|
| **[SRC]** | Read in decompiled game Lua or in mod source, at the revision stated |
| **[RT]** | Observed in the running game through LuaExec/dt-cli or the game's console log |
| **[BND]** | Read from the installed 1.14.0 bundles with limn 0.7.2 (added after the 2.1.1 release; IB114-18, IB114-19) |
| **[USR]** | Performed in game by the owner and reported back; log evidence is quoted where it exists |
| **[PN]** | Official patch-note statement; not source evidence |
| **[HYP]** | Hypothesis, not verified |

Game paths are relative to the decompiled source root (`scripts/...`). Mod paths are relative to this repository.

---

## 1. Executive verdict

| Area | Verdict | Summary |
|---|---|---|
| Mod loading and runtime contracts | **Compatible** | 2.1.0 loads on 1.14.0 without errors [RT]. No game function, table, pass template or package-manager call it uses changed in a breaking way [SRC]. The mod installs no hooks. |
| Package loading | **Compatible** | All 124 packages 2.1.0 requests exist in 1.14.0 and load [RT]. |
| Index coverage of new UI materials | **Feature gap. Fixed in the working tree; release pending.** | Not indexed in 2.1.0: the 4 Dauntless class icons, `category_dauntless`, `body_builds`, 8 new weapon HUD icons, the holy grenade, and the new `hud/tagging/` smart-tag family. The regenerated index has 767 paths (+18), and all 18 render in game [RT][USR]. |
| Unloaded and orphaned icons | **Expected data change** | 9 indexed paths lost every script reference and no longer load: the 7 old `class_badges/*_01` and 2 ability placeholders. They show NOT AVAILABLE as designed [RT]. |
| Localized names | **Minor confirmed regression (cosmetic)** | The old class badges lost their class-name source because `archetype_badge` became a texture [SRC][RT]. Dauntless class icons resolve to "Sister Novitiate" [RT]. |
| Talent, ability, buff and penance icons of the new class | **Design boundary (feature gap, not a regression)** | All 194 Dauntless talent, ability-HUD, buff-HUD and penance icons are **textures** drawn through container materials. A material-only index cannot list them. This was already true for every older class. |
| Mod reload (Ctrl+Shift+R) | **Pre-existing bug, confirmed** | After a reload the view keeps using the pre-reload mod object, so it shows stale data. Every reload also logs 347 "Force-unloading package" warnings [RT]. 1.14.0 did not cause this. |
| Related mods (icon needs) | **Feature gaps in Radar and Perfect Keystones** | Radar has no `dauntless` class icon and uses a grenade placeholder that no longer loads. Perfect Keystones lacks the 3 Dauntless keystones. NumericUI, Killfeed Improvements and Perfect Thrust need nothing. Healthbars is open, pending a mission test. |

**Highest-priority finding:** IB114-01, IB114-02 and IB114-03. The shipped 2.1.0 data cannot show the new class, weapon and tag icons. This needs a data-only update (2.1.1). The regenerated data is in the working tree and passed in-game checks through an in-memory swap. It still needs a release: commit, version bump, Nexus upload.

---

## 2. Evidence and revision inventory

| Item | Value |
|---|---|
| Mod revision | `LucLeto/darktide-mods-icon-browser` @ `c7289da` ("Added Creadits"), Icon Browser **2.1.0**. The installed Vortex copy is identical except for `__folder_managed_by_vortex` marker files (`diff -rq`). Nexus page 820 also shows 2.1.0 (last updated 2026-10-27) and links this repository. |
| Mod working tree (this investigation) | Uncommitted changes: `tools/generate_icon_data.lua` (+`hud/tagging/` prefix), the regenerated `IconIndex.lua` and `IconSources.lua`, and the README snapshot line. This report is untracked. |
| Old game baseline | Darktide **1.13.4**, local source repo commit `e46b8926cfa3fa35503e4b80b15aab7a804314e4` |
| New game source | Darktide **1.14.0**, local source repo `master` @ `293af811c4b37f6dee21188801624e37d3a2cb68` ("Added Version 1.14.0 (Scripts) 12-07-26"). Its `scripts/` tree `b1d31e22ca7dd751bdab170a9a17eeaff1491e90` is identical to the handoff's commit `88536262a6a2b1cb5031921dcaeb42bd2bef76b8`, which is no longer on any branch, and to the supplied `Darktide-Source-Code-1.14.0.zip` (SHA-256 `b8e8eb0d116b90c26ff5e4a1ef6dd28e43e33654c5584e48727adb6dea5f6e4c`; 5,396 Lua files). Aussiemon's upstream repository was not yet on 1.14.0. |
| Running game | `APPLICATION_SETTINGS.game_version = "1.14.0-b837429"`, `content_revision = 143251`, `BUILD_IDENTIFIER = 2e44b405496d552d6e9bbdec6363fe4b7db82adc` [RT] |
| Master items export | `master_items_export_v143251_1796684949.lua` (`cached_version` 143251, 14,328 items). It matches the running content revision. The previous v139617 export is no longer on disk. |
| Patch notes | Forum post "Free Update! Patch 1.14.0 out now! Sisters Novitiate later today": read in full via `https://forums.fatsharkgames.com/raw/128400` (HTTP 200). Topic created 2026-12-07T08:37Z; post #1 edited (version 8, 11:25Z), so later edits may differ. |
| Nexus page | Plain fetch blocked (HTTP 403). Read with a browser user agent (HTTP 200). |
| Tools | LuaJIT 2.1 (`-bl` syntax checks, `-joff` timing); LuaExec dt-cli 2.1.0 against the running game (PID 44308, 2026-12-08 00:58–01:12). Follow-up the same day: limn 0.7.2 (`tools/limn/0.7.2/`, git-excluded; release zip SHA-256 `df89b4ff…1c997`) over the installed `bundle` folder; no dtmt. |
| Related mods inspected (installed copies) | Radar 4.0.0, Healthbars 26.10.24, Perfect Keystones 1.0.3, NumericUI 26.12.08 (it updated to this during the investigation), Killfeed Improvements 26.11.22, Perfect Thrust 1.5.0 |

**Files inspected**
- **Mod:** every script under `IconBrowser/scripts/mods/IconBrowser/` and `tools/generate_icon_data.lua`.
- **Game:** `git diff e46b8926c 293af811c` for every module the mod requires, plus the archetype, talent, ability and buff settings, the UI views and HUD elements named below, `views.lua`, `ui_settings.lua`, the package manager, `state_loading.lua` and `global_tables.lua`.
- **DMF:** the installed DMF sources (package manager, io, settings, localization, loader).

**Missing sources**
- Bundle-level inspection only by resource hash and package lists (IB114-18, IB114-19); material contents were not decoded.
- No DLC-owning account. The probe did not report the `dauntless` DLC as unlocked on this account; see §7.

---

## 3. Hook/API compatibility matrix

Icon Browser installs **no** `mod:hook`, `hook_safe`, `hook_origin` or `hook_require`. Its game contracts are the modules it requires, the globals it calls and the data tables it reads.

| Mod file:function (line) | Contract | 1.13.4 | 1.14.0 | Changed? | Impact | Conf. |
|---|---|---|---|---|---|---|
| `IconBrowser.lua:_register_view` (356-376) | Writable `Views` table; UIViewHandler does `require(view_settings.path)` then `class:new` | `ui_view_handler.lua:797-799` | `:806-808` | No (line shift) | None | High |
| `IconBrowser.lua:_register_view_module_preload` (331-353) | Engine `require` honours `package.preload`; module cached in `package.loaded` | DML `require` wrapper | same | No | Pre-existing reload bug, IB114-10 | High [RT] |
| `IconBrowser.lua:_register_view` (369) | `state_bound` views close on a game state change | `ui_manager.lua:726-728` | `:762-764` | No | None | High |
| `IconBrowser.lua` open/close (1318-1391) | `Managers.ui:open_view / close_view / view_active` | `ui_manager.lua:591/643/651` | `:627/679/687` | No | None | High |
| `icon_browser_view.lua` lifecycle | `BaseView.init / on_enter / on_exit / update / draw / _draw_widgets / _add_element / _force_update_scenegraph` | `base_view.lua` | same; only `_text_word_wrap` added (:631) | Additive | None | High |
| `icon_browser_view.lua:draw` (3321-3341) | `UIRenderer.begin_pass / end_pass / text_size` | `ui_renderer.lua:534/551/1108` | `:544/561/1118` | Only `destroy(self, world, destroy_gui)` changed, which the mod doesn't call | None | High |
| `icon_browser_view.lua` widgets | `UIWidget.init / destroy / draw / create_definition` | `ui_widget.lua:31/55/712/76` | same | No | None | High |
| `icon_browser_view_definitions.lua:16-22` | Terminal button, scrollbar and text-input pass templates; `UIFontSettings`, `UISoundEvents`, `UIWorkspaceSettings`; 17 `Color.terminal_*` | unchanged | unchanged (sound events additive) | No | None | High |
| `icon_browser_view.lua:_setup_input_legend` (531-545) | `ViewElementInputLegend:add_entry`; input actions `back`, `confirm_pressed`, `hotkey_item_customize`, `hotkey_item_favorite`, `navigate_*_continuous` | `default_view_input_settings.lua` | only the gamepad `open_news` remap changed | No | None | High |
| `icon_browser_view.lua` (various) | `callback(obj, fn, ...)` | max 5 arguments | max 10 arguments, `ferror` above | Yes | None (the mod binds at most 1) | High |
| `IconBrowser.lua:_package_is_available` (400-412), `_load_package_list` (419-431) | `Application.can_get_resource("package", n)`, DMF `load_package` / `package_status` | `package_manager.lua:93/347/351` | unchanged | No | None; 124 of 124 available [RT] | High |
| `IconBrowser.lua:_load_global_icon_packages` (494-511) | `GLOBAL_RESOURCES`, `StateLoading._load_global_packages`, `Managers.package:load(n, "global", nil, true)` | `state_loading.lua:261-273`, `global_tables.lua:47-54` | unchanged | No | None | High |
| `IconBrowser.lua:is_icon_material_loaded` (1105-1115) | `can_get_resource("material", p)` means "loaded" | not checkable in source | false → true → false across a package load and release | — | Assumption confirmed, IB114-09 | High [RT] |
| `IconBrowser_assets.lua:_localize_key` (630-655) | `LocalizationManager:exists` and `Localize` | `localization_manager.lua:323` | `:335`; `_handle_error` now records missing keys and logs them at shutdown | Body | None (the mod checks `exists` first) | High |
| `IconBrowser_assets.lua:_collect_archetypes` (553-572) | `archetype_badge` holds a **material** | `content/ui/materials/icons/class_badges/<c>_01` (e.g. `adamant_archetype.lua:12`) | `content/ui/textures/icons/class_badges/<c>_01` (e.g. `:13`) | **Yes** | Badge names regress, IB114-04 | High [RT] |
| `IconBrowser_assets.lua` name sources (616-625) | `ArchetypeSettings.archetype_names` loaded dynamically; mission types, circumstances, wallets, danger levels, recipes, UISettings lookups | 7 archetypes | +`dauntless` (`archetype_settings.lua:7`); +3 live-event circumstances | Additive | Dauntless names resolve automatically once indexed [RT] | High |
| `Clipboard.put` (IconBrowser.lua:1150-1297) | returns truthy on success | `text_input_pass_templates.lua:411-413` | same | No | None | High |
| DMF (`mod:io_dofile`, package manager, settings, `notify`, `command`) | DMF hook targets in game code | present | all present; only `LocalizationManager.localize`'s body changed | No | None | High |

**Removed modules:** none of the modules the mod requires was removed or renamed. 1.14.0 deleted the `live_event_{skulls_guns,torment}_progress_view` definition files; the mod uses none of them. Their packages still exist.

---

## 4. Findings

### IB114-01: Six new script-named icon materials missing from the index
- **Type:** confirmed feature gap. Fixed in the working tree.
- **Severity:** Medium.
- **Scenario:** a modder searches for the new class icons on 2.1.0; they are absent.
- **Evidence [SRC], 1.14.0:**
  - `content/ui/materials/icons/classes/large/dauntless` (`scripts/settings/archetype/archetypes/dauntless_archetype.lua:14`)
  - `icons/classes/dauntless` (`:17`)
  - `icons/classes/dauntless_terminal` (`:18`)
  - `icons/classes/dauntless_terminal_shadow` (`:19`)
  - `icons/achievements/categories/category_dauntless` (`scripts/ui/views/penance_overview_view/penance_overview_view_settings.lua:168`)
  - `icons/item_types/body_builds` (`scripts/ui/views/character_appearance_view/character_appearance_view.lua:5688`)
- **Why they're missing:** the index is generated, not hand-maintained (`tools/generate_icon_data.lua` scans double-quoted `content/ui/materials/` literals). 2.1.0 was generated from 1.13.4. Nothing is discovered at runtime, so new icons appear only after regeneration.
- **Fix:** regenerated (§5, T06-T08). All six render in the main menu and the hub [RT][USR]. The class icons resolve to the localized name "Sister Novitiate" through `archetypes.dauntless` [RT].
- **Next step:** release 2.1.1 (follow-up F1).

### IB114-02: New weapon HUD icons come only from item data
- **Type:** confirmed feature gap. Fixed in the working tree.
- **Severity:** Medium.
- **Evidence:**
  - [SRC] The new weapon templates (`flamer_pistol_p1`, `meltagun_p1`, `crossbow_p1`, `maul_2h_p1`, `chainsword_2h_p2`, `combatsword_p4`, `combatsword_shield_p1`) contain no `content/ui` literal.
  - [Export] Their HUD icons are master-item `hud_icon` values in export v143251.
  - Added by the regeneration:
    - `icons/weapons/hud/{chainsword_2h_p2_m1, combatsword_p4_m1, combatsword_shield_p1_m1, combatsword_shield_p1_m2, crossbow_p1_m1, flamer_pistol_p1_m1, maul_2h_p1_m1, meltagun_p1_m1}`
    - `icons/throwables/hud/holy_grenade` (item `content/items/weapons/player/grenade_holy`)
  - [RT] All 9 load. Meltagun renders [USR] and resolves to "Kantrael MkIb Meltagun".
- **Note:** `combatsword_p4_m2` has no material `hud_icon` in the export.
- **Next step:** release (F1). Every future game update needs a fresh export (F6).

### IB114-03: The new smart-tag family `hud/tagging/` is outside the indexed prefixes
- **Type:** coverage gap. Fixed in the working tree with a generator change the owner approved.
- **Severity:** Low–Medium.
- **Evidence:**
  - [SRC] 1.14.0 replaces `hud/interactions/icons/enemy` for unit threats with `content/ui/materials/hud/tagging/tag_enemy` (`scripts/ui/hud/elements/world_markers/templates/world_marker_template_unit_threat.lua:19`). It adds `hud/tagging/tag_enemy_debuff` (`scripts/settings/smart_tag/double_tag/cryptic_double_tag_templates.lua:78`, `world_marker_template_unit_threat_veteran.lua:19`) and `hud/tagging/tag_enemy_mastiff` (`adamant_double_tag_templates.lua:14`).
  - 1.13.4 has no `hud/tagging` literal.
  - [PN] "Tag icons updated, with colors depending on the tag's effect."
- **Fix:** `INDEXED_PREFIXES` gains `content/ui/materials/hud/tagging/`:

  ```lua
  local INDEXED_PREFIXES = {
      "content/ui/materials/icons/",
      "content/ui/materials/hud/interactions/",
      "content/ui/materials/hud/tagging/",
      "content/ui/materials/backgrounds/scanner/",
  }
  ```

  The 3 paths fall into the existing `hud` category (`IconBrowser_assets.lua` prefix `hud/`), load, and render [RT][USR].

### IB114-04: Class-badge materials lost their localized class name
- **Type:** confirmed regression (cosmetic).
- **Severity:** Low.
- **Evidence:**
  - [SRC] `IconBrowser_assets.lua:553-559` lists `archetype_badge` as a material name source.
  - In 1.14.0 that field is a texture for all 8 archetypes, e.g. `adamant_archetype.lua:13` (`content/ui/textures/icons/class_badges/adamant_01`).
  - `add()` (`IconBrowser_assets.lua:685-694`) drops paths that aren't indexed.
  - [RT] `class_badges/adamant_01` now shows "Adamant 01" (name source `filename`), where 1.13.4 showed the localized class name.
- **Reasoning:** the badges are now drawn as textures through `icons/class_badges/container` with `material_values.badge` (`scripts/ui/views/main_menu_view/main_menu_view.lua:1094`). The 7 old materials no longer load (IB114-05), so the name barely matters.
- **Next step:** optional cleanup (F4). Do not add texture paths to `ARCHETYPE_ICON_FIELDS`.

### IB114-05: Nine indexed paths are orphaned and no longer load
- **Type:** expected data change, handled by design.
- **Severity:** Info.
- **Affected paths:**
  - `icons/class_badges/{adamant,broker,cryptic,ogryn,psyker,veteran,zealot}_01`
  - `icons/abilities/throwables/default`: 41 refs in 1.13.4 → 0
  - `icons/abilities/ultimate/default`: 18 refs → 0
- **Evidence:**
  - [SRC] No 1.14.0 script names them. `icons/abilities/combat/default` dropped from 38 refs to 1 (`dauntless_abilities.lua:12`).
  - [RT] None of the 9 loads in the main menu or the hub. With them, the full unloaded set is 35 paths: the 26 that 1.13.4 already never shipped, plus these 9.
- **Reasoning:** the index only grows by design, so they stay listed with a red NOT AVAILABLE marker. The regeneration dropped their stale `refs`, so the inspector no longer cites 1.13.4 lines for them.
- **Next step:** none for Icon Browser. Radar is affected (IB114-11).

### IB114-06: Dauntless talent, ability, buff and penance icons are textures
- **Type:** design boundary (feature gap); not a 1.14.0 regression.
- **Severity:** Medium for the goal of using Icon Browser in other investigations.
- **Evidence [SRC], 1.14.0:**

  | Textures | Count | Example |
  |---|---|---|
  | `textures/icons/talents/dauntless/*` | 104 | `dauntless_tree.lua:44`, keystones `:997`, `:1329`, `:1359` |
  | `textures/icons/buffs/hud/dauntless/*` | 55 | `dauntless_buff_templates.lua:1458`, `:1886`, `:2330` |
  | `textures/icons/abilities/hud/dauntless/*` | 6 | `dauntless_abilities.lua:27-134` |
  | Penance textures | 29 | — |
  | `textures/icons/class_badges/dauntless_01` | 1 | `dauntless_archetype.lua:15` |

  1.14.0 adds 276 texture paths under `textures/icons/` in total; 194 of them are Dauntless.
- **How the game draws them:** through container materials with `material_values`:
  - Talents: `content/ui/materials/frames/talents/talent_icon_container`, key `icon` (`talent_builder_view_node_definitions.lua:148`, `:205-213`).
  - HUD abilities: `icons/talents/hud/combat_container`, key `talent_icon` (`hud_element_player_ability.lua:295`).
  - Buffs: `icons/buffs/hud/buff_container_with_background`, keys `talent_icon` / `gradient_map` (`hud_element_player_buffs_polling.lua:484-485`).
  - Badges: `icons/class_badges/container`, key `badge`.
  - Penances: `icons/achievements/achievement_icon_container_v2`, key `icon`.
  - All of these containers except `frames/talents/talent_icon_container` are already indexed.
- **Reasoning:** a material-only browser cannot preview a texture directly. Every older class has the same limitation. "Act of Faith" (`talent_builder_view_settings.lua:162`), "Faith" (`loc_term_glossary_dauntless_faith`) and "Sanctification" exist only as talent and buff identifiers (e.g. `dauntless_talents.lua:4830-4836`). No Faith, Act or Sanctification **material** exists.
  - The Faith resource bar uses non-indexed materials: `effects/hud/resource_bar/ghost_bar`, `glow` (`hud_element_player_ability_resource_bar_definitions.lua:174/198`) and `frames/frame_glow_01`.
- **Next step:** optional enhancement F5. It is a design decision, not a fix.

### IB114-07: Runtime contracts unchanged
- **Type:** no change.
- **Evidence:** the §3 matrix [SRC]. In game, 2.1.0 initialized with `Init DMF mod 'IconBrowser' [... version: '2.1.0' ...]`, logged no errors at load, while the view was open in the main menu, or in the hub [RT]. The only errors in the session were a vanilla, repeated `[ItemPackage] Unable to find item fa39e85e-…`, which is unrelated.

### IB114-08: Package lists are compatible; the regenerated list changes by +3/−2
- **Type:** no change, with one data note.
- **Evidence:**
  - [RT] 124 of 124 requested packages are available and loaded. After the swap the mod requested 126, including the 2 new list entries, and all loaded.
  - [SRC] The regenerated `IconSources.packages` changes:
    - Added: `packages/content/live_events/saints_grudge/live_event_saints_grudge_ui_assets`, `packages/ui/constant_elements/popup_handler/popup_handler`, `packages/ui/views/main_menu_view/main_menu_view` (also in the hard-coded list).
    - Dropped: `live_event_skulls_guns_progress_view` and `live_event_torment_progress_view`. Their definition files were deleted in 1.14.0, so they no longer own an indexed icon. The 3 affected materials keep other packages (`live_events_view` and others).
  - [RT] `packages/ui/views/talent_builder_view/dauntless` is available. `packages/ui/dlc/dauntless` and the `class_selection_dauntless` level report unavailable. The Dauntless class icons load anyway, so they ship in base content.

### IB114-09: `can_get_resource("material")` reports the loaded state
- **Type:** resolves a long-standing hypothesis.
- **Severity:** Info.
- **Evidence [RT]:** in the main menu, `live_event_saints_grudge_progress_view`'s 3 materials:
  1. Returned `false` while its package was not loaded.
  2. Returned `true` after `Managers.package:load(…, "IconBrowserInvestigation")`.
  3. Returned `false` again after `release`. Afterwards, 0 references remained.
- **Impact:** NOT AVAILABLE and `/icon_browser_unloaded` are reliable (`IconBrowser.lua:1105-1115`). NumericUI relies on the same semantics (`TeamPlayerPanel.lua:1030`, `ImprovedDeployables.lua:197`).

### IB114-10: Stale view after a DMF reload, and force-unload warnings
- **Type:** pre-existing bug, runtime-confirmed; not caused by 1.14.0.
- **Severity:** Medium for a developer tool. Reloading after changing files is a normal workflow.
- **Evidence:**
  - [SRC] The view module is loaded through `require`. `_register_view_module_preload` (`IconBrowser.lua:331-353`) installs the preload only if none is present. `icon_browser_view.lua:38` captures `local mod = get_mod("IconBrowser")`.
  - [RT] After Ctrl+Shift+R:
    - `package.loaded["IconBrowser/scripts/mods/IconBrowser/icon_browser_view"]` is still a table.
    - `debug.getupvalue` on `CLASSES.IconBrowserView.init`, `on_enter` and `_run_query` finds a `mod` that is **not** the live `get_mod("IconBrowser")`.
    - The old object held 767 paths while the live one held 749, and the owner saw the pre-reload data in the reopened view.
    - The reload logged **347** `[DMF Package Manager] Force-unloading package '…'` warnings for IconBrowser, because the mod never releases its packages (no `on_unload`). The count includes per-material "packages" such as `content/ui/materials/icons/pocketables/hud/landmine_fire`.
- **Reasoning:** after a reload, changes to the view code or the index don't appear until the game restarts. The comment at `IconBrowser.lua:824` ("State kept across DMF reloads") describes the mod-table fields, which the live object does reload. It does not describe the view.
- **Open question [HYP]:** whether favorites or recent edits made in a stale view persist correctly. Both objects write DMF settings under the same mod name.
- **Next steps:** F2 and F3.

### IB114-11: Icon needs of related mods
- **Type:** feature gaps in other mods; coordination notes.
- **Radar 4.0.0 (Medium):**
  - `ui/Radar_hud_element.lua:99-107` `PLAYER_CLASS_ICONS` has no `dauntless` key. The lookup at `:3745` yields `nil` for a Dauntless teammate.
  - Its grenadier marker uses `content/ui/materials/icons/abilities/throwables/default` (`Radar_data.lua:239, 243`; `Radar_enemy_definitions.lua:696, 708`), which no longer loads [RT]. Caveat: measured with Icon Browser's package set; Radar's own 22-package set was not tested.
  - Needed: `content/ui/materials/icons/classes/dauntless` (`dauntless_archetype.lua:17`).
  - Grenade candidates, both indexed:
    - `icons/throwables/hud/small/party_grenade` (`scripts/settings/equipment/weapon_templates/grenades/holy_grenade.lua:18`)
    - `hud/interactions/icons/grenade` (`scripts/settings/interaction/interaction_templates.lua:89`)
  - Optional, to match vanilla: `hud/tagging/tag_enemy*` (IB114-03).
- **Perfect Keystones 1.0.3 (Low):**
  - `PerfectKeystones_registry.lua:119` `Registry.ARCHETYPES` lists 7 archetypes and no Dauntless keystones. The mod draws no icons.
  - Keystone ids: `dauntless_keystone_spell_slinger`, `dauntless_keystone_radiance` (icon `_radiance_base`), `dauntless_keystone_auto_chastise` (`dauntless_tree.lua:1000/1332/1362`).
- **NumericUI 26.12.08 (none):**
  - Archetype glyphs come from `UISettings.archetype_font_icon`, which has `dauntless` (`ui_settings.lua:564`).
  - The blitz icon takes the item `hud_icon` first (`TeamPlayerPanel.lua:991-1030`). The holy grenade item's `hud_icon` is `icons/throwables/hud/holy_grenade`, which loads [RT].
- **Healthbars 26.10.24 (open, [HYP]):**
  - `DOT_ORDER` (`HealthbarMarker.lua:489`) has no entry for the new minion-only holy damage-over-time (`weapon_buff_templates.lua:3125`) or `dauntless_holy_grenade_dot` (`:3459`).
  - No purpose-made material exists. The Dauntless holy buff icons are textures (IB114-06).
- **Killfeed Improvements 26.11.22 and Perfect Thrust 1.5.0:** no icon paths, no archetype icon tables. Nothing needed.

### IB114-12: Source references were stale
- **Type:** data drift, fixed by the regeneration.
- **Severity:** Low.
- **Evidence:** of 1,420 `refs` in 2.1.0, only 1,081 still match 1.14.0 lines exactly. 6 pointed into deleted files. Archetype refs shifted by about +1 line.
- **Fix:** the regenerated sources:
  - cite 1.14.0 lines
  - hold 723 material entries, 174 with items and 189 item rows (was 714 / 165 / 177)
  - lost no item rows
- **Sizes:** they changed for only 4 paths:
  - `class_badges/container`: +400x240
  - `generic/light_arrow`: +16x26
  - `list_buttons/box`: new 32x32
  - `list_buttons/check`: +32x32

  `item_types/upper_bodies` lost its size. The [PN] "squished icon" fixes touched no `weapons/hud` size, because those paths carry none.

### IB114-13: Filename names for some new paths
- **Type:** optional enhancement.
- **Severity:** Low.
- **Evidence [RT]:**
  - `category_dauntless` → "Category Dauntless", `body_builds` → "Body Builds", `hud/tagging/tag_enemy` → "Tag Enemy". None has a name source.
  - The holy grenade shows the definition fallback "Grenade Holy" (source `master_items.grenade_holy`), so its item display key did not localize.
- **Next step:** none required. The material path is the identifier.

### IB114-14: Corrections to the handoff
- **Type:** information.
- **Corrections:**
  - The radiance keystone's talent id is `dauntless_keystone_radiance`; `dauntless_keystone_radiance_base` is only its icon name.
  - `dauntless_archetype.lua`'s table spans 13-139, not 11-132.
  - The keystone node at 1359 ends at 1387.
  - The `5373-5465` range cuts off `dauntless_passive_resist_death_effect`, which runs to 5499.
  - `templates.holy` (`weapon_buff_templates.lua:3125-3205`) has no `hud_icon`: it is minion-only and uses `minion_effects`.
  - The handoff's references are otherwise accurate.

### IB114-15: Patch-note items mapped to source
- **Type:** information.

| Patch note [PN] | Source result [SRC] |
|---|---|
| Blight Marks (boss health bar, Mission Terminal, Havoc menu) | Internal name `grudge_marks`, new in 1.14.0. The boss health bar lists marks as **text** (`hud_element_boss_health.lua:574-615`). The card reuses the indexed `icons/circumstances/nurgle_manifestation_01` (`scripts/utilities/ui/grudge_marks_card.lua:135`). Buff icons are textures (`grudge_marks_buff_templates.lua:535-802`). No new material. |
| Poxwalker spewers modifier ("icon nearly identical", player replies) | Confirmed: it reuses `nurgle_manifestation_01` (`havoc_circumstance_template.lua:129`). |
| Tag icons updated | IB114-03 |
| New Meltagun and Novitiate weapons | IB114-02 |
| Defend the Faithful event | Saints' Grudge view materials under `content/ui/materials/live_events/saints_grudge/` (not an indexed family); its UI asset package is now loaded (IB114-08) |
| "Redeemed" renamed "Revered"; Social Menu Rename removed; controller rebinding | No impact on Icon Browser |
| Squished weapon, class and portrait icon fixes | Size data, IB114-12 |
| Mods | Not mentioned in the notes |

### IB114-16: The README calls the master-items export optional
- **Type:** documentation risk.
- **Severity:** Low.
- **Evidence [SRC]:** `tools/generate_icon_data.lua:716-723` and `:620`. Without `--master-items`, every `items` entry is dropped and `items_version` becomes `"none"` (165 entries in 2.1.0). The README's "Regenerating the icon data" section says "optionally".
- **Next step:** F6.

### IB114-17: Performance with the larger set
- **Type:** information. The pre-existing hot path grows slightly.
- **Evidence:**
  - [SRC] While an open is pending, `mod.update` (`IconBrowser.lua:1342-1348`) runs `_ensure_icon_packages_loaded` every frame. That calls `mod:package_status` over every list, about 934 names with the new data (915 before). Each call allocates DMF's argument-check vararg table.
  - Measured headless with the mod's own asset and query modules (LuaJIT `-joff`, 2,000 runs, dev PC; 749 → 767):

    | Query | Before | After |
    |---|---|---|
    | `""` | 12.5 µs | 13.5 µs |
    | `dauntless` | 88.5 µs | 92.5 µs |
    | `tag` | 181.5 µs | 177.0 µs |
    | `in:icons/weapons/hud/ melta` | 60.5 µs | 63.0 µs |
    | `file:dauntless_archetype.lua` | 76.0 µs | 80.0 µs |

  - The headless model has 0 duplicate IDs, and IDs still equal sorted positions.
  - [RT] In-game frame time was not measured.
- **Next step:** none required. The pending-open polling could be throttled (optional, F3 scope).

### IB114-18: The 35 unloaded paths are not in the game files
- **Type:** information. Confirms IB114-05 and the 26 paths 1.13.4 never shipped.
- **Severity:** Info.
- **Evidence [BND]:**
  - `limn --dump-hashes` over all 16,372 bundles gives 316,197 (type, name) pairs. The 2 patch bundles hold 1 resource each. None of the 35 names exists as any resource type. Control: the other 732 indexed paths are all present as materials.
  - limn's own dictionary extraction (`--dict`, filter `material`) extracted 0 of the 35 and 4 of 4 control materials.
  - None of the 8,587 package resources with known names lists any of the 35. About 26,000 variant names (suffixes, swapped folders, placeholder words) matched only siblings that already exist.
  - Same-named textures ship only for the 7 class badges (`content/ui/textures/icons/class_badges/*_01`) and for `content/ui/textures/icons/items/default`, a "Missing Icon" texture that no material uses.
- **Why the game still names them [SRC]:** both 1.13.4 and 1.14.0 unless stated. One agent traced each group and a second agent re-checked every citation; the table includes the verifiers' corrections. Paths are relative to `content/ui/materials/icons/`.

  | Paths | Status | What the game draws instead |
  |---|---|---|
  | `abilities/frames/{background, background_progress, inner_line_thick_progress, inner_line_thin, outer_line_progress}`, `buffs/frames/direction_arrows` | Dead. Only `hud_element_player_ability_horizontal_definitions.lua` names them, and nothing loads it: every `definition_path` names the vertical file (`hud_element_player_ability_handler_settings.lua:14,28`). | `talents/hud/combat_container`, `talents/hud/combat_frame_inner`, `effects/hud/combat_talent_glow` |
  | `abilities/combat/default` | Dead. An `icon =` key that no code reads. 1.14.0 keeps it only at `dauntless_abilities.lua:12`; 1.13.4 had 38. | The ability's `hud_icon` texture inside `talents/hud/combat_container` |
  | `abilities/ultimate/default`, `abilities/throwables/default` | Unreferenced in 1.14.0. In 1.13.4 they were the same unread key. `throwables/default` was also a tactical-overlay fallback that legal builds probably never reached [HYP]. | The grenade items' `hud_icon`s (`throwables/hud/*`); `weapons/hud/debug_secondary` when an item has none (`hud_element_player_weapon.lua:79`) |
  | `class_badges/{adamant,broker,cryptic,ogryn,psyker,veteran,zealot}_01` | Unreferenced in 1.14.0 | `class_badges/container` with `material_values.badge` set to the texture (`main_menu_view.lua:1094`) |
  | `items/attachments/{defensive,tactical,utility}/empty`, `items/gears/{arms,head,legs}/empty`, `items/weapons/melee/empty` | Dead. `default_icon` fields in the `inventory_background_view.lua` layouts that no code reads. | `generic/aquila` in the empty slot (`item_pass_templates.lua:904, 2027, 5004`). The melee slot draws no placeholder. |
  | `items/default` | Dead. An unused local (`inventory_view_content_blueprints.lua:310`). | None. The shipped material `items/empty` is the closest match (IB114-19). |
  | `item_types/{boons,emotes}` | Dead. `UiSettings.texture_by_store_category` is read only by `VendorViewBase._generate_menu_tabs` (`vendor_view_base.lua:406`), and both category vendors override that method (`credits_vendor_view.lua:298-302`, `credits_goods_vendor_view.lua:45-49`). | `categories/{melee,ranged,devices}` |
  | `weapons/flat/{grenade,knife,rifle}` | Dead. `default_icon` in `hud_element_player_weapon_handler_settings.lua:68-90` (1.14.0), never read. | The item's `hud_icon`, else `weapons/hud/debug_primary` / `debug_secondary` |
  | `weapons/hud/autogun_01` | Unreferenced since 1.13.0 | `weapons/hud/debug_secondary` |
  | `weapons/hud/combat_blade_01` | **Live fallback.** `mastery_service.lua:83,161,172` and `mastery.lua:485`, unchanged since 1.13.0. Used when a mark item has no `hud_icon` or is missing from the cached master items. | The mark item's `hud_icon`. In 1.13.0 Fatshark moved every other site to `weapons/hud/debug_primary` but kept this one when the code moved to `mastery_service.lua`. |
  | `currencies/stolen_rations/rations_live_event_{small,medium}` | Dead. `LiveEventManager.get_event_wallet_settings` (`live_event_manager.lua:829-832`) has no callers. | `hud/interactions/icons/default` on the pickup prompt |
  | `mission_type/default` | Dead. The prologue step tracker never draws its icon, and the prologue level resources raise no step-tracker event [BND]. | `objectives/main` in the objective feed |
  | `appearances/roman_numerals/roman_one` | Dead. No layout uses the `trait_background` crafting blueprint. | None. The textures `appearances/roman_numerals/1`…`50` exist. |

  Totals: 24 dead, 10 unreferenced, 1 live fallback.
- **Reasoning:**
  - No package load can make these paths render, so NOT AVAILABLE stays the correct state.
  - `combat_blade_01` is a stale fallback in the game's own code. A mastery mark without an icon would draw nothing [HYP: not observed].
  - Minor: the `IconSources` entry for `mission_type/default` gives a 400×50 size, which is the description text. The icon draws at 50×50.
- **Next step:** none for Icon Browser. Radar can replace `abilities/throwables/default` with the item icons above (§6).

### IB114-19: 75 shipped icon materials are missing from the index
- **Type:** coverage gap, pre-existing; not caused by 1.14.0.
- **Severity:** Low.
- **Evidence [BND]:**
  - The generator indexes only paths written as string literals in scripts or in the items export. The UI packages list 750 materials whose names appear in neither.
  - Combining known `content/ui` folders with known file names and talent and Havoc name patterns named 89 of them. limn extracted all 89 by name. A verifier added a 90th, `buffs/frames/outer_line`.
  - 75 of them fall under the indexed prefixes, all in `content/ui/materials/icons/`:
    - `circumstances/havoc_pj/havoc_mutator_{ember, encroaching_garden, fading_light_1, fading_light_2, final_toll, heinous_rituals, moebian21st, nurgle, parasite, rampaging_enemies, skin, stimmed_minions}` (12)
    - Old per-class talent icons `talents/<class>_<n>/<class>_<n>_{base_1, base_2, base_3, base_4, combat}` for `ogryn_1`, `ogryn_2`, `psyker_1`–`3`, `veteran_2`, `veteran_3` and `zealot_1`–`3` (50)
    - `items/empty`, `portraits/default`, `traits/default`, `traits/frames/{locked,unlocked}`, `talents/menu/frame_active`, `item_types/{insignia,title}`, `generic/credits`, `player_states/ammo`, `appearances/{container,background_selected}`, `buffs/frames/outer_line` (13)
  - Each ships in a package Icon Browser already loads, so all 75 should render once indexed [HYP: not checked in game].
  - 15 more found names lie outside the indexed prefixes (e.g. `frames/talents/nodes/*`, `nameplates/portrait_frames/*`).
  - 660 of the 750 still have no name. The pattern search missed `veteran_1`, so more talent folders likely exist.
- **Next step:** F7. The 75 are now indexed in the working tree (842 paths). In game, all 75 load with the existing package set and draw [RT][USR].

---

## 5. Regression test matrix

**Setup**
- Windows; Darktide 1.14.0-b837429 with the owner's full mod list (DMF, LuaExec and about 70 mods).
- The owner launched the game and drove the UI. Probes ran through `dt-cli exec --stdin`.
- "Regenerated data" means the working-tree `IconIndex.lua` and `IconSources.lua`, swapped into the running mod in memory:
  - set `mod._icon_paths` and `mod._icon_sources`
  - rebuild `mod._assets` with the mod's own `Assets.build`
  - no installed file was changed
- The probe scripts and raw outputs were kept in the session's temporary folder. The key outputs are quoted here.

| ID | Test | Steps | Expected | Result | Evidence |
|---|---|---|---|---|---|
| T01 | Mod loads on 1.14.0 | Start the game; read the console log | Init line, no Icon Browser errors | **Passed** | `00:58:36.271 Init DMF mod 'IconBrowser' [… version: '2.1.0' …]`; no errors |
| T02 | Package availability (2.1.0 lists) | `can_get_resource("package")` and `mod:package_status` for 130 names | Every requested package available and loaded | **Passed** | `available_loaded=124 loading=0 unavailable=1` (the unavailable one is `packages/ui/dlc/dauntless`, a candidate the mod doesn't request) |
| T03 | Unloaded materials, main menu | `can_get_resource("material")` over the 767 regenerated paths plus 3 frame containers | Only unshipped or orphaned paths unloaded | **Passed** | `checked=770 loaded=735 not_loaded=35`: 26 known unshipped plus 9 orphans; every new path loaded |
| T04 | Detection semantics | Load and release the saints_grudge view package under a private reference | false / true / false | **Passed** | IB114-09 |
| T05 | 2.1.0 view on 1.14.0 | Owner opens F8 in the main menu | No errors | **Passed** (log evidence only) | No Icon Browser errors while `view_active=true` |
| T06 | Regenerated count | Swap, then F8 | Header shows 767 | **Passed** [USR] | `icon_paths=767 assets_count=767` |
| T07 | New class icons render | Search `dauntless` | 4 class icons plus `category_dauntless` draw | **Passed** [USR] | — |
| T08 | New weapon icon renders | Search `meltagun` | HUD icon draws | **Passed** [USR] | — |
| T09 | Tag family | Filter `in:hud/tagging/` | 3 icons, category HUD | **Passed** [USR] | — |
| T10 | Missing or invalid materials | Search `class_badges` | 7 old badges NOT AVAILABLE; container draws | **Passed** [USR] | — |
| T11 | Copy and export | Select `classes/dauntless`; Ctrl+C, Copy Lua string, Copy Sources, Copy UI Snippet | Notifications; sources cite `dauntless_archetype.lua:17` | **Passed** [USR] | Log: `Copied #234 content/ui/materials/icons/classes/dauntless`, `Copied Lua string of #234 …`, `Copied source references of #234 …` (the snippet copy was reported OK; no log line captured for it) |
| T12 | Multi-select and list view | Ctrl+A; toggle grid/list | Works | **Passed** [USR] | — |
| T13 | Category coverage | Category menu | Classes 83, Weapons 228, HUD 72 | **Passed** [USR] | The headless model gives the same counts |
| T14 | Layout settings | Window Size 80%, density large, reopen, revert | Adapts, no errors | **Passed** [USR] | — |
| T15 | Hub | Enter the Mourningstar; F8; search `dauntless`; probes | Same rendering and same unloaded set | **Passed** [USR][RT] | `game_state=hub`; `735/35`, identical to the main menu; `GLOBAL_RESOURCES.loaded=true` |
| T16 | Mod reload | Ctrl+Shift+R in the hub; F8; search; select | View reflects the reloaded mod | **Failed** (pre-existing, IB114-10) | View still on the pre-reload object (767 vs live 749); 347 force-unload warnings |
| T17 | Names of new paths | Inspect the resolved names in the view's model | Localized where the game names them | **Passed with gaps** | IB114-01, IB114-04, IB114-13 |
| T18 | Generator determinism and integrity | Dry run into a scratch copy, then into the repo | Identical output; sorted; no duplicates; no dropped paths | **Passed** | `Index: 767 paths (749 before, 18 new)`; `cmp` identical; 0 duplicates; 0 dropped; 0 item rows lost |
| T19 | Larger set performance | Headless `Query.run` timing | Linear, small growth | **Passed** | IB114-17 |
| T20 | Game UI scale setting (Options → Interface) | Change UI scale, reopen F8 | Layout adapts | **Not run** | Only the mod's own window settings were tested (T14) |
| T21 | Render-failure path (pcall draw error) | Force a draw error | One echo; widget hidden; asset copyable | **Not run** (not triggerable without code change) | `render_failures=0` throughout |
| T22 | Mission with a Dauntless teammate | Radar, NumericUI and Healthbars icons in a mission | — | **Not run** | Needs a mission and a Dauntless player |
| T23 | DLC-owning account | Repeat T03 and T15 with the DLC owned | Same as T03 | **Not run** | This account's probe did not report the DLC unlocked |
| T24 | Deployed 2.1.1 files | Install the regenerated files, cold start, T06-T15 | Same as in-memory | **Not run** | Only the in-memory swap was exercised; file loading via `mod:io_dofile` is untested in game, though both files parse in LuaJIT |
| T25 | In-game performance | Frame time and GC while an open is pending; cold open time | No visible hitch | **Not run** | — |

**Vanilla vs mod:** the `[ItemPackage] Unable to find item fa39e85e-…` errors are vanilla or backend; they appear before any Icon Browser action. The renderer stall warnings during loading are vanilla.

### Manual reproduction steps (for the Not run rows and a re-check)

1. Install the regenerated `IconIndex.lua` and `IconSources.lua`, then cold-start the game.
2. In the main menu, run:

   ```lua
   local m = get_mod("IconBrowser")
   return #m._icon_paths  -- expect 767
   ```

3. After the first F8, run `/icon_browser_unloaded` and paste the clipboard. Expect exactly 35 lines: the 26 unshipped icons, the 7 `class_badges/*_01`, `abilities/throwables/default` and `abilities/ultimate/default`.
4. Repeat T07-T15.
5. For T16, edit nothing, press Ctrl+Shift+R, then run:

   ```lua
   for i = 1, 60 do
       local n, v = debug.getupvalue(CLASSES.IconBrowserView.init, i)
       if n == "mod" then return v == get_mod("IconBrowser") end
   end
   ```

   It returns `false` on 2.1.0 / 2.1.1 (IB114-10).
6. For T22, start a mission with a Dauntless player. Check Radar's teammate icon, Radar's grenadier marker, NumericUI's blitz icon, and Healthbars' damage-over-time display on enemies hit by holy effects.

---

## 6. Follow-ups

No issues were opened. These are proposals.

**F1: Release 2.1.1 with the Darktide 1.14.0 icon data**
- Scope: commit the generator prefix, the regenerated data and the README line. Bump `info.json` to 2.1.1. Update the Nexus description (749 → 767; snapshot 1.14.0 / items 143251).
- Acceptance criteria:
  - A cold start shows 767 assets.
  - The 18 new paths render in the main menu and the hub.
  - `/icon_browser_unloaded` lists exactly the 35 paths in §5.
  - No new log errors.

**F2: Refresh the view module on DMF reload**
- Authoritative state: `get_mod("IconBrowser")`.
- Lifecycle: clear `package.loaded[VIEW_MODULE]` and `package.loaded[ALT_VIEW_MODULE]`, and always reinstall the preload in `_register_view_module_preload` (`IconBrowser.lua:331-353`). Closing a stale open view first is the main ordering risk.
- Acceptance criteria:
  - After Ctrl+Shift+R the `debug.getupvalue` check in §5 returns `true`.
  - Editing `IconIndex.lua` and reloading changes the count shown.
  - No errors on the first open after a reload.

**F3: Release Icon Browser's packages on unload**
- Lifecycle: `mod.on_unload` releases every package `load_package` requested.
- Optionally, stop polling 934 package names every frame while an open is pending, e.g. track only the outstanding ones.
- Acceptance criteria:
  - No `Force-unloading package` warnings for IconBrowser on reload or exit.
  - The browser still opens after a reload.
  - No new allocations every frame while an open is pending.

**F4: Drop `archetype_badge` from the material name sources (optional)**
- Scope: `IconBrowser_assets.lua:553-559`.
- Acceptance criteria: no behaviour change for indexed paths. The badge names stay as filenames, which is documented.

**F5: Preview texture-only icons through their container materials (enhancement; needs a design decision)**
- Authoritative data: `content/ui/textures/icons/` literals from the generator scan, mapped to the game's container per family (table in IB114-06).
- Lifecycle: texture packages. Talents ship in `talents_package_path` packages, e.g. `packages/ui/views/talent_builder_view/dauntless` (available [RT]), which `TalentsService.load_icons_for_profile` loads.
- Settings: possibly an "Include textures" filter.
- Unresolved:
  - texture-to-package mapping for buffs and penances
  - what "Copy" produces (a texture path vs a container material snippet with `material_values`)
  - index size (about 2,400 textures)
- Acceptance criteria:
  - `dauntless_keystone_spell_slinger` previews correctly.
  - Copy gives a working container snippet.
  - Material-only behaviour is unchanged when the filter is off.

**F6: Make the master-items export requirement explicit**
- Scope: README "Regenerating the icon data". Optionally, make the generator warn or refuse when `--master-items` is missing and the previous `IconSources` has items.
- Acceptance criteria: regenerating without an export cannot silently drop item entries.

**F7: Index shipped icon materials that no script names (IB114-19)**
- Authoritative data: the material dependencies of the UI packages in the installed bundles, read with limn's `package` output, not script literals. Names come from a dictionary: the script and items literals, plus pattern candidates or qasikfwn's Darktide dictionary from Bitsquid Blender Tools (not downloaded yet).
- **Done in the working tree (not committed):**
  - `tools/bundle_icon_paths.txt` lists the 75 paths, each with one package that ships it, preferring one Icon Browser already loads.
  - The generator reads the list by default (`--bundle-paths` reads another). It adds the paths to the index and their packages to the top-level package list only; the per-material `packages` stay script-derived.
  - It fails on any line that isn't `<path><TAB><package>` (no spaces, extensions or inline comments) or that falls outside the indexed families.
  - It notes a listed path that the scripts now name, and warns when the default list is missing.
  - An independent review covered the generator and the list. On the 75 entries: every path is a material, each listed package ships its path (checked on the updated `1.14.0-b839638` bundles too), no script names any of them, and 72 are standard icon materials. `appearances/{container,background_selected}` are selection and container chrome; they were kept, like other indexed chrome.
  - Regenerated: `Index: 842 paths (767 before, 75 new)`. `IconSources.lua` changes only by its header and one package, `team_player_panel`, the only shipper of `player_states/ammo`. It was already in `ICON_BROWSER_PACKAGES`.
  - A second run changes nothing.
  - These runs scanned the source checkout after it moved to `local/1.14.1-12-08-26` (12:48). 1.14.1 changes no `content/ui/materials/` line, and the output is byte-identical to the 1.14.0 data apart from the 75 additions, so the 1.14.0 label still fits.
  - Headless model: 842 assets, no duplicate IDs. New categories: talents +54, missions +12, classes +3, inventory +3, buffs +1, hud +1, other +1. Names fall back to filenames, e.g. "Havoc Pj Havoc Mutator Ember".
  - Queries are about 5% slower (`""` 13.0 → 15.0 µs, `talents` 175 → 184 µs).
- Not done: limn stays a one-off tool, not a generator dependency, and the 75 have no `IconSources` entry, so their inspector shows no references.
- Acceptance criteria. In-game runs used the hub, game `1.14.0-b839638` (content revision 143456, the 1.14.1 hotfix), installed Icon Browser 2.1.1, and the 842-path data swapped in memory:
  - The 75 paths render with Icon Browser's existing package set. **Passed** [RT][USR].
    - `can_get_resource("material")` over the 842 paths, with 2.1.1's packages loaded and nothing else requested: `checked=842 loaded=807 not_loaded=35 bundle_list=75 bundle_loaded=75`.
    - After the swap: `icon_paths=842 assets_count=842 render_failures=0`.
    - The owner saw every new icon draw: the 842 count, the Havoc mutators, the old talents, the single icons, and the 2 appearance frames. A `havoc_mutator` search finds 26: 13 `circumstances/havoc` plus 13 `havoc_pj`, 12 of them new.
    - The console log has no Icon Browser line.
  - The unloaded list is still exactly the 35 paths of IB114-18. **Passed** [RT]: the probe's not-loaded set equals the 35 (`diff` empty).
  - Regenerating without limn still works. **Passed.**
  - Not run: a cold start with the data deployed as files (same gap as T24).

**Coordination with related mods**
- **Radar** (the owner's repo `darktide-mods-radar`): "Add the Dauntless class icon and replace the removed grenade placeholder."
  - Acceptance criteria: `PLAYER_CLASS_ICONS.dauntless = "content/ui/materials/icons/classes/dauntless"`; the grenadier marker uses a loadable material; verified in a mission (T22).
- **Perfect Keystones** (the owner's repo): "Add the three Dauntless keystones."
  - Acceptance criteria: the registry lists `dauntless` with `dauntless_keystone_spell_slinger`, `dauntless_keystone_radiance` and `dauntless_keystone_auto_chastise`; localization uses `loc_class_dauntless_name`.
- **Healthbars** (third party): report the holy damage-over-time only after a mission test confirms it is missing.
- **Order:** F1 first, so Icon Browser can show the paths the other mods need.

**Verified shortlist for other mods** (all [SRC] at 1.14.0; "loads" = loaded in the main menu and hub with Icon Browser's package set [RT])

| Path | Kind | Where | Indexed (2.1.1) | Loads | For |
|---|---|---|---|---|---|
| `content/ui/materials/icons/classes/dauntless` | material | `dauntless_archetype.lua:17` | yes | yes | Radar (needed) |
| `content/ui/materials/icons/classes/large/dauntless` | material | `:14` | yes | yes | class visuals |
| `content/ui/materials/icons/classes/dauntless_terminal`, `_terminal_shadow` | material | `:18-19` | yes | yes | class visuals |
| `content/ui/materials/icons/achievements/categories/category_dauntless` | material | `penance_overview_view_settings.lua:168` | yes | yes | alternative class glyph |
| `content/ui/materials/icons/throwables/hud/small/party_grenade` | material | `grenades/holy_grenade.lua:18` | yes | yes | Radar grenade replacement; NumericUI |
| `content/ui/materials/icons/throwables/hud/holy_grenade` | material | item `grenade_holy` (export 143251) | yes | yes | NumericUI blitz |
| `content/ui/materials/hud/interactions/icons/grenade` | material | `interaction_templates.lua:89` | yes | yes | Radar alternative |
| `content/ui/materials/hud/tagging/tag_enemy`, `tag_enemy_debuff`, `tag_enemy_mastiff` | material | IB114-03 | yes | yes | Radar (optional vanilla parity) |
| `content/ui/materials/icons/weapons/hud/meltagun_p1_m1` and the 7 other new weapons | material | export 143251 | yes | yes | killfeed or weapon displays |
| `content/ui/materials/icons/buffs/hud/buff_container_with_background` | material | `hud_element_player_buffs_definitions.lua:133` | yes | yes | container for buff textures (Healthbars, hypothetical) |
| `content/ui/textures/icons/talents/dauntless/dauntless_keystone_{spell_slinger,radiance_base,auto_chastise}` | texture | `dauntless_talents.lua:1101/1294/1948` | no (textures) | not previewable | Perfect Keystones (reference only) |
| `content/ui/textures/icons/buffs/hud/dauntless/dauntless_passive_ranged_holy_debuff` | texture | `dauntless_buff_templates.lua:5654` | no | not previewable | Healthbars (hypothetical) |
| `content/ui/materials/icons/abilities/throwables/default` | material | no 1.14.0 reference | yes (orphan) | **no** | replace in Radar |

---

## 7. Blockers and uncertainty

| Item | Status | What would resolve it |
|---|---|---|
| Mission behaviour of related mods with a Dauntless teammate (T22) | Not run | One mission with a Dauntless player and the 4 mods enabled |
| Radar's grenade placeholder under Radar's own packages | Measured only with Icon Browser's package set | `can_get_resource("material", …/abilities/throwables/default)` with Radar loaded and Icon Browser disabled |
| DLC ownership | This account's probe did not report `dauntless` unlocked. The output was `ERR false`, a probe formatting ambiguity between a `false` return and an error. `packages/ui/dlc/dauntless` reports unavailable. | Repeat T03 and T15 on an account that owns the DLC. The class icons load without it, so no impact on the index is expected. |
| Deployed-file test of the regenerated data (T24) | Not run; only the in-memory swap was tested | Install 2.1.1 locally and cold-start |
| Game UI-scale setting, render-failure path, in-game performance (T20, T21, T25) | Not run | Steps in §5 |
| Bundle-level existence of the 26 + 9 unloaded materials | **Resolved** with limn: none of the 35 exists in any bundle (IB114-18) | — |
| Names of 660 UI-package materials | Unknown; the pattern search covered 90 of 750 (IB114-19) | A full Darktide name dictionary (qasikfwn's, Bitsquid Blender Tools) |
| In-game rendering of the 75 bundle-list paths (F7) | **Resolved**: 807 of 842 load, all 75 new paths among them; the owner saw them draw (in-memory swap, hub) | A deployed-file cold start, as for T24 |
| Installed DMF version | Unresolved: `get_mod("DMF").version` is nil, and the Vortex label reads `23-10-04`. DMF's features work at runtime (io_dofile, package manager, settings tabs), so it meets Icon Browser's needs in practice. | The DMF release notes or a version string |
| Patch notes | The post was edited after release (version 8); player replies (hearsay) are excluded except where source confirmed them (spewers icon) | Re-read before release notes |
| Handoff commit `88536262a` | No longer on a branch; its scripts tree equals `293af811c` | — |
| Faith, Act and Sanctification UI | Source-confirmed as identifiers and textures only; no Faith HUD material is indexed (non-indexed `effects/hud/resource_bar/*`) | Decide on F5 or on another indexed family if wanted |
