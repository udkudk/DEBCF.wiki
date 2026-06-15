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
  * [1.7. 🗂️ Component Matrix: Art Assets & Memory Variables](#17-%F0%9F%97%82%EF%B8%8F-component-matrix-art-assets--memory-variables)
  * [1.8. 🗂️ Component Matrix: Structural Databases](#18-%F0%9F%97%82%EF%B8%8F-component-matrix-structural-databases)
  * [1.9. 🗂️ Component Matrix: Fleet & System Rules](#19-%F0%9F%97%82%EF%B8%8F-component-matrix-fleet--system-rules)
  * [1.10. 🗂️ Component Matrix: Unlock Elements & Council Systems](#110-%F0%9F%97%82%EF%B8%8F-component-matrix-unlock-elements--council-systems)
  * [1.11. 🗂️ Component Matrix: Leaders, Exploits, Diplomatic Treaties & Warfare Operations](#111-%F0%9F%97%82%EF%B8%8F-component-matrix-leaders-exploits-diplomatic-treaties--warfare-operations)
  * [1.12. 🗂️ Context Matrix: Execution Scopes (Entity Pointers - 1/2)](#112-%F0%9F%97%82%EF%B8%8F-context-matrix-execution-scopes-entity-pointers---12)
  * [1.13. 🗂️ Context Matrix: Execution Scopes (Systemic Pointers - 2/2)](#113-%F0%9F%97%82%EF%B8%8F-context-matrix-execution-scopes-systemic-pointers---22)
  * [1.14. 🔄 UNDERSTANDING ENGINE OVERRIDING MECHANISMS](#114-%F0%9F%94%84-understanding-engine-overriding-mechanisms)
    + [1.14.1. 📊 Directory Loading Rules Table](#1141-%F0%9F%93%8A-directory-loading-rules-table)
  * [1.15. 🔄 IMPORTANT: MOD LOAD ORDER FILENAME STRATEGIES](#115-%F0%9F%94%84-important-mod-load-order-filename-strategies)
    + [1.15.1. 📁 Load Priority Filename Blueprints](#1151-%F0%9F%93%81-load-priority-filename-blueprints)
  * [1.16. 🗤 ADVANCED LOCALISATION STRATEGY FOR FRAMEWORKS](#116-%F0%9F%97%A4-advanced-localisation-strategy-for-frameworks)
    + [1.16.1. 🗂️ Contextual Suffix Blueprint Blueprint](#1161-%F0%9F%97%82%EF%B8%8F-contextual-suffix-blueprint-blueprint)
  * [1.17. 🔌 DYNAMIC INTEROPERABILITY & MOD DETECTION LOOPS](#117-%F0%9F%94%8C-dynamic-interoperability--mod-detection-loops)
    + [1.17.1. 🗺️ Using Scripted Variables & Inline Scripts for Mod Compatibility](#1171-%F0%9F%97%BA%EF%B8%8F-using-scripted-variables--inline-scripts-for-mod-compatibility)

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
> and keeps your code visually unclaimed, maximizing your total character budget headroom.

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
| `$$\textcolor{aqua}{EVENT}$$` | Custom Events Engine | `events/` |
| `$$\textcolor{aqua}{ACTION}$$` | Custom On Actions Hooks | `common/on_actions/` |
| `$$\textcolor{aqua}{INLINE}$$` | Inline Script Includes | `common/inline_scripts/` |
| `$$\textcolor{aqua}{SCEFFECT}$$` | Scripted Macro Effects | `common/scripted_effects/` |
| `$$\textcolor{aqua}{SCTRIGGER}$$` | Scripted Macro Triggers | `common/scripted_triggers/` |
| `$$\textcolor{aqua}{GUI}$$` | Custom Event UI Layouts | `interface/` |
| `$$\textcolor{aqua}{BUTTON}$$` | Clickable UI Button Assets | `interface/` (Buttons / Layouts) |
| `$$\textcolor{aqua}{ERROR}$$` | Diagnostic Engine Errors | Called via 'log_error' effect |
| `$$\textcolor{aqua}{LOCKEY}$$` | Custom Localisation Keys | `localisation/english/` |
| `$$\textcolor{aqua}{SCRIPTEDLOC}$$` | Dynamic Script Localisation | `common/scripted_localisation/` |

## 1.7. 🗂️ Component Matrix: Art Assets & Memory Variables

Use these UPPERCASE identifiers inside the `<OBJECT_TYPE>` slot when declaring art assets or runtime data blocks.

| Acronym Key | Type Meaning | Paradox Engine Directory Target |
| :--- | :--- | :--- |
| `$$\textcolor{aqua}{GFX}$$` | Interface Art Definition | `interface/` (.gfx asset maps) |
| `$$\textcolor{aqua}{SOUND}$$` | Sound Effects / Music Hooks | `sound/` (.sfx references) |
| `$$\textcolor{aqua}{GLOBALVAR}$$` | Scripted Global Variable Constant| `common/scripted_variables/` (@xxx) |
| `$$\textcolor{aqua}{LOCALVAR}$$` | Scripted Local Variable Macro | File-bound macro string block |
| `$$\textcolor{aqua}{VARIABLE}$$` | Scope Saved Variable | Dynamic runtime tracking variables |
| `$$\textcolor{aqua}{GLOBALFLAG}$$` | Engine Global Flag | Galaxy-wide binary game-state switches |
| `$$\textcolor{aqua}{SCOPEFLAG}$$` | Context Scope Flag | Entity-locked binary state switches |
| `$$\textcolor{aqua}{GLOBALTARGET}$$`| Global Event Target | Persistent multi-event pointer memory |
| `$$\textcolor{aqua}{TEMPTARGET}$$` | Temporary Event Target | Volatile block-isolated pointer memory |
| `$$\textcolor{aqua}{EVENTCHAIN}$$` | Event Chain Tracking Blocks | `common/event_chains/` |

## 1.8. 🗂️ Component Matrix: Structural Databases

Use these identifiers for the `<OBJECT_TYPE>` slot when declaring economy infrastructure.

| Acronym Key | Database Target Type | Paradox Directory Reference |
| :--- | :--- | :--- |
| `$$\textcolor{aqua}{POLICY}$$` | Empire-Wide Legal Policies | `common/policies/` |
| `$$\textcolor{aqua}{BUILDING}$$` | Planetary Infrastructure | `common/buildings/` |
| `$$\textcolor{aqua}{JOB}$$` | Pop Job Classes | `common/pop_jobs/` |
| `$$\textcolor{aqua}{DISTRICT}$$` | Economy World Districts | `common/districts/` |
| `$$\textcolor{aqua}{DEPOSIT}$$` | Planetary Resource Deposits | `common/deposits/` |
| `$$\textcolor{aqua}{RESOURCE}$$` | Strategic Trade Commodities | `common/strategic_resources/` |
| `$$\textcolor{aqua}{MARKET}$$` | Galactic Market Configuration| `common/galactic_market/` |
| `$$\textcolor{aqua}{ECONOMICCAT}$$`| Resource Modifier Category Rules| `common/economic_categories/` |

## 1.9. 🗂️ Component Matrix: Fleet & System Rules

Use these identifiers for the `<OBJECT_TYPE>` slot when declaring naval rules, system vectors, or logic overrides.

| Acronym Key | Database Target Type | Paradox Directory Reference |
| :--- | :--- | :--- |
| `$$\textcolor{aqua}{STARBASE}$$` | Starbase Modules & Buildings| `common/starbase_modules/` |
| `$$\textcolor{aqua}{RESOLUTION}$$` | Galactic Community Laws | `common/resolution_categories/` |
| `$$\textcolor{aqua}{FLEETTEMPL}$$` | Automated Fleet Behavior Maps | `common/fleet_templates/` |
| `$$\textcolor{aqua}{THREATTYPE}$$` | Inter-Empire Threat Metrics | `common/threat_types/` |
| `$$\textcolor{aqua}{GAMERULE}$$` | Hardcoded Core Engine Laws | `common/game_rules/` |
| `$$\textcolor{aqua}{MESSAGE}$$` | Diplomatic & Game Alerts | `common/message_types/` |
| `$$\textcolor{aqua}{SOLSYSTEM}$$` | Star System Map Initializers | `common/solar_system_initializers/` |
| `$$\textcolor{aqua}{SECTOR}$$` | Sector Cluster Infrastructure | `common/sectors/` |
| `$$\textcolor{aqua}{CALENDAR}$$` | Game Ticking Speed Matrix | `common/game_speed/` |

## 1.10. 🗂️ Component Matrix: Unlock Elements & Council Systems

Use these definitions when introducing character sheets, council positions, and development unlocks.

| Acronym Key | Gameplay Component | Engine Registry Target |
| :--- | :--- | :--- |
| `$$\textcolor{aqua}{EDICT}$$` | Empire Decrees & Edicts | `common/edicts/` |
| `$$\textcolor{aqua}{DECISION}$$` | Planetary Long-Term Decisions| `common/decisions/` |
| `$$\textcolor{aqua}{SITUATION}$$` | Dynamic Situation Framework | `common/situations/` |
| `$$\textcolor{aqua}{SITUATIONMOD}$$`| Situation Modifier Categories| `common/situation_modifier_categories/` |
| `$$\textcolor{aqua}{TECHNOLOGY}$$` | Research Technologies Tree | `common/technology/` |
| `$$\textcolor{aqua}{TRADITION}$$` | Tradition Tree Branches | `common/traditions/` |
| `$$\textcolor{aqua}{PERK}$$` | Ascension Perks Matrix | `common/ascension_perks/` |
| `$$\textcolor{aqua}{CIVIC}$$` | Government Empire Civics | `common/government/civics/` |
| `$$\textcolor{aqua}{ORIGIN}$$` | Empire Starting Origins | `common/governments/origins/` |
| `$$\textcolor{aqua}{RELIC}$$` | Collectible Relics / Trophies | `common/relics/` |
| `$$\textcolor{aqua}{COUNCILAGENDA}$$`| Council Agenda System Unlocks | `common/council_agendas/` |
| `$$\textcolor{aqua}{MANDATE}$$` | Democratic Ruler Objectives | `common/mandates/` |
| `$$\textcolor{aqua}{COUNCILPOSITION}$$`| Council Member Seat Types | `common/councilor_positions/` |

## 1.11. 🗂️ Component Matrix: Leaders, Exploits, Diplomatic Treaties & Warfare Operations

Use these definitions when designing characters, anomaly systems, ship modules, or spy actions.

| Acronym Key | Gameplay Component | Engine Registry Target |
| :--- | :--- | :--- |
| `$$\textcolor{aqua}{LEADERROLE}$$` | Leadership Core Assignments | `common/leader_roles/` |
| `$$\textcolor{aqua}{LEADERCLASS}$$`| Character Classes Modifiers | `common/leader_classes/` |
| `$$\textcolor{aqua}{LEADERBACK}$$` | Leader Background Origins | `common/leader_backgrounds/` |
| `$$\textcolor{aqua}{PERSONALITY}$$`| Leader Sheet Personality Traits| `common/leader_personality_traits/` |
| `$$\textcolor{aqua}{TRAIT}$$` | Leader or Species Traits | `common/traits/` |
| `$$\textcolor{aqua}{SPYOPERATION}$$`| Espionage Network Actions | `common/espionage_operation_types/` |
| `$$\textcolor{aqua}{ASTRALRIFT}$$` | Astral Rifts Sub-Systems | `common/astral_rifts/` |
| `$$\textcolor{aqua}{RIFTINHABIT}$$`| Astral Plane Entity Types | `common/rift_inhabitants/` |
| `$$\textcolor{aqua}{ANOMALY}$$` | Exploration Space Anomalies | `common/anomalies/` |
| `$$\textcolor{aqua}{ARCHAEOLOGY}$$` | Planetary Digsites Layers | `common/archaeological_sites/` |
| `$$\textcolor{aqua}{SPECIALPROJ}$$`| Mid-Game Project Tech Trees | `common/special_projects/` |
| `$$\textcolor{aqua}{WEATHER}$$` | Space Hazards / Cosmic Storms| `common/cosmic_storms/` |
| `$$\textcolor{aqua}{WEAPONCOMP}$$` | Tactical Weapon Attachments | `common/component_templates/` |
| `$$\textcolor{aqua}{UTILITYCOMP}$$`| Shield/Armor Utility Assets | `common/component_templates/` |
| `$$\textcolor{aqua}{COMPONENTSET}$$`| Ship Module Structural Sets | `common/component_sets/` |
| `$$\textcolor{aqua}{CLOAKING}$$` | Cloaking Module Framework Rules| `common/component_templates/` |
| `$$\textcolor{aqua}{MEGABUILD}$$` | Megastructure Construct Stages| `common/megastructures/` |
| `$$\textcolor{aqua}{FACTION}$$` | Internal Pop Political Groups | `common/pop_factions/` |
| `$$\textcolor{aqua}{AGREEMENT}$$` | Subject Agreement Treaties | `common/agreements/` |
| `$$\textcolor{aqua}{BAZAAR}$$` | Merchant Enclave Tradeposts | `common/bazaars/` |

## 1.12. 🗂️ Context Matrix: Execution Scopes (Entity Pointers - 1/2)

Use these specific designators inside the `<USAGE_SCOPE>` slot to lock script block contexts.

| Acronym Key | Stellaris Engine Context | Scope Target Details |
| :--- | :--- | :--- |
| `$$\textcolor{orange}{NOSCOPE}$$` | Absolute Global Space | Game Engine Root / Multiple Target Blocks |
| `$$\textcolor{orange}{GLOBAL}$$` | Galaxy Map Layer | Galaxy Setup / Star System Initializers |
| `$$\textcolor{orange}{COUNTRY}$$` | Sovereign Empire Focus | Government / Sovereign Empires |
| `$$\textcolor{orange}{COUNCIL}$$` | Imperial Central Government | Ruler Cabinets / Council Positions |
| `$$\textcolor{orange}{SECTOR}$$` | Sub-Regional Administration | Core & Frontier Sector Layouts |
| `$$\textcolor{orange}{SYSTEM}$$` | Star System Coordinates | Solar Coordinates / Starbases |
| `$$\textcolor{orange}{PLANET}$$` | Celestial Worlds / Habitats | Planetary Surface Layer / Districts |
| `$$\textcolor{orange}{MEGASTRUCTURE}$$`| Megastructures Structures | Dyson Spheres / Ringworld Segments |
| `$$\textcolor{orange}{FLEET}$$` | Combined Flotillas | Organized Fleets / Armadas / Strike Groups |
| `$$\textcolor{orange}{SHIP}$$` | Single Vessel Asset | Ship Hulls / Section Slot Math / Hangar Modules |
| `$$\textcolor{orange}{LEADER}$$` | Appointed Character Entities| Scientists / Admirals / Paragons / Officials |
| `$$\textcolor{orange}{SPECIES}$$` | Biological/Synthetic DNA | Species Archetypes / Subspecies Templates |

## 1.13. 🗂️ Context Matrix: Execution Scopes (Systemic Pointers - 2/2)

Use these explicit designators inside the `<USAGE_SCOPE>` slot to define scope logic targets.

| Acronym Key | Stellaris Engine Context | Scope Target Details |
| :--- | :--- | :--- |
| `$$\textcolor{orange}{POP}$$` | Working Class Subunits | Pop Jobs / Faction Strata / Habitability |
| `$$\textcolor{orange}{AGENTS}$$` | Espionage Infiltration Units| Asset Operations / Active Infiltrators |
| `$$\textcolor{orange}{ESPIONAGE}$$` | Empire Intelligence Networks | Global Spy Network Containers |
| `$$\textcolor{orange}{FEDERATION}$$` | Multilateral Alliances | Federation Types / Joint Level Progress |
| `$$\textcolor{orange}{GALACTICCOMMUNITY}$$`| Galactic Senate Assembly | Senate Sanctions / Imperium Resolutions |
| `$$\textcolor{orange}{ARCHAEOLOGICALSITE}$$`| Excavation Sites Context | Chapter Ticks / Site Modifiers |
| `$$\textcolor{orange}{RIFTSPACE}$$` | Astral Plane Layer Context | Rift Dimensions / Astral Choices |

> [!IMPORTANT]
> **SCOPE VERIFICATION LAW**
> Passing an event or effect call into an _invalid target scope context_ will immediately crash execution 
> for that block or generate game engine "null pointer" exceptions in the background logs. 
> Verify target contexts using the CWTools validation layer prior to branch commits.

## 1.14. 🔄 UNDERSTANDING ENGINE OVERRIDING MECHANISMS

Stellaris uses highly specific file compilation algorithms. How you override base content 
depends strictly on the **Folder Type**. Understanding these rules prevents broken scripts!

### 1.14.1. 📊 Directory Loading Rules Table

| Overriding Type | Logic Rule Definition | Paradox Folder/File Application |
| :--- | :--- | :--- |
| **FIOS** (First In Only Served) | The file loaded **first** via mod load order wins. Duplicate variables/keys processed later are entirely skipped. | Interface Asset files (`.gfx`), `common/graphical_culture/`, `common/scripted_variables/`, `common/scripted_localisation/`, `music/` |
| **LIOS** (Last In Only Served) | The file loaded **last** via mod load order wins. Duplicate files completely replace earlier versions. | Scripted Triggers (`common/scripted_triggers/`), `common/threat_types/`, `common/leader_personality_traits/`, `common/fleet_templates/` |
| **Object Merging** | Individual entries inside distinct files append together. Duplicate specific internal block IDs overwrite using load priority. | `events/`, `common/buildings/`, `common/traits/`, `common/edicts/`, `common/game_rules/` |

> [!CAUTION]
> **THE REPLACEMENT DIRECTORY RULE (RED HIGH-PRIORITY)**
> `localisation/` processing merges text keys non-destructively. Custom mod layout translation keys go in `localisation/english/` directly. 
> To forcibly override or alter raw vanilla localization content strings, you MUST place your duplicate keys strictly within a nested **`localisation/replace/english/`** subfolder layout to call the engine's internal LIOS structural replacement routine.

## 1.15. 🔄 IMPORTANT: MOD LOAD ORDER FILENAME STRATEGIES

Because folder compilation acts strictly on alphabetical order, your physical text 
filenames dictate whether your mechanics apply before or after vanilla assets.

### 1.15.1. 📁 Load Priority Filename Blueprints
* **`!_DEBCF_core_variables.txt`**
  * *Priority:* Absolute First.
  * *Use Case:* Forcing global macro variables or scripted localisations to lock first via FIOS mechanics.
* **`00_DEBCF_overrides.txt`**
  * *Priority:* Standard High Overrule.
  * *Use Case:* Ensuring custom definitions load cleanly prior to vanilla layout tables.
* **`DEBCF_content_pack.txt`**
  * *Priority:* Standard Native.
  * *Use Case:* Normal assets (Events, Unlocks, Situations) that append without overwriting.
* **`z_DEBCF_extensible_framework.txt`** or **`zz_DEBCF_ui_core.txt`**
  * *Priority:* Dead Last / Lower Override Priority.
  * *Use Case 1 (Modular Extensibility):* Intentionally allowing sub-mods, compatibility patches, or companion frameworks to overwrite your baseline functions.
  * *Use Case 2 (Dynamic Interaction Loops):* High-priority mods populate global variables or flag triggers. Your low-priority base file, loading last, scans for their presence at runtime to alter script execution paths or scale specific interface frames automatically.

## 1.16. 🗤 ADVANCED LOCALISATION STRATEGY FOR FRAMEWORKS

Because **DEBCF** acts as a structural framework, localization strings must remain modular so child mods 
or integration expansions can dynamically pull or format content blocks safely. 

### 1.16.1. 🗂️ Contextual Suffix Blueprint Blueprint
When building out translation arrays inside your `.yml` files, adhere to these structural suffixes for text keys:

*   **`_name`** -> Absolute display title of the game database entity.
    * *Example:* `DEBCF_CIVIC_COUNTRY_synthetic_purifiers_name:0 "Synthetic Purifiers"`
*   **`_desc`** -> Long-form narrative history or structural flavor description.
    * *Example:* `DEBCF_ORIGIN_COUNTRY_shattered_homeworld_desc:0 "A dying world forces immediate mechanical adaptation."`
*   **`_tooltip`** -> Dynamic mouseover text displaying mechanics, weights, or requirements.
    * *Example:* `DEBCF_PERK_NOSCOPE_voidborn_architects_tooltip:0 "Unlocks structural frame algorithms."`
*   **`_delayed`** -> Delayed secondary popups providing background lore for choices.
    * *Example:* `DEBCF_EVENT_COUNTRY_nanite_collapse_delayed:0 "The diagnostic matrix registers a cascading system break."`
*   **`_error`** -> <ins>Underlined Red warning alert fallback layouts</ins> triggered when a framework operation fails.
    * *Example:* `DEBCF_LOCKEY_NOSCOPE_dependency_missing_error:0 "§RCRITICAL ERROR: DEBCF Framework dependency array corrupted!§!"`

## 1.17. 🔌 DYNAMIC INTEROPERABILITY & MOD DETECTION LOOPS

Using our lower priority alphabetical overrides (`z_DEBCF_` / `zz_DEBCF_`), the framework can dynamically scale, 
re-route scripting chains, or inject UI elements depending on what other mods are active in a player's playset.

### 1.17.1. 🗺️ Using Scripted Variables & Inline Scripts for Mod Compatibility
Convention is **1** for a present mod, **0** for an absent mod. These variables can be used to create content conditional on other mods as follows (credit to **TTFTCUTS** from the _Stellaris Modding Den_ Discord Server for this invention):

```text
inline_script = {
    script = example_conditional_script
    CASE = @example_mod_compat_var
}
```

In `common/inline_scripts/example_conditional_script.txt`:
```text
inline_script = example_conditional_script_$CASE$
```

In `common/inline_scripts/example_conditional_script_1.txt`:
```text
# 2. script (possibly blank) to include if the mod is present
```

In `common/inline_scripts/example_conditional_script_0.txt`:
```text
# 3. script (possibly blank) to include if the mod is absent
```

More complicated logic is also possible:
```text
CASE = @[1-(example_mod_compat_var * example_mod_compat_var_2)]
```
This would implement case 1 if neither of two mods was present and case 0 otherwise, for example. Some mods use flexible generic conditional scripts which also take a `CONTENTS` parameter containing the script to implement in case 1; Scripted Trigger undercoat provides one such set of generic conditional scripts in the `stu` subfolder.
