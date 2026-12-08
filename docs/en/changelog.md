# Release notes

## 1.1.0 (2026-12-08)

- New: event markers. Add named markers such as "hit" on the timeline. They stay on the same moment of the effect when you change a layer's start, time scale or offset, or the document fps.
- Sheet export now writes markers to the JSON `events` list.
- VfxPlayer now fires markers too, with the same On Event and EventFired callbacks as VfxSheetPlayer.
- Fixed: keyboard shortcuts now work right after opening the window, clicking the timeline or preview, or pressing Enter in a field, and Space no longer presses the last clicked button again.
- Fixed: the Loop and Flip X switches and long paths in the Open menu now display correctly in the Editor window.
- Existing documents open unchanged.

## 2026-11-04

- Removed the superseded uGUI authoring screen, widgets, scene builders and capture tools after the documented UI Toolkit migration. Session, adapters and game playback samples remain.

- Added the shared UI Toolkit Maker screen and an Editor window that works without Play Mode.
- Added project-asset export: Point-filtered, uncompressed multiple-sprite sheets, metadata, editable JSON/document assets and optional AnimationClips.
- Added portable PNG silhouette inputs for document-asset playback in both cached and LiveCore modes.
- Added a three-way document/sheet/Animator sample and package import checks for Unity 6000.0.47f1 on Windows.
- Simplified the customer Tools menu to Open Maker Window only. Removed the online documentation entries from Tools and the window tab menu; README/store documentation links and Inspector help remain. Development utilities are separated from the customer package.
- Moved the full manual to this MkDocs source. The package keeps a short README, product license and third-party notices. Documentation source preparation does not by itself indicate that hosting has been deployed.

See [requirements](dependencies.md) for the verified compatibility scope.
