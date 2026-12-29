# ZyntraToolKit 2.1
Create Faster. Work Smarter. For After Effects 2025+ on Windows.

## Install or upgrade
1. Close After Effects.
2. Run enable-debug-mode.reg once.
3. In %APPDATA%\Adobe\CEP\extensions\, delete the old com.caperedxts.toolkit folder, then copy in com.zyntra.tools.
4. Window > Extensions (or Extensions (Legacy)) > ZyntraToolKit.

The manifest keeps the original extension ID, so never leave both folders installed.
For Save frame, enable Preferences > Scripting & Expressions > Allow Scripts to Write Files and Access Network.

## Limits
- Not yet run inside After Effects.
- Save frame uses saveFrameToPng, which Adobe does not document.
- Presets do not overwrite existing keyframes or expressions.
- Text split: horizontal point text only.

## Not built
Text styles (Chrome, Metallic, Outline, Gradient), Glass effects, Bounce Out and Smooth Follow expressions, Loop Out variants beyond cycle and ping-pong, Anticipate/Bouncy/Spring/Elastic keyframe curves (the last three are expressions), Bounce Rotate and Character Disappear, live animated previews, magnetic and compare components.

## Test checklist (pending in After Effects)
- [ ] Every Tools button with no comp, no selection, a valid layer, a locked layer
- [ ] Easing and expressions on 1D, 2D and spatial properties
- [ ] Entrance, exit, transition and text presets
- [ ] Split (3 modes, centered multiline), Sync to beats, Organize
- [ ] Undo, panel restart, narrow panel

## Update: utility grid and preset workspace
- Presets tab: list, live browser preview, parameters, Apply. Double-click a preset to favorite it. Previews approximate After Effects rendering.
- Align buttons move 2D, unparented layers without position keyframes, relative to the composition.
- Also to test: every preset, the six align buttons, expression-selector text presets.

## FFX Library (2.2)
Put .ffx files (subfolders become categories) in Documents\ZyntraToolKitPresets, then click Refresh. Enable Allow Scripts to Write Files and Access Network.
Presets are applied one layer at a time. After Effects may silently ignore a preset that does not fit a layer type.
New solid, shape, text, camera, null and adjustment layers take the selected layers' in and out points.

Test: save an animation preset into the folder, Refresh, select two layers, Apply to Selected, then Ctrl+Z once. Fill two slots and Apply all slots. Try no selection, a locked layer and a deleted preset file. Select a short layer and click ADJ.
