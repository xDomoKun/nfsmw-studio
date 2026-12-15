# NFSMW Studio

NFSMW Studio is a free, browser-based savegame editor for **Need for Speed: Most Wanted (2005)**. Inspired by the Rockport Police Department’s in-game database, it lets you manage your career, customize vehicle performance and edit pursuit statistics through a retro police terminal interface.

No installation or account required. Savegame processing takes place locally in your browser. Original Blacklist vehicle builds are bundled in the editor. Public stock vehicle catalogs and career templates are retrieved on demand.

## Features

- **Profile:** Edit your profile name and cash balance.
- **Blacklist:** View the active rival dossier, challenge requirements, race and milestone progress, and post-victory unlocks. Edit individual regular events, pursuit milestones and speed traps, or load a complete career stage.
- **Garage & My Cars:** Browse saved vehicles, select your active career car and replace eligible vehicles with a factory-stock configuration.
- **Garage expansion:** Add vehicles to available career slots without spending in-game cash.
- **Special vehicles:** Select original Blacklist builds, the finale BMW M3 GTR, the stock BMW M3 GTR and the BMW M3 Street Version.
- **Performance:** Edit supported performance upgrades, install Junkman parts or maximize eligible vehicles in the garage.
- **Pursuit statistics:** Modify vehicle heat levels, bounty, arrests and escapes.
- **Reward markers:** Manage supported bonus and Junkman markers, or grant one of each of the 16 supported parts marker types.
- **ZIP import:** Open a savegame directly or select a profile from a ZIP archive.
- **Savegame protection:** Back up your original file, reset changes and automatically recalculate checksums when exporting.
- **Language selection:** Switch between German and English using the DE / EN controls in the header. Your choice is saved locally, and pending edits are preserved when switching.
- **Police terminal interface:** Black and green styling inspired by the game's police database.

## Getting Started

1. Open NFSMW Studio through GitHub Pages or launch `index.html` in your browser.
2. Close the game and locate your savegame, usually at `Documents/NFS Most Wanted/<Profile>/<Profile>`.
3. Make a backup and import the savegame or a ZIP archive containing it. If several profiles are detected, choose the one to open.
4. Apply your changes and export the edited savegame as an individual profile file.
5. Replace the original savegame with the exported file and launch the game.

If you rename your profile, you may also need to rename its save folder and file accordingly.

## Garage

- Select a vehicle and a free slot in **Garage**, then click **+ Add car**.
- Stock vehicles start with standard parts, heat level 1, three impound strikes allowed and zero pursuit statistics. Existing cars and the active vehicle are preserved.
- To replace an eligible vehicle, select a model under **Replace car · Stock**. The original slot and pursuit statistics are retained; visual and performance upgrades are reset.
- Original Blacklist builds include their snapshot parts, paint, vinyl and performance, with Pink Slip flags and fresh pursuit statistics. The embedded legacy snapshots are sourced from the GPL-3.0 [Blacklist snapshot library](https://github.com/sprintstate/nfs-mw-save-editor/tree/main/nfs_mw_save_editor/assets/unique_cars/blacklist).
- The career garage has 25 slots shared by regular and Pink Slip cars. Leave at least one free slot: winning a Pink Slip with a full garage may crash the game.
- Vehicle allocation requires unused owned records and parts blocks. Sold-car records and advanced visual sidecars are not reclaimed; the available count may be lower than the number of unoccupied slots. Original Boss builds require adjacent free owned and parts records.
- Model-specific stock parts are resolved using the public parts catalog. Missing or ambiguous mappings are rejected. A local catalog or a compatible factory-stock savegame can be imported instead. Local vehicle templates are retained for the current browser session only.

## Career & Bounty

- The active rival dossier displays the original challenge requirements, regular races, pursuit milestones, speed traps, boss events and a summary of unlocks. Select or clear individual regular events and apply the changes. The minimum requirements action preselects the necessary events and raises bounty if needed. **Unlock rival challenge** loads a validated, matching Boss Ready career template; this replaces career progress, but preserves your garage, money and markers.
- Individual edits update decoded records, use matching recorded race results where available and update the boss-race availability flags when requirements are met. They do not award cash or rewards, alter shop unlocks, or advance the story. If individual changes do not unlock the challenge in-game, use the complete Boss Ready template. Boss events are read-only. Portraits load from an external public guide; if unavailable, the dossier remains usable.


- Set the total bounty from 0 to 2,147,483,647. Increases are stored in the sold-car history; lowering the total below the combined live-car bounty proportionally reduces individual vehicle bounties after confirmation. Individual bounty edits also respect the total limit.
- **Apply rank only** changes the current rival. It does not update races, milestones or all shop unlocks and can cause inconsistent progression or a softlock.
- **Load career with unlocks** imports a matching Chapter Start or Boss Ready template, including progression and shop-related flags. Garage, money, profile identity and reward markers are retained; the total bounty is raised when necessary. Shop availability depends on the imported data.
- A compatible career savegame or ZIP can also be imported as a progression template while retaining the current garage, cash, profile identity and Junkman inventory.
- All 15 original Blacklist builds are embedded in the HTML and can be added without an internet connection or a JSON import. Career templates are retrieved from the credited repository; local career JSON imports are available if online loading fails. No personal save data is transmitted.

## Compatibility

- Need for Speed: Most Wanted (2005), PC version 1.3.
- Valid MC02 savegames with a file size of 63,596 bytes.
- Modern web browsers; model-specific stock swaps require the public parts catalog or a local copy.
- Standard ZIP archives (stored or Deflate compression), up to 50 MB. Encrypted, split and ZIP64 archives are not supported. Compressed ZIPs require browser support for `DecompressionStream` with `deflate-raw`.

Console editions, Most Wanted (2012) and unsupported modified save formats are not supported. Removing cars, adding My Cars entries, editing individual visual customization, swapping between Pink Slip and normal vehicles, and a global shop unlock are not supported. Advanced vehicle visual data and unresolved stock mappings may limit vehicle replacement. The street BMW is distinct from the unfinished regular E46 mesh. A valid checksum does not guarantee that a vehicle configuration will render correctly or that a career modification will allow normal progression.

**Always keep a backup of your original savegame.**

## Credits & License

- Savegame format research: [sprintstate/nfs-mw-save-editor](https://github.com/sprintstate/nfs-mw-save-editor)
- Blacklist data and event names: [sprintstate/nfs-mw-save-editor](https://github.com/sprintstate/nfs-mw-save-editor), [Most Wanted Online guide](https://nfsmwo.com/en-us/guides/nfs-most-wanted-blacklist), [performance unlocks](https://gamesavelab.com/need-for-speed-most-wanted/guides/performance-upgrades/).
- Interface inspiration: [x07x08/nfsmw-save-editor](https://github.com/x07x08/nfsmw-save-editor)

NFSMW Studio is released under the GNU General Public License v3.0. This is an unofficial fan-made project and is not affiliated with Electronic Arts. All trademarks belong to their respective owners.
