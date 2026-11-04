# Pixel VFX Maker

Build pixel effects from editable documents inside Unity. Choose a preset, adjust shape, color and timing, combine layers, preview, then export project-ready assets. The Editor window works without Play Mode.

![Pixel VFX Maker Editor window](assets/images/maker.png)

## Start here

1. Check the [tested requirements and URP demo setup](dependencies.md).
2. Open **Tools > Pixel VFX Maker > Open Maker Window**.
3. Follow the [quick start](quick-start.md) to edit and export an effect.
4. Try the [samples](samples.md) or integrate a [runtime player](runtime.md).

The editable VFX document is the source. Sprite sheets, metadata JSON and optional AnimationClips are generated results. The preview and export share the same pure C# Core renderer. Effect references have stable string IDs and explicit implementation versions.

The shipped library contains 232 registered effects and 12 built-in layer combinations. Character posing, rigs and character-linked actions are outside the product's scope. The Unity Asset Store edition is the tested authoring target; a Steam standalone release is not included.

Open this manual from the package README, the store description or an Inspector help button. The only customer menu command is **Tools > Pixel VFX Maker > Open Maker Window**. [Support and licenses](support-license.md) includes the support destination and original author credits.
