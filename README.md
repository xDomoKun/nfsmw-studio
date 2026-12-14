# NFSMW Studio

**Version 1.1.0 — Garage Update**

NFSMW Studio is a free, browser-based savegame editor for **Need for Speed: Most Wanted (2005)**. Inspired by the Rockport Police Department's in-game database, it lets you manage your career, customize vehicle performance and edit pursuit statistics through a retro police terminal interface.

No installation, account or server required. All savegame processing takes place locally in your browser.

## Features

- **Profile:** Edit your profile name and cash balance.
- **Blacklist:** View your current rank and recorded bounty.
- **Garage & My Cars:** Browse saved vehicles, change your active career car, replace a selected vehicle with a model from the catalog (experimental), or copy a complete vehicle build from another validated PC save/ZIP. Existing garage slot and pursuit statistics are retained.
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

## Compatibility

- Need for Speed: Most Wanted (2005), PC version 1.3.
- Valid MC02 savegames with a file size of 63,596 bytes.
- Modern web browsers; no additional dependencies required.
- Standard ZIP archives (stored or Deflate compression), up to 50 MB. Encrypted, split and ZIP64 archives are not supported. Compressed ZIPs require browser support for `DecompressionStream` with `deflate-raw`.

Console versions, Most Wanted (2012) and unsupported modified save formats are not supported. The current release does not support adding or removing cars, editing individual visual customization or changing story progression. Direct model replacement is experimental: old visual indices may be incompatible with the new model; use a genuine donor vehicle where possible. A global shop unlock is not implemented because the known override can break Blacklist progression; direct fitting and parts markers are separate from shop availability. Import and export have been tested with a real PC savegame, but in-game validation is still pending. **Always keep a backup of your original savegame.**

## Credits & License

- Savegame format research: [sprintstate/nfs-mw-save-editor](https://github.com/sprintstate/nfs-mw-save-editor)
- Interface inspiration: [x07x08/nfsmw-save-editor](https://github.com/x07x08/nfsmw-save-editor)

NFSMW Studio is released under the GNU General Public License v3.0. This is an unofficial fan-made project and is not affiliated with Electronic Arts. All trademarks belong to their respective owners.
