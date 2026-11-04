# Dependencies and Compatibility

The supported baseline is **Unity 6 (6000.0)**, tested on **6000.0.47f1 on Windows** in Built-in (with no URP installed) and URP 17.0.4. Later Unity 6 versions, HDRP, other platforms and macOS font fallback have not been verified. Unity 2022.3 and earlier are not supported or tested.

Install these official Unity Registry packages before importing the unitypackage:

| Package | Version | Why |
| --- | --- | --- |
| Unity UI (`com.unity.ugui`) | 2.0.0 | Labels and event indicators in the RuntimePlayers sample |
| 2D Sprite (`com.unity.2d.sprite`) | 1.0.0 | Public Sprite Editor Data Provider APIs for multiple-sprite slicing |

Use Package Manager's **Add package by name** where necessary. Required built-in modules include animation, image conversion, JSON serialization, UI and UIElements. These are normally enabled in a Unity desktop project. Verification starts with a new Unity-created project and adds the required packages; it does not copy the development project's Library or full Packages manifest.

Universal RP (`com.unity.render-pipelines.universal`) **17.0.4 is optional**, only for `Samples/URP`. Authoring/export and VfxPlayer/VfxSheetPlayer do not require it. On first installing URP, Unity may issue its own Global Settings creation notice during dependency setup, before importing the product.

## Demo render pipeline

`Samples/AssetStoreDemo/AssetStoreDemo.unity` uses `Sprites/Default` with a standard camera and was tested in Built-in and URP. The package does **not** silently change your project's GraphicsSettings, input configuration, scenes or Package Manager manifest.

Open the basic AssetStoreDemo and enter Play Mode. Left: cached document rendering; center: exported sheet; right: exported AnimationClip through Animator.

`Samples/URP/RuntimePlayers.unity` is an optional URP-only pixel-camera/marker-event example. Its camera wrapper, materials and settings are confined to `Samples/URP`; the wrapper assembly is disabled when URP is absent. Use an existing URP 2D project, or explicitly assign `Samples/URP/Settings/MakerURP.asset` in Graphics/Quality settings. Without URP, this optional scene has missing components and unavailable/pink materials; do not use it as a Built-in demo. HDRP has not been verified. The editing window's CPU renderer is independent of scene lighting.

## Fonts and runtime costs

Maker UI text uses dynamically generated TextCore SDF assets from the bundled Geist fonts. Korean fallback uses an installed Malgun Gothic or Apple SD Gothic Neo font when available. OS fonts are not bundled. If Geist cannot be loaded, the host attempts Unity's built-in runtime font.

Document cache mode bakes frames when loading and allocates texture/frame storage up front. The default cache budget is 128 MiB per player; increase it deliberately or use baked sheets/LiveCore. LiveCore can allocate during procedural rendering. This is not a claim of zero-allocation rendering for every effect.

## Package contents

Included: Core, Session, Runtime, MakerUI, project exporter, file picker and playback Inspector, content presets/fonts and samples. The package's Documentation folder contains only README.md, LICENSE.md and Third-Party Notices.txt; the full manual is maintained as this site's source.

Excluded: development JavaScript/reference checkout, CLI tools, renders/logs, tests, capture/build/verification tools, source project settings, and the deferred standalone app. The old uGUI authoring panels and scene have been removed after the UI Toolkit migration; historical comparison images remain development evidence. The Session subfolder is included even though its development path is under Maker. uGUI is still required by the RuntimePlayers sample HUD.
