# FAQ

## Do I need Play Mode to edit?

No. Open **Tools > Pixel VFX Maker > Open Maker Window**. The sample scenes and game runtime players use Play Mode.

## Where does Export save files?

Select an existing folder inside this project's `Assets/` directory. Each export creates a new, uniquely named subfolder. External folders and linked/junction folders are rejected. The exported source document does not replace the open document's Save action. See [generated file types](quick-start.md#export-project-assets).

## Are Origin, Grid, Body and motion-path dots exported?

No. These are preview overlays. Exported PNGs contain the effect. Custom PNG silhouette inputs are copied next to the editable JSON and embedded in the document asset so runtime asset playback does not need the original file.

## Why does the preview use integer zoom?

Each effect pixel should cover a whole number of screen pixels. Fit chooses a whole-number zoom, and Point filtering preserves the pixel art. UI text uses TextCore SDF fonts independently. For game integration, keep imported texture compression and mipmaps disabled as configured by the exporter, and use a suitable camera/PPU setup.

## Which playback method should I choose?

Use `VfxPlayer` for document-based playback, `VfxSheetPlayer` for baked PNG/JSON, or the exported AnimationClip with an Animator and SpriteRenderer. Cached document playback allocates/bakes up front and has a memory budget; LiveCore can allocate while rendering. See the [runtime guide](runtime.md) and [samples](samples.md).

## Why is an exported animation a fraction longer than the source?

AnimationClip length is `frameCount / fps`. For a fractional document duration, the last frame is kept for its full frame interval. The difference is less than one frame. See [runtime timing](runtime.md#sheet-playback).

## Why are there fewer Tools menus in the package?

The customer package exposes only Open Maker Window. Documentation links are in the package README and store description; Inspector help links remain. Runtime-host creation, sample rebuild and package/capture tools are development utilities and are excluded from the package. Legacy uGUI authoring tools have been removed. In the development repository, menu commands live under **Tools > Pixel VFX Maker > Development**.

## Does the package configure my project automatically?

No. It does not silently change GraphicsSettings, input setup or Package Manager dependencies. Follow [requirements and setup](dependencies.md). Built-in/HDRP demo compatibility, other Unity versions and macOS behavior have not been verified.

## Are the effects tied to characters or a rig?

No. Body-dependent effects accept silhouette geometry; the package does not include character posing or acting/rig integration. Built-in Moves are layer combinations rather than a character animation system.
