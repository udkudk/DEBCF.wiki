# Table of Contents

<!-- toc -->

- [1. Developer Code Conventions: DEBCF Mod Project](#1-developer-code-conventions-debcf-mod-project)
  * [1.1. 📌 Global Prefix Rule](#11-%F0%9F%93%8C-global-prefix-rule)
    + [1.1.1. Core Rules](#111-core-rules)
  * [1.2. ⚖️ MANDATORY DEVELOPMENT CORE RULES](#12-%E2%9A%96%EF%B8%8F-mandatory-development-core-rules)
  * [1.3. 💡 BEST PRACTICE NAMING SCHEME RECOMMENDATIONS](#13-%F0%9F%92%A1-best-practice-naming-scheme-recommendations)
  * [1.4. ⚠️ CRITICAL ENGINE LIMITATIONS & DESIGN WARNINGS](#14-%E2%9A%A0%EF%B8%8F-critical-engine-limitations--design-warnings)
  * [1.5. 🐧 CRITICAL CROSS-PLATFORM COMPATIBILITY RULES](#15-%F0%9F%90%A7-critical-cross-platform-compatibility-rules)
  * [1.6. 🗂️ Component Matrix: Logic Foundations](#16-%F0%9F%97%82%EF%B8%8F-component-matrix-logic-foundations)
  * [1.7. 🗂️ Component Matrix: Technical Foundations](#17-%F0%9F%97%82%EF%B8%8F-component-matrix-technical-foundations)
  * [1.8. 🗂️ Component Matrix: Structural Databases](#18-%F0%9F%97%82%EF%B8%8F-component-matrix-structural-databases)
  * [1.9. 🗂️ Component Matrix: Gameplay Progression & Unlock Frameworks](#19-%F0%9F%97%82%EF%B8%8F-component-matrix-gameplay-progression--unlock-frameworks)
  * [1.10. 🗂️ Component Matrix: Exploration & Warfare Operations](#110-%F0%9F%97%82%EF%B8%8F-component-matrix-exploration--warfare-operations)
  * [1.11. 🗂️ Context Matrix: Execution Scopes](#111-%F0%9F%97%82%EF%B8%8F-context-matrix-execution-scopes)
  * [1.12. 🔄 UNDERSTANDING ENGINE OVERRIDING MECHANISMS](#112-%F0%9F%94%84-understanding-engine-overriding-mechanisms)
    + [1.12.1. 📊 Directory Loading Rules Table](#1121-%F0%9F%93%8A-directory-loading-rules-table)
  * [1.13. 🔄 IMPORTANT: MOD LOAD ORDER FILENAME STRATEGIES](#113-%F0%9F%94%84-important-mod-load-order-filename-strategies)
    + [1.13.1. 📁 Load Priority Filename Blueprints](#1131-%F0%9F%93%81-load-priority-filename-blueprints)
  * [1.14. 💡 Comprehensive Blueprint Examples Across Mod Layers](#114-%F0%9F%92%A1-comprehensive-blueprint-examples-across-mod-layers)
    + [1.14.1. Technical Framework & Explorations](#1141-technical-framework--explorations)
    + [1.14.2. Economy, Unlocks, & Politics](#1142-economy-unlocks--politics)

<!-- tocstop -->

<!--Horizontal Line-->
---
This Wiki page was last updated for $$\textcolor{aqua}{Stellaris}$$ version `v4.4.*`
<!--Horizontal Line-->
---

The DEBCF uses the same File Name scheme everywhere.

It however has 2 different Object Name schemes:
* a very easy to understand Name Scheme that's designed for use by other Mods that uses this Framework's features
* a more complex and longer Name Scheme to enable the Framework Developers to understand the Object Type, Usage Scopes and Purpose with a glance

The DEBCF uses a mix of `Scripted Effects`/`Triggers` -that uses the 1st Naming Scheme- etc to prevent the Other Mod's developers from interfacing with this Second type of Objects directly.

TODO

# 1. Developer Code Conventions: DEBCF Mod Project

Welcome to the centralized naming database layout for the **DEBCF** Mod Project. 
To guarantee modular stability, maximize human readability during cross-team debugging, 
and fully eliminate mod compatibility file-overwrite conflicts, follow this structure.

## 1.1. 📌 Global Prefix Rule
Every script filename, dynamic variable pointer, custom user interface element, and localized text key 
MUST adhere to this precise layout:

`DEBCF_<OBJECT_TYPE>_<USAGE_SCOPE>_<detailed_purpose>`

### 1.1.1. Core Rules
1. **Case Contrast Requirement:** Structural metadata keys (`DEBCF`, `OBJECT_TYPE`, `USAGE_SCOPE`) 
   MUST stay strictly UPPERCASE. The trailing `detailed_purpose` custom logic string MUST be lowercase.
2. **No Segment Chaining Underscores:** Do not use internal underscores inside tags (use `GLOBALVAR`, not `GLOBAL_VAR`). 
   Underscores are reserved strictly to separate the main modular segments.

## 1.2. ⚖️ MANDATORY DEVELOPMENT CORE RULES

To ensure flawless runtime execution, every developer on the **DEBCF** project 
must adhere to these engine stability laws:

1. **Namespace Declarations:** Every file inside the `events/` folder MUST establish a clean 
   all-uppercase namespace header matching your event prefix (e.g., `namespace = DEBCF_EVENT_COUNTRY`).
2. **Dynamic Cleanup:** Any `TEMPTARGET` or runtime `VARIABLE` initialized inside an event block 
   MUST be systematically cleared out or set to `0` once execution leaves that scope block.
3. **No Raw Vanilla Overwrites:** Never touch vanilla mod assets directly. Use object merging or 
   explicit load order file injections to safely introduce custom changes.
4. **Trigger Validation:** Every custom `EFFECT` script that manipulates economy values or moves fleets 
   MUST be wrapped in an explicit `TRIGGER` validation block to prevent sudden crash-to-desktop errors.

## 1.3. 💡 BEST PRACTICE NAMING SCHEME RECOMMENDATIONS

> [!NOTE]
> **THE TRAILING ACTION ANCHOR**
> Always place your core action verb at the absolute end of your lowercase `<detailed_purpose>` 
> string (e.g., `_spawn_check`, `_cooldown_reset`). This ensures that when your text editor 
> organizes assets alphabetically, all identical functional tasks are grouped together naturally.

> [!IMPORTANT]
> **CONTEXT NOUN ANCHORING**
> For massive mods, structure your purpose string by moving from general category down to specific 
> mechanics. This creates self-sorting hierarchies inside your scripts.
> * **Excellent Structure:** `DEBCF_EVENT_COUNTRY_crisis_nanite_rebellion`
> * **Poor Structure:** `DEBCF_EVENT_COUNTRY_nanite_rebellion_crisis`

> [!TIP]
> **THE SINGLE-UNDERSCORE STANDARD**
> Sticking to single underscores ensures clean parsing by third-party syntax tools like CWTools 
> and keeps your code visually uncluttered, maximizing your total character budget headroom.

## 1.4. ⚠️ CRITICAL ENGINE LIMITATIONS & DESIGN WARNINGS

> [!WARNING]
> **THE 64-CHARACTER MEMORY TRUNCATION CLIFF**
> Stellaris hardcaps dynamic string data registers at 64 characters max. While the file loader reads 
> filenames up to 256 characters, internal runtime engines handling `GLOBALFLAG`, `SCOPEFLAG`, 
> `VARIABLE`, and `GLOBALTARGET` silently truncate anything past 64 characters in save files.
> Keep your lowercase `<detailed_purpose>` under 20 characters to guarantee save stability!
> *Note: On GitHub, this Warning block is Brown; look below for severe errors.*

> [!CAUTION]
> **CRITICAL DATA CORRUPTION HAZARD (RED HIGH-PRIORITY)**
> Exceeding character budgets or failing to use clean single-underscore separators breaks database index tracking. 
> This triggers permanent save game corruption, game engine logic loops, and immediate user CTD (Crash-To-Desktop). 
> Treat this limitation as an absolute structural ceiling across all project files.

> [!NOTE]
> **ALPHABETICAL IDE GROUPING STRATEGY**
> Structure your lowercase `<detailed_purpose>` string starting with a noun, moving toward a specific verb. 
> * **Good Structure:** `DEBCF_EVENT_COUNTRY_fleet_spawn`
> * **Bad Structure:** `DEBCF_EVENT_COUNTRY_spawn_a_fleet`

## 1.5. 🐧 CRITICAL CROSS-PLATFORM COMPATIBILITY RULES

Because many players use Linux or Steam Deck (SteamOS), your code must adhere to strict filesystem constraints. 
Windows is case-insensitive, while Linux is aggressively case-sensitive.

> [!CAUTION]
> **CROSS-PLATFORM FILE PATH MUTATION (RED HIGH-PRIORITY)**
> All physical modded files on disk MUST retain standard uppercase structures for tags but strict **lowercase extensions**. 
> * **Valid File Path:** `DEBCF_EVENT_COUNTRY_crisis_loop.txt`
> * **Broken Linux Path:** `DEBCF_EVENT_COUNTRY_crisis_loop.TXT` (Will crash Linux clients instantly)
> Any cross-reference inside scripts to `.dds` art textures or `.txt` paths must mirror the directory casing with 100% precision.

> [!WARNING]
> **LOCALISATION FILE ENCODING ENFORCEMENT**
> All `.yml` localisation files MUST be explicitly saved in **UTF-8 with BOM** (Byte Order Mark) formatting. 
> Vanilla parsing compilation on Linux treats raw UTF-8 files as unreadable garbage, causing layout strings to break 
> and display raw code anchors to the player. Enforce UTF-8 with BOM inside your text editor.

## 1.6. 🗂️ Component Matrix: Logic Foundations

Use these UPPERCASE identifiers inside the `<OBJECT_TYPE>` slot when declaring baseline engine rules.

| Acronym Key | Type Meaning | Paradox Engine Directory Target |
| :--- | :--- | :--- |
| `EVENT` | Custom Events Engine | `events/` |
| `ACTION` | Custom On Actions Hooks | `common/on_actions/` |
| `INLINE` | Inline Script Includes | `common/inline_scripts/` |
| `EFFECT` | Scripted Macro Effects | `common/scripted_effects/` |
| `TRIGGER` | Scripted Macro Triggers | `common/scripted_triggers/` |
| `GUI` | Custom Event UI Layouts | `interface/` |
| `BUTTON` | Clickable UI Button Assets | `interface/` (Buttons / Layouts) |
| `ERROR` | Diagnostic Engine Errors | Called via 'log_error' effect |
| `LOCALISATION`| General Localisation Strings | `localisation/` |
| `SCRIPTEDLOC` | Dynamic Script Localisation | `common/scripted_localisation/` |

## 1.7. 🗂️ Component Matrix: Technical Foundations

Use these UPPERCASE identifiers inside the `<OBJECT_TYPE>` slot when declaring art assets or runtime data blocks.

| Acronym Key | Type Meaning | Paradox Engine Directory Target |
| :--- | :--- | :--- |
| `GFX` | Sprite & Interface Art Assets| `interface/` (.gfx definitions) |
| `SOUND` | Sound Effects & Music Hooks | `sound/` (.sfx / asset blocks) |
| `GLOBALVAR` | Scripted Global Variable | `common/scripted_variables/` (@xxx) |
| `LOCALVAR` | Scripted Local Variable | File-bound localized macro string (@xxx) |
| `VARIABLE` | Scope Saved Variable | Dynamic runtime tracking variables |
| `GLOBALFLAG` | Engine Global Flag | Galaxy-wide binary game-state switches |
| `SCOPEFLAG` | Context Scope Flag | Entity-locked binary state switches |
| `GLOBALTARGET`| Global Event Target | Persistent multi-event pointer memory |
| `TEMPTARGET` | Temporary Event Target | Volatile block-isolated pointer memory |
| `EVENTCHAIN` | Event Chain Tracking Blocks | `common/event_chains/` |

## 1.8. 🗂️ Component Matrix: Structural Databases

Use these identifiers for the `<OBJECT_TYPE>` slot when declaring economy infrastructure.

| Acronym Key | Database Target Type | Paradox Directory Reference |
| :--- | :--- | :--- |
| `POLICY` | Empire-Wide Policies | `common/policies/` |
| `BUILDING` | Planetary Infrastructure | `common/buildings/` |
| `JOB` | Pop Job Classes | `common/pop_jobs/` |
| `DISTRICT` | Economy World Districts | `common/districts/` |
| `DEPOSIT` | Planetary Resource Deposits | `common/deposits/` |
| `RESOURCE` | Strategic/Custom Resources | `common/strategic_resources/` |
| `MARKET` | Galactic Market Configuration| `common/galactic_market/` |
| `STARBASE` | Starbase Modules & Buildings| `common/starbase_modules/` |
| `RESOLUTION` | Galactic Community Laws | `common/resolution_categories/` |

## 1.9. 🗂️ Component Matrix: Gameplay Progression & Unlock Frameworks

Use these definitions when introducing progression paths, dynamic mechanics, and empire adjustments.

| Acronym Key | Gameplay Component | Engine Registry Target |
| :--- | :--- | :--- |
| `EDICT` | Empire Decrees & Edicts | `common/edicts/` |
| `DECISION` | Planetary Decisions | `common/decisions/` |
| `SITUATION` | Dynamic Situation Engine | `common/situations/` |
| `TECHNOLOGY` | Research Technologies | `common/technology/` |
| `TRADITION` | Tradition Tree Branches | `common/traditions/` |
| `PERK` | Ascension Perks Tree | `common/ascension_perks/` |
| `CIVIC` | Government Empire Civics | `common/government/civics/` |
| `ORIGIN` | Empire Starting Origins | `common/governments/origins/` |
| `TRAIT` | Leader or Species Traits | `common/traits/` |
| `RELIC` | Collectible Relics / Trophies | `common/relics/` |
| `AGENDA` | Council Agenda Actions | `common/council_agendas/` |

## 1.10. 🗂️ Component Matrix: Exploration & Warfare Operations

Use these definitions when creating planetary anomalies, cosmic storms, ship components, or spy actions.

| Acronym Key | Gameplay Component | Engine Registry Target |
| :--- | :--- | :--- |
| `SPYOPERATION`| Espionage Operations | `common/espionage_operation_types/` |
| `ASTRALRIFT` | Astral Rifts Mechanics | `common/astral_rifts/` |
| `ANOMALY` | Exploration Space Anomalies | `common/anomalies/` |
| `ARCHAEOLOGY` | Planetary Digsites Layers | `common/archaeological_sites/` |
| `WEATHER` | Space Hazards / Cosmic Storms| `common/cosmic_storms/` |
| `COMPONENT` | Ship Core/Utility Modules | `common/component_templates/` |
| `CLOAKING` | Cloaking Module Rules | `common/component_templates/` |
| `MEGABUILD` | Megastructure Construction Block| `common/megastructures/` |
| `COUNCILOR` | Council Member Seats | `common/councilor_positions/` |
| `FACTION` | Internal Pop Political Factions| `common/pop_factions/` |

## 1.11. 🗂️ Context Matrix: Execution Scopes

Use these specific designators inside the `<USAGE_SCOPE>` slot to lock logic targets.

| Acronym Key | Stellaris Engine Context | Scope Target Details |
| :--- | :--- | :--- |
| `NOSCOPE` | Absolute Global Space | Game Engine Root / Multiple Target Blocks |
| `GLOBAL` | Galaxy Map Layer | Galaxy Setup / Star System Initializers |
| `COUNTRY` | Sovereign Empire Focus | Government / Factions / Council |
| `SECTOR` | Sub-Regional Administration | Core & Frontier Sector Layouts |
| `SYSTEM` | Star System Coordinates | Solar Coordinates / Starbases |
| `PLANET` | Celestial Worlds / Habitats | Planetary Surface Layer / Districts |
| `MEGASTRUCTURE`| Megastructures Structures | Dyson Spheres / Ringworld Segments |
| `FLEET` | Combined Flotillas | Organized Fleets / Armadas |
| `SHIP` | Single Vessel Asset | Ship Hulls / Section Slot Math |
| `LEADER` | Appointed Character Entities| Scientists / Admirals / Paragons |
| `SPECIES` | Biological/Synthetic DNA | Species Archetypes / Subspecies |
| `POP` | Working Class Subunits | Pop Jobs / Faction Strata |
| `AGENTS` | Espionage Infiltration Units| Spy Networks / Assets |
| `RIFTSPACE` | Astral Plane Layer Context | Rift Dimensions |

## 1.12. 🔄 UNDERSTANDING ENGINE OVERRIDING MECHANISMS

Stellaris uses highly specific file compilation algorithms. How you override base content 
depends strictly on the **Folder Type**. Understanding these rules prevents broken scripts!

### 1.12.1. 📊 Directory Loading Rules Table

| Overriding Type | Logic Rule Definition | Paradox Folder/File Application |
| :--- | :--- | :--- |
| **FIOS** (First In Only Served) | The file loaded **first** via mod load order wins. Duplicate variables/keys processed later are entirely skipped. | Interface Asset files (`.gfx`), `common/graphical_culture/`, `common/scripted_variables/`, `common/scripted_localisation/`, `music/` |
| **LIOS** (Last In Only Served) | The file loaded **last** via mod load order wins. Duplicate files completely replace earlier versions. | Game Rules (`common/game_rules/`), Scripted Triggers (`common/scripted_triggers/`) |
| **Object Merging** | Individual entries inside distinct files append together. Duplicate specific internal block IDs overwrite using load priority. | `events/`, `common/buildings/`, `common/traits/`, `common/edicts/` |

> [!CAUTION]
> **THE SCRIPTED LOGIC OVERWRITE TRAPS**
> 1. `common/scripted_variables/` and `common/scripted_localisation/` are strictly **FIOS (First In Wins)**! To override values, your mod file name must load alphabetically prior to vanilla (e.g., prefix your file as `!_DEBCF_vars.txt`).
> 2. `localisation/` overrides do not merge via simple file layout grouping. You MUST drop your key edits inside a nested **`localisation/replace/english/`** subfolder architecture to force the engine to switch to a reliable LIOS override logic path.

## 1.13. 🔄 IMPORTANT: MOD LOAD ORDER FILENAME STRATEGIES

Because folder compilation acts strictly on alphabetical order, your physical text 
filenames dictate whether your mechanics apply before or after vanilla assets.

### 1.13.1. 📁 Load Priority Filename Blueprints
* **`!_DEBCF_core_variables.txt`**
  * *Priority:* Absolute First (Wins FIOS directories).
  * *Use Case:* Forcing global macro variables or scripted localisations to lock first.
* **`00_DEBCF_overrides.txt`**
  * *Priority:* Standard High Overrule.
  * *Use Case:* Ensuring custom definitions load cleanly prior to vanilla layout tables.
* **`DEBCF_content_pack.txt`**
  * *Priority:* Standard Native.
  * *Use Case:* Normal assets (Events, Unlocks, Situations) that append without overwriting.
* **`z_DEBCF_extensible_framework.txt`** or **`zz_DEBCF_ui_core.txt`**
  * *Priority:* Dead Last / Submissive Load Order position.
  * *Use Case 1 (Extension Compatibility):* Intentionally letting patch mods, sub-mods, or companion frameworks overwrite your custom elements.
  * *Use Case 2 (Dynamic Interoperability):* Using high-priority mods to populate `GLOBALVAR` flags or register distinct `INLINE` scripts. Lower-priority framework files loaded last can check for these flags at runtime and dynamically adjust layouts, scale interface components, or switch fallback scripting paths depending on the player's active mod list.

## 1.14. 💡 Comprehensive Blueprint Examples Across Mod Layers

### 1.14.1. Technical Framework & Explorations
* `namespace = DEBCF_EVENT_COUNTRY_nanite_collapse`
* `DEBCF_EVENTCHAIN_COUNTRY_synth_rebellion_chain`
* `DEBCF_ANOMALY_SYSTEM_broken_dyson_sphere`
* `DEBCF_WEATHER_GLOBAL_cosmic_hyperflare_storm`
* `spriteType = { name = "DEBCF_GFX_NOSCOPE_crisis_icon" texturefile = "..." }`
* `custom_ui = "DEBCF_GUI_NOSCOPE_market_terminal"`
* `DEBCF_LOCALISATION_NOSCOPE_mod_version_label:0 "v1.4.0 Build"`
* `DEBCF_SCRIPTEDLOC_GLOBAL_get_emperor_pronoun`
* `@DEBCF_GLOBALVAR_GLOBAL_hyperlane_cooldown = 15`

### 1.14.2. Economy, Unlocks, & Politics
* `DEBCF_BUILDING_PLANET_quantum_manufacturing_hub`
* `DEBCF_RESOURCE_GLOBAL_dark_essence`
* `DEBCF_MARKET_GLOBAL_contraband_trade_hub`
* `DEBCF_SITUATION_COUNTRY_android_rebellion`
* `DEBCF_TECHNOLOGY_NOSCOPE_dark_matter_harvesting`
* `DEBCF_CIVIC_COUNTRY_corporate_slavers`
* `DEBCF_ORIGIN_COUNTRY_shattered_homeworld`
* `DEBCF_RELIC_COUNTRY_matrix_core`
* `DEBCF_SPYOPERATION_AGENTS_sabotage_starbase_thrusters`
* `DEBCF_ASTRALRIFT_RIFTSPACE_forgotten_void_nexus`
* `DEBCF_MEGABUILD_GLOBAL_stellar_lifter_stage_one`
* `DEBCF_COMPONENT_SHIP_tachyon_shroud_generator`
* `DEBCF_FACTION_COUNTRY_synthetic_supremacists`
