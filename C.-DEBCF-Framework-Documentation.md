# Table of Contents

<!-- toc -->

- [1. The Name Scheme for Objects and Files in DEBCF](#1-the-name-scheme-for-objects-and-files-in-debcf)
  * [1.1. Developer Code Conventions: DEBCF Mod Project](#11-developer-code-conventions-debcf-mod-project)
  * [1.2. Prefix Global Architecture Rule](#12-prefix-global-architecture-rule)
    + [1.2.1. Core Rules](#121-core-rules)
  * [1.3. Mandatory Development Core Rules](#13-mandatory-development-core-rules)
  * [1.4. Best Practice Naming Scheme Recommendations](#14-best-practice-naming-scheme-recommendations)
  * [1.5. Critical Engine Limitations and Design Warnings](#15-critical-engine-limitations-and-design-warnings)
  * [1.6. Critical Cross Platform Compatibility Rules](#16-critical-cross-platform-compatibility-rules)
  * [1.7. Component Matrix Logic Foundations](#17-component-matrix-logic-foundations)
  * [1.8. Component Matrix Art Assets and Memory Variables](#18-component-matrix-art-assets-and-memory-variables)
  * [1.9. Component Matrix Structural Databases](#19-component-matrix-structural-databases)
  * [1.10. Component Matrix Fleet and System Rules](#110-component-matrix-fleet-and-system-rules)
  * [1.11. Component Matrix Unlock Elements and Council Systems](#111-component-matrix-unlock-elements-and-council-systems)
  * [1.12. Component Matrix Leaders Exploits Diplomatic Treaties and Warfare Operations](#112-component-matrix-leaders-exploits-diplomatic-treaties-and-warfare-operations)
  * [1.13. Context Matrix Execution Scopes Entity Pointers 1 of 2](#113-context-matrix-execution-scopes-entity-pointers-1-of-2)
  * [1.14. Context Matrix Execution Scopes Systemic Pointers 2 of 2](#114-context-matrix-execution-scopes-systemic-pointers-2-of-2)
  * [1.15. Understanding Engine Overriding Mechanisms](#115-understanding-engine-overriding-mechanisms)
    + [1.15.1. Directory Loading Rules Table](#1151-directory-loading-rules-table)
  * [1.16. Important Mod Load Order Filename Strategies](#116-important-mod-load-order-filename-strategies)
    + [1.16.1. Load Priority Filename Blueprints](#1161-load-priority-filename-blueprints)
  * [1.17. Advanced Localisation Strategy for Frameworks](#117-advanced-localisation-strategy-for-frameworks)
    + [1.17.1. Contextual Suffix Blueprint Blueprint](#1171-contextual-suffix-blueprint-blueprint)
  * [1.18. Dynamic Interoperability and Mod Detection Loops](#118-dynamic-interoperability-and-mod-detection-loops)
    + [1.18.1. Using Scripted Variables and Inline Scripts for Mod Compatibility](#1181-using-scripted-variables-and-inline-scripts-for-mod-compatibility)
- [4. TODO](#4-todo)

<!-- tocstop -->

<!--Horizontal Line-->
---
This Wiki page was last updated for $$\textcolor{aqua}{Stellaris}$$ version `v4.4.*`
<!--Horizontal Line-->
---

# 1. The Name Scheme for Objects and Files in DEBCF

The DEBCF uses the same File Name scheme everywhere.

It however has 2 different Object Name schemes:
* a very easy to understand Name Scheme that's designed for use by other Mods that uses this Framework's features
* a more complex and longer Name Scheme to enable the Framework Developers to understand the Object Type, Usage Scopes and Purpose with a glance

The DEBCF uses a mix of `Scripted Effects`/`Triggers` -that uses the 1st Naming Scheme- etc to prevent the Other Mod's developers from interfacing with this Second type of Objects directly.

For more details, please read the [D. Framework Object & File Database](https://github.com/udkudk/DEBCF/wiki/D.-Framework-Object-&-File-Database) wiki page.

## 1.1. Developer Code Conventions: DEBCF Mod Project

Welcome to the centralized naming database layout for the DEBCF Mod Project. 
To guarantee modular stability, maximize human readability during cross-team debugging, 
and fully eliminate mod compatibility file-overwrite conflicts, follow this structure.

## 1.2. Prefix Global Architecture Rule
Every script filename, dynamic variable pointer, custom user interface element, and localized text key MUST adhere to this precise layout:

`DEBCF_<OBJECT_TYPE>_<USAGE_SCOPE>_<detailed_purpose>`

### 1.2.1. Core Rules
1. **Case Contrast Requirement:** Structural metadata keys (`DEBCF`, `OBJECT_TYPE`, `USAGE_SCOPE`) MUST stay strictly UPPERCASE. The trailing `detailed_purpose` custom logic string MUST be lowercase.
2. **No Segment Chaining Underscores:** Do not use internal underscores inside tags (use `GLOBALVAR`, not `GLOBAL_VAR`). Underscores are reserved strictly to separate the main modular segments.

## 1.3. Mandatory Development Core Rules

To ensure flawless runtime execution, every developer on the project must adhere to these engine stability laws:

$$\text{\textcolor{red}{1. Namespace Declarations:}}$$ Every file inside the `events/` folder MUST establish a clean all-uppercase namespace header matching your event prefix (e.g., `namespace = DEBCF_EVENT_COUNTRY`).

$$\text{\textcolor{red}{2. Dynamic Cleanup:}}$$ Any `TEMPTARGET` or runtime `VARIABLE` initialized inside an event block MUST be systematically cleared out or set to `0` once execution leaves that scope block.

$$\text{\textcolor{red}{3. No Raw Vanilla Overwrites:}}$$ Never touch vanilla mod assets directly. Use object merging or explicit load order file injections to safely introduce custom changes.

$$\text{\textcolor{red}{4. Trigger Validation:}}$$ Every custom `EFFECT` script that manipulates economy values or moves fleets MUST be wrapped in an explicit `TRIGGER` validation block to prevent sudden crash-to-desktop errors.

## 1.4. Best Practice Naming Scheme Recommendations

> [!NOTE]
> $$\text{\textcolor{cyan}{THE TRAILING ACTION ANCHOR}}$$
> Always place your core action verb at the absolute end of your lowercase `<detailed_purpose>` string (e.g., `_spawn_check`, `_cooldown_reset`). This ensures that when your text editor organizes assets alphabetically, all identical functional tasks are grouped together naturally.

> [!IMPORTANT]
> $$\text{\textcolor{cyan}{CONTEXT NOUN ANCHORING}}$$
> For massive mods, structure your purpose string by moving from general category down to specific mechanics. This creates self-sorting hierarchies inside your scripts.
> * **Excellent Structure:** `DEBCF_EVENT_COUNTRY_crisis_nanite_rebellion`
> * **Poor Structure:** `DEBCF_EVENT_COUNTRY_nanite_rebellion_crisis`

> [!TIP]
> $$\text{\textcolor{cyan}{THE SINGLE-UNDERSCORE STANDARD}}$$
> Sticking to single underscores ensures clean parsing by third-party syntax tools like CWTools and keeps your code visually unclaimed, maximizing your total character budget headroom.

## 1.5. Critical Engine Limitations and Design Warnings

> [!WARNING]
> $$\text{\textcolor{orange}{THE 64-CHARACTER MEMORY TRUNCATION CLIFF}}$$
> Stellaris hardcaps dynamic string data registers at 64 characters max. While the file loader reads filenames up to 256 characters, internal runtime engines handling `GLOBALFLAG`, `SCOPEFLAG`, `VARIABLE`, and `GLOBALTARGET` silently truncate anything past 64 characters in save files.
> Keep your lowercase `<detailed_purpose>` under 20 characters to guarantee save stability!
> *Note: On GitHub, this Warning block is Brown; look below for severe errors.*

> [!CAUTION]
> $$\text{\textcolor{red}{CRITICAL DATA CORRUPTION HAZARD (RED HIGH-PRIORITY)}}$$
> Exceeding character budgets or failing to use clean single-underscore separators breaks database index tracking. This triggers permanent save game corruption, game engine logic loops, and immediate user CTD (Crash-To-Desktop). Treat this limitation as an absolute structural ceiling across all project files.

> [!NOTE]
> $$\text{\textcolor{cyan}{ALPHABETICAL IDE GROUPING STRATEGY}}$$
> Structure your lowercase `<detailed_purpose>` string starting with a noun, moving toward a specific verb. 
> * **Good Structure:** `DEBCF_EVENT_COUNTRY_fleet_spawn`
> * **Bad Structure:** `DEBCF_EVENT_COUNTRY_spawn_a_fleet`

## 1.6. Critical Cross Platform Compatibility Rules

Because many players use Linux or Steam Deck (SteamOS), your code must adhere to strict filesystem constraints. Windows is case-insensitive, while Linux is aggressively case-sensitive.

> [!CAUTION]
> $$\text{\textcolor{red}{CROSS-PLATFORM FILE PATH MUTATION (RED HIGH-PRIORITY)}}$$
> All physical modded files on disk MUST retain standard uppercase structures for tags but strict **lowercase extensions**. 
> * **Valid File Path:** `DEBCF_EVENT_COUNTRY_crisis_loop.txt`
> * **Broken Linux Path:** `DEBCF_EVENT_COUNTRY_crisis_loop.TXT` (Will crash Linux clients instantly)
> Any cross-reference inside scripts to `.dds` art textures or `.txt` paths must mirror the directory casing with 100% precision.

> [!WARNING]
> $$\text{\textcolor{orange}{LOCALISATION FILE ENCODING ENFORCEMENT}}$$
> All `.yml` localisation files MUST be explicitly saved in **UTF-8 with BOM** (Byte Order Mark) formatting. Vanilla parsing compilation on Linux treats raw UTF-8 files as unreadable garbage, causing layout strings to break and display raw code anchors to the player. Enforce UTF-8 with BOM inside your text editor.

## 1.7. Component Matrix Logic Foundations

Use these UPPERCASE identifiers inside the `<OBJECT_TYPE>` slot when declaring baseline engine rules.

| Acronym Key | Type Meaning | Paradox Engine Directory Target |
| :--- | :--- | :--- |
| EVENT | Custom Events Engine | events/ |
| ACTION | Custom On Actions Hooks | common/on_actions/ |
| INLINE | Inline Script Includes | common/inline_scripts/ |
| SCEFFECT | Scripted Macro Effects | common/scripted_effects/ |
| SCTRIGGER | Scripted Macro Triggers | common/scripted_triggers/ |
| GUI | Custom Event UI Layouts | interface/ |
| BUTTON | Clickable UI Button Assets | interface/ (Buttons / Layouts) |
| ERROR | Diagnostic Engine Errors | Called via 'log_error' effect |
| LOCKEY | Custom Localisation Keys | localisation/english/ |
| SCRIPTEDLOC | Dynamic Script Localisation | common/scripted_localisation/ |

## 1.8. Component Matrix Art Assets and Memory Variables

Use these UPPERCASE identifiers inside the `<OBJECT_TYPE>` slot when declaring art assets or runtime data blocks.

| Acronym Key | Type Meaning | Paradox Engine Directory Target |
| :--- | :--- | :--- |
| GFX | Interface Art Definition | interface/ (.gfx asset maps) |
| SOUND | Sound Effects / Music Hooks | sound/ (.sfx references) |
| GLOBALVAR | Scripted Global Variable Constant | common/scripted_variables/ (@xxx) |
| LOCALVAR | Scripted Local Variable Macro | File-bound macro string block |
| VARIABLE | Scope Saved Variable | Dynamic runtime tracking variables |
| GLOBALFLAG | Engine Global Flag | Galaxy-wide binary game-state switches |
| SCOPEFLAG | Context Scope Flag | Entity-locked binary state switches |
| GLOBALTARGET | Global Event Target | Persistent multi-event pointer memory |
| TEMPTARGET | Temporary Event Target | Volatile block-isolated pointer memory |
| EVENTCHAIN | Event Chain Tracking Blocks | common/event_chains/ |

## 1.9. Component Matrix Structural Databases

Use these identifiers for the `<OBJECT_TYPE>` slot when declaring economy infrastructure.

| Acronym Key | Database Target Type | Paradox Directory Reference |
| :--- | :--- | :--- |
| POLICY | Empire-Wide Legal Policies | common/policies/ |
| BUILDING | Planetary Infrastructure | common/buildings/ |
| JOB | Pop Job Classes | common/pop_jobs/ |
| DISTRICT | Economy World Districts | common/districts/ |
| DEPOSIT | Planetary Resource Deposits | common/deposits/ |
| RESOURCE | Strategic Trade Commodities | common/strategic_resources/ |
| MARKET | Galactic Market Configuration | common/galactic_market/ |
| ECONOMICCAT | Resource Modifier Category Rules | common/economic_categories/ |

## 1.10. Component Matrix Fleet and System Rules

Use these identifiers for the `<OBJECT_TYPE>` slot when declaring naval rules, system vectors, or logic overrides.

| Acronym Key | Database Target Type | Paradox Directory Reference |
| :--- | :--- | :--- |
| STARBASE | Starbase Modules & Buildings | common/starbase_modules/ |
| RESOLUTION | Galactic Community Laws | common/resolution_categories/ |
| FLEETTEMPL | Automated Fleet Behavior Maps | common/fleet_templates/ |
| THREATTYPE | Inter-Empire Threat Metrics | common/threat_types/ |
| GAMERULE | Hardcoded Core Engine Laws | common/game_rules/ |
| MESSAGE | Diplomatic & Game Alerts | common/message_types/ |
| SOLSYSTEM | Star System Map Initializers | common/solar_system_initializers/ |
| SECTOR | Sector Cluster Infrastructure | common/sectors/ |
| CALENDAR | Game Ticking Speed Matrix | common/game_speed/ |

## 1.11. Component Matrix Unlock Elements and Council Systems

Use these definitions when introducing character sheets, council positions, and development unlocks.

| Acronym Key | Gameplay Component | Engine Registry Target |
| :--- | :--- | :--- |
| EDICT | Empire Decrees & Edicts | common/edicts/ |
| DECISION | Planetary Long-Term Decisions | common/decisions/ |
| SITUATION | Dynamic Situation Framework | common/situations/ |
| SITUATIONMOD | Situation Modifier Categories | common/situation_modifier_categories/ |
| TECHNOLOGY | Research Technologies Tree | common/technology/ |
| TRADITION | Tradition Tree Branches | common/traditions/ |
| PERK | Ascension Perks Matrix | common/ascension_perks/ |
| CIVIC | Government Empire Civics | common/government/civics/ |
| ORIGIN | Empire Starting Origins | common/governments/origins/ |
| RELIC | Collectible Relics / Trophies | common/relics/ |
| COUNCILAGENDA | Council Agenda System Unlocks | common/council_agendas/ |
| MANDATE | Democratic Ruler Objectives | common/mandates/ |
| COUNCILPOSITION | Council Member Seat Types | common/councilor_positions/ |

## 1.12. Component Matrix Leaders Exploits Diplomatic Treaties and Warfare Operations

Use these definitions when designing characters, anomaly systems, ship modules, or spy actions.

| Acronym Key | Gameplay Component | Engine Registry Target |
| :--- | :--- | :--- |
| LEADERROLE | Leadership Core Assignments | common/leader_roles/ |
| LEADERCLASS | Character Classes Modifiers | common/leader_classes/ |
| LEADERBACK | Leader Background Origins | common/leader_backgrounds/ |
| PERSONALITY | Leader Sheet Personality Traits | common/leader_personality_traits/ |
| TRAIT | Leader or Species Traits | common/traits/ |
| SPYOPERATION | Espionage Network Actions | common/espionage_operation_types/ |
| ASTRALRIFT | Astral Rifts Sub-Systems | common/astral_rifts/ |
| RIFTINHABIT | Astral Plane Entity Types | common/rift_inhabitants/ |
| ANOMALY | Exploration Space Anomalies | common/anomalies/ |
| ARCHAEOLOGY | Planetary Digsites Layers | common/archaeological_sites/ |
| SPECIALPROJ | Mid-Game Project Tech Trees | common/special_projects/ |
| WEATHER | Space Hazards / Cosmic Storms | common/cosmic_storms/ |
| WEAPONCOMP | Tactical Weapon Attachments | common/component_templates/ |
| UTILITYCOMP | Shield/Armor Utility Assets | common/component_templates/ |
| COMPONENTSET | Ship Module Structural Sets | common/component_sets/ |
| CLOAKING | Cloaking Module Framework Rules | common/component_templates/ |
| MEGABUILD | Megastructure Construct Stages | common/megastructures/ |
| FACTION | Internal Pop Political Groups | common/pop_factions/ |
| AGREEMENT | Subject Agreement Treaties | common/agreements/ |
| BAZAAR | Merchant Enclave Tradeposts | common/bazaars/ |

## 1.13. Context Matrix Execution Scopes Entity Pointers 1 of 2

Use these specific designators inside the `<USAGE_SCOPE>` slot to lock script block contexts.

| Acronym Key | Stellaris Engine Context | Scope Target Details |
| :--- | :--- | :--- |
| NOSCOPE | Absolute Global Space | Game Engine Root / Multiple Target Blocks |
| GLOBAL | Galaxy Map Layer | Galaxy Setup / Star System Initializers |
| COUNTRY | Sovereign Empire Focus | Government / Sovereign Empires |
| COUNCIL | Imperial Central Government | Ruler Cabinets / Council Positions |
| SECTOR | Sub-Regional Administration | Core & Frontier Sector Layouts |
| SYSTEM | Star System Coordinates | Solar Coordinates / Starbases |
| PLANET | Celestial Worlds / Habitats | Planetary Surface Layer / Districts |
| MEGASTRUCTURE | Megastructures Structures | Dyson Spheres / Ringworld Segments |
| FLEET | Combined Flotillas | Organized Fleets / Armadas / Strike Groups |
| SHIP | Single Vessel Asset | Ship Hulls / Section Slot Math / Hangar Modules |
| LEADER | Appointed Character Entities | Scientists / Admirals / Paragons / Officials |
| SPECIES | Biological/Synthetic DNA | Species Archetypes / Subspecies Templates |

## 1.14. Context Matrix Execution Scopes Systemic Pointers 2 of 2

Use these explicit designators inside the `<USAGE_SCOPE>` slot to define scope logic targets.

| Acronym Key | Stellaris Engine Context | Scope Target Details |
| :--- | :--- | :--- |
| POP | Working Class Subunits | Pop Jobs / Faction Strata / Habitability |
| AGENTS | Espionage Infiltration Units | Asset Operations / Active Infiltrators |
| ESPIONAGE | Empire Intelligence Networks | Global Spy Network Containers |
| FEDERATION | Multilateral Alliances | Federation Types / Joint Level Progress |
| GALACTICCOMMUNITY | Galactic Senate Assembly | Senate Sanctions / Imperium Resolutions |
| ARCHAEOLOGICALSITE | Excavation Sites Context | Chapter Ticks / Site Modifiers |
| RIFTSPACE | Astral Plane Layer Context | Rift Dimensions / Astral Choices |

> [!IMPORTANT]
> **SCOPE VERIFICATION LAW**
> Passing an event or effect call into an _invalid target scope context_ will immediately crash execution for that block or generate game engine "null pointer" exceptions in the background logs. Verify target contexts using the CWTools validation layer prior to branch commits.

## 1.15. Understanding Engine Overriding Mechanisms

Stellaris uses highly specific file compilation algorithms. How you override base content depends strictly on the **Folder Type**. Understanding these rules prevents broken scripts!

### 1.15.1. Directory Loading Rules Table

| Overriding Type | Logic Rule Definition | Paradox Folder/File Application |
| :--- | :--- | :--- |
| **FIOS** (First In Only Served) | The file loaded **first** via mod load order wins. Duplicate variables/keys processed later are entirely skipped. | Interface Asset files (`.gfx`), `common/graphical_culture/`, `common/scripted_variables/`, `common/scripted_localisation/`, `music/` |
| **LIOS** (Last In Only Served) | The file loaded **last** via mod load order wins. Duplicate files completely replace earlier versions. | Scripted Triggers (`common/scripted_triggers/`), `common/threat_types/`, `common/leader_personality_traits/`, `common/fleet_templates/` |
| **Object Merging** | Individual entries inside distinct files append together. Duplicate specific internal block IDs overwrite using load priority. | `events/`, `common/buildings/`, `common/traits/`, `common/edicts/`, `common/game_rules/` |

> [!CAUTION]
> **THE REPLACEMENT DIRECTORY RULE (RED HIGH-PRIORITY)**
> `localisation/` processing merges text keys non-destructively. Custom mod layout translation keys go in `localisation/english/` directly. To forcibly override or alter raw vanilla localization content strings, you MUST place your duplicate keys strictly within a nested **`localisation/replace/english/`** subfolder layout to call the engine's internal LIOS structural replacement routine.

## 1.16. Important Mod Load Order Filename Strategies

Because folder compilation acts strictly on alphabetical order, your physical text filenames dictate whether your mechanics apply before or after vanilla assets.

### 1.16.1. Load Priority Filename Blueprints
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

## 1.17. Advanced Localisation Strategy for Frameworks

Because **DEBCF** acts as a structural framework, localization strings must remain modular so child mods or integration expansions can dynamically pull or format content blocks safely. 

### 1.17.1. Contextual Suffix Blueprint Blueprint
When building out translation arrays inside your `.yml` files, adhere to these structural suffixes for text keys:

* \textnormal{{\\_name}} \normalsize \rightarrow Display title of the game database entity.
*Example:* `DEBCF_CIVIC_COUNTRY_synthetic_purifiers_name:0 "Synthetic Purifiers"`

* \textnormal{{\\_desc}} \normalsize \rightarrow Long-form narrative history or structural flavor description.
*Example:* `DEBCF_ORIGIN_COUNTRY_shattered_homeworld_desc:0 "A world forces mechanical adaptation."`

* \textnormal{{\\_tooltip}} \normalsize \rightarrow Dynamic mouseover text displaying mechanics or requirements.
*Example:* `DEBCF_PERK_NOSCOPE_voidborn_architects_tooltip:0 "Unlocks structural frame algorithms."`

* \textnormal{{\\_delayed}} \normalsize \rightarrow Delayed secondary popups providing background lore for choices.
*Example:* `DEBCF_EVENT_COUNTRY_nanite_collapse_delayed:0 " Cascading system break registered."`

* \textnormal{{\\_error}} \normalsize \rightarrow Warning alert fallback layouts triggered when a framework operation fails.
*Example:* `DEBCF_LOCKEY_NOSCOPE_dependency_missing_error:0 "§RCRITICAL ERROR: dependency array corrupted!§!"`

## 1.18. Dynamic Interoperability and Mod Detection Loops

Using our lower priority alphabetical overrides (`z_DEBCF_` / `zz_DEBCF_`), the framework can dynamically scale, re-route scripting chains, or inject UI elements depending on what other mods are active in a player's playset.

### 1.18.1. Using Scripted Variables and Inline Scripts for Mod Compatibility
Convention is \[\text{\textcolor{green}{1}}\] for a present mod, \[\text{\textcolor{red}{0}}\] for an absent mod. These variables can be used to create content conditional on other mods as follows (credit to **TTFTCUTS** from the _Stellaris Modding Den_ Discord Server for this invention):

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


# 4. TODO