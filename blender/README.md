# Blender files

Use these files to create your own 3D renders of Go Deep characters and items. They're great for video thumbnails: pose a Yeep, frame the shot, render it, then add your title in the [Yeeps Stone](../fonts/README.md) font with the [Go Deep logo](../brand/logos/README.md) on top. See [Getting started](#getting-started-your-first-render) below for a step-by-step guide.

Saved in Blender 5.1. Keep these files and the `Textures/` folder together in the same layout: the files link to each other and to the textures by relative path, so moving one breaks the links.

| File | What it is |
| --- | --- |
| `GoDeepBlender_SimpleRenderExample.blend` | Start here: a simple scene set up for rendering |
| `GoDeepBlender_KeyArt.blend` | The official key art scene |
| `GoDeepBlender_AvatarSource.blend` | Player avatar |
| `GoDeepBlender_SourceItems.blend` | A limited set of in-game items |
| `GoDeepBlender_SourceMaterials.blend` | Shared materials used by the other files |

`Textures/` holds the opaque and transparent material textures, avatar textures and the global color palette.

## Getting started: your first render

### 1. Install Blender

Blender is free. Download it from [blender.org/download](https://www.blender.org/download/) and install it like any other app. These files were saved in **Blender 5.1**, so use version 5.1 or newer. Older versions may not open them correctly.

### 2. Download the files

Download this repo (green **Code** button on the main repo page, then **Download ZIP**) and unzip it. Keep the `blender/` folder exactly as it is, with the `.blend` files and `Textures/` side by side, so the materials and textures stay linked.

### 3. Open the simple scene

In Blender, choose **File → Open** and pick `GoDeepBlender_SimpleRenderExample.blend`.

To see exactly what the camera will capture, hover over the 3D view and press **Numpad 0** (or use **View → Cameras → Active Camera**).

### 4. Render

Choose **Render → Render Image** (or press **F12**).

<img src="guide-images/render-menu.png" alt="Blender's Render menu with Render Image selected" width="235">

A **Blender Render** window opens and the image builds up. This can take a few seconds to a few minutes, depending on your computer. The checkered area is transparent background.

<img src="guide-images/render-window.jpg" alt="The Blender Render window showing a finished render of a Yeep" width="700">

### 5. Copy or save your render

In the Blender Render window, open the **Image** menu and choose one of these:

- **Copy** puts the render on your clipboard, so you can paste it straight into your thumbnail or video editor.
- **Save As** saves it as a file. Pick **PNG** as the file format to keep the transparent background.

<img src="guide-images/image-copy-menu.png" alt="The Image menu in the Blender Render window with Copy selected" width="234">

That's it. Paste or drop the image into your video editor, or use it as a background or thumbnail.

## Make your own scenes

The simple scene is a starting point. Once you've made your first render, try building your own shots with the other files.

### Bring in items

`GoDeepBlender_SourceItems.blend` has a set of in-game items you can copy into the simple scene:

1. Open `GoDeepBlender_SourceItems.blend`, click an item to select it and press **Ctrl+C** (**Cmd+C** on a Mac) to copy it.
2. Open `GoDeepBlender_SimpleRenderExample.blend` again, hover over the 3D view and press **Ctrl+V** (**Cmd+V**) to paste it in.
3. Move, rotate and scale the item until it sits where you want, then render.

### Ideas to try

- **A single item on its own:** hide the character, frame just the item and render it on a transparent background. That's ready to drop straight onto a thumbnail.
- **An item in hand:** place the item in the character's hand and pose the hand around it.
- **A posed character:** pose the character with the item, mid-action or showing it off.
- **A bigger scene:** copy another character from `GoDeepBlender_AvatarSource.blend` the same way, and build a scene of your own.

Tip: save your scene under a new name inside the `blender/` folder (**File → Save As**), so the textures stay linked and the original example stays untouched.
