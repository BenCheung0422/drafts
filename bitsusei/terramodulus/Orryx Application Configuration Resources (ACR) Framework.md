# Orryx Application Configuration Resources (ACR) Framework

## Introduction

The framework of application configuration resources (ACR) supports assets and resources for TerraModulus Orryx, including management, structures and application programming interfaces (APIs). In general, those may be application program assets, but the scope of ACR does not only include the assets but also the relevant resources being used by the program instances. World resources and world behaviors have distinct meanings in the following context.

For many games, there are customizable resources. Some may refer them as textures, skins, or maybe resource packs or data packs when referring to the containers of such content. In TerraModulus, this is further standardized, and explicitly scoped while being minimal as far as possible. Built-in ACR may be kept minimal for Orryx (though this may become diminished (no built-in ACR instead) in the future depending on the roadmap).

## Structures

For containers, mainly there are game configuration resource packs (GCRPs)/game resource packs (GRPs) and world configuration resource packs (WCRPs)/world behavior packs (WBPs), collectively as configuration resource packs (CRPs). In which, game configuration resources and game resources are synonymous whereas world configuration resources and world behaviors are synonymous. Since world configuration resources describe how a world behaves, these may also be referred as world behaviors, while world resources would refer to the concept of other data that are not world behaviors. Gameplay resources cover both world resources and behaviors.

For other data containers, AXMs may include such data, and other data may be excluded from these usual management scheme, like player skins, managed via the account system. AXMs shall provide their own sets of ACR, while external GCRPs and WCRPs have higher precedencies over them.

GCRPs mostly manage application-wide content, including main GUI elements and audio assets; WCRPs mostly manage world-session-wide content, including textures and audio assets being used in world sessions, but excluding the ones used on main menus.

CRPs are managed by a specialized management system to be responsible for ACR. A CRP may cover the scopes for both GCRPs and WCRPs, but the configurations and management systems are still separated, for game resources and world behaviors. 

Exact resolutions for CRPs shall be handled in the Gaiaform Project, but ACR schemas are still managed in the core TerraModulus Project, likely as another subproject. Data fixers for CRPs shall be introduced as AXMs (implementations may refer to Mojang DataFixerUpper).

Some configuration entries may introduce modes, like Overriding and Appending, and certain entries may be with different default modes to be decided by implementations.

## CRP Management System

Each CRP is a specially formatted binary file defined by Gaiaform, so it cannot accept directories as input. When CRPs are loaded in a session, shared locks are applied of the files in the exclusive data directory of the game session.
For pack locking behaviors on CRP configuration screen, either:
- all files (or just the files that have been loaded) are locked, generate a temporary directory for new files, then matching files are being updated when completed
- all files are unlocked, as all necessary resources are loaded in memory; listen for changes, relock files when completed

optionally world-bundled CRPs (whether just WCR or all ACR)

CRP metadata
- identifiers (path; filenames as entry names, with root entry the source; like `world/foo`, `world-bundled`, `game/bar`, etc.)
- display name/title
- subtitle (including any pack verison strings)
- description
- format version
- data version

data fixer API

sound events

color codes

fonts

various audio and image codecs

hitbox models are likely not in ACR but AXMs (as asset properties; external modifications would likely require mixins)
- unless object models made into ACR

rendering models, including tinting configurations, conditional attributes, light attributes, geometries and texture mappings

conditional models (depending on tile states)

particles

conditional sectors?

should loaded ACR be stored in memory or a temporary cache file on disk (memory mapping like a `vmem.swp` file)?

There could also be configuration entries editable in the editor, without the need to edit a JSON, INI, TOML, etc. with a bare hand; the specific entries are completely specified by the package format

For UX (user awareness), all potential problems and errors related to user behaviors or custom contents must be reported, like any parsing issue (including likely unmatched values or unknown values) of the packages. Even compatible mode is on, not all issues could be suppressed, it usually indicates certain resources may be partially available or usable

## Orryx ACR Schemas

Support GNU Unifont
Each language entry: code, display name
Behaviors defined for tile states
Textures (including nearby tile connections) depending on tile states
> block state updater presets (configurable in tile settings in resource pack except existing presets) for different kinds of tile direction type controls for textures
like axis-based and 2 directional corners

world texture modes: partial/complete
- partial mode may avoid unnecessary details being defined (usually unused)
- complete mode may simplify definitions and data structures

recipes (may be service providers)
- advancements?
- lock/unlock?

directional tiles and nondirectional tiles (asset properties)

WBPs
- advancements & quests
- functions (likely in Ferropt)
- loot tables
- predicates
- recipes (requires service provider spec)
- structures
- tags
- world generation settings
- biomes


## See Also

- Minicraft+#406
