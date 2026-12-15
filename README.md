# NFSMW Studio

**Version 1.1.6 — Garage Slots Update**

NFSMW Studio is a free, browser-based savegame editor for **Need for Speed: Most Wanted (2005)**. Inspired by the Rockport Police Department's in-game database, it lets you manage your career, customize vehicle performance and edit pursuit statistics through a retro police terminal interface.

No installation, account or server required. All savegame processing takes place locally in your browser.

## Features

- **Profile:** Edit your profile name and cash balance.
- **Blacklist:** Set total bounty directly, select a Blacklist rival (experimental), or import progression from a valid career save or ZIP.
- **Garage & My Cars:** Browse saved vehicles, change your active career car, replace a selected vehicle with a newly generated stock configuration (experimental). Existing garage slot and pursuit statistics are retained.
- **Performance:** Edit supported performance upgrades, install Junkman parts, or max out all eligible vehicles in the current garage.
- **Pursuit statistics:** Modify vehicle heat levels, bounty, arrests and escapes.
- **Reward markers:** Manage supported bonus and Junkman markers, including a shortcut to grant at least one of each of the 16 supported parts marker types.
- **ZIP import:** Open a raw savegame or a ZIP archive containing one or more profiles. Select the profile if multiple are found. Archives are processed locally.
- **Savegame protection:** Back up your original file, reset changes and automatically recalculate checksums when exporting.
- **Police terminal interface:** Black and green styling inspired by the original game's police database.

## Getting Started

1. Open NFSMW Studio through GitHub Pages or launch `index.html` in your browser.
2. Close the game and locate your savegame, usually at `Documents/NFS Most Wanted/<Profile>/<Profile>`.
3. Make a backup and import the savegame or a ZIP archive containing it into the editor. If several profiles are detected, choose the one to open.
4. Make and apply your changes, then export the edited savegame as an individual profile file (not a ZIP).
5. Replace the original savegame with the exported file and launch the game.

If you rename your profile, you may also need to rename its save folder and file accordingly.

## Add vehicles to the career garage (experimental)

- Open **Garage**, select a factory-stock model and a free slot, then click **+ Fahrzeug hinzufügen** (Add vehicle).
- The editor allocates a unique native vehicle number, an unused parts block and a separate career/pursuit record. New cars start with stock parts, heat level 1, three impound strikes allowed, and zero pursuit statistics. No cash is deducted; the existing active car and other cars are preserved.
- The fixed vanilla career pool contains 25 slots shared by regular and Pink Slip cars. Leave at least one free slot for future Pink Slip rewards; winning one with a full garage can crash the game.
- For this first version, allocation uses pristine empty owned rows and parts blocks only. Stale sold-car blocks and possible visual sidecars are not reclaimed. The displayed available count may therefore be lower than the number of unoccupied career slots.
- The same stock parts catalog and local JSON fallback are used as for model swaps. In-game testing of newly allocated vehicles is still pending. Always use a backup.

## Career & Bounty

- Enter a total bounty from 0 to 4,294,967,295. Increases are stored in sold-car history; lowering below the live-car sum proportionally reduces individual car bounties (after confirmation). All 25 native garage records are validated before editing.
- Direct Blacklist selection changes only the current rival byte. It does not complete races, milestones or unlock all parts. It can cause inconsistent career state or a softlock. Back up your save before testing.
- For a more complete stage change, import an actual save at the desired rank. Progression spans, including the internal checksummed game section, are transferred; cash, profile identity, owned cars and Junkman inventory are retained. The total bounty is raised if needed to match the donor. Use a known-good unmodified donor; this feature is experimental.

## Compatibility

- Need for Speed: Most Wanted (2005), PC version 1.3.
- Valid MC02 savegames with a file size of 63,596 bytes.
- Modern web browsers; stock swaps for other models require the public parts catalog or a local copy.
- Standard ZIP archives (stored or Deflate compression), up to 50 MB. Encrypted, split and ZIP64 archives are not supported. Compressed ZIPs require browser support for `DecompressionStream` with `deflate-raw`.

Console versions, Most Wanted (2012) and unsupported modified save formats are not supported. The current release does not support removing cars, adding My Cars entries, editing individual visual customization or a fully independent, donor-free story progression rewrite. Signature-only swaps are disabled because they can leave incompatible visual indices and invisible cars. Stock swaps use a clean Cobalt SS reference and match model-specific stock indices against the public vanilla PC v1.3 visual-parts catalog. The catalog is fetched only when needed, or can be imported as JSON. No save data is uploaded. Model aliases and unique matching part categories/upgrade groups are supported. Repeated damage-zone and decal-mount entries can now be matched using the first stock entry from the native Cobalt reference, provided the reference and target groups contain consecutive, identically named entries of the same category and upgrade group. This ordering-based rule is experimental. Other ambiguous or missing matches are rejected with a complete inline diagnostic. As a fallback, import a known factory-stock save or ZIP; the editor requires zero performance and Junkman levels, no vinyl/sidecar, and user confirmation that the donor has stock visuals. Local templates are held only for the current browser session. Catalog-based swaps remain experimental. Stock swaps remain experimental; the user confirmed that a replacement vehicle appears in-game in v1.1.4. Advanced visual sidecars and swaps between Pink Slip and normal vehicles are not supported. Save integrity does not prove that a donor renders correctly in-game. A global shop unlock is not implemented because the known override can break Blacklist progression; direct fitting and parts markers are separate from shop availability. Import and export have been tested with a real PC savegame. The new career features still require in-game validation. **Always keep a backup of your original savegame.**

## Credits & License

- Savegame format research: [sprintstate/nfs-mw-save-editor](https://github.com/sprintstate/nfs-mw-save-editor)
- Interface inspiration: [x07x08/nfsmw-save-editor](https://github.com/x07x08/nfsmw-save-editor)

NFSMW Studio is released under the GNU General Public License v3.0. This is an unofficial fan-made project and is not affiliated with Electronic Arts. All trademarks belong to their respective owners.
