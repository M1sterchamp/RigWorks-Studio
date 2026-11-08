<div align="center">

<img src="https://i.postimg.cc/KYFXw84N/taskbar.png" width="120" />

# RigWorks Studio

**BUILD IT. SEE IT. DRIVE IT.**<br />
See your Euro Truck Simulator 2 trucks and trailers in 3D, customise them outside the game, and send them straight back to your save. American Truck Simulator save editing is now in too, as an experiment.

[![Latest release](https://img.shields.io/github/v/release/M1sterchamp/RigWorks-Studio?include_prereleases&label=version&color=4f7cff&style=for-the-badge)](https://github.com/M1sterchamp/RigWorks-Studio/releases/latest)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsupervisions.elitecc.uk%2Frigworks%2Fdownloads&query=%24.download_count&label=DOWNLOADS&suffix=%20Latest%20Version&color=2ea44f&style=for-the-badge)](https://github.com/M1sterchamp/RigWorks-Studio/releases/latest)
[![Overall Downloads](https://img.shields.io/github/downloads/M1sterchamp/RigWorks-Studio/total?label=OVERALL%20DOWNLOADS&color=5266ff&style=for-the-badge)](https://github.com/M1sterchamp/RigWorks-Studio/releases)
![Status: beta](https://img.shields.io/badge/status-beta-f0883e?style=for-the-badge)
[![Discord](https://img.shields.io/discord/1554485297226715236?label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.gg/FmYvK2Uxwt)

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Linux via Wine](https://img.shields.io/badge/Linux-via%20Wine-FCC624?logo=linux&logoColor=black)
![Euro Truck Simulator 2](https://img.shields.io/badge/Euro%20Truck%20Simulator%202-supported-e8a33d)
![American Truck Simulator](https://img.shields.io/badge/American%20Truck%20Simulator-experimental-f0883e)
![Electron](https://img.shields.io/badge/Electron-44-47848F?logo=electron&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-r186-222222?logo=threedotjs&logoColor=white)
![Blender export](https://img.shields.io/badge/Blender-export-E87D0D?logo=blender&logoColor=white)
[![Issues](https://img.shields.io/github/issues/M1sterchamp/RigWorks-Studio?label=open%20issues&color=e67e22)](https://github.com/M1sterchamp/RigWorks-Studio/issues)
[![Stars](https://img.shields.io/github/stars/M1sterchamp/RigWorks-Studio?label=stars&color=f1c40f)](https://github.com/M1sterchamp/RigWorks-Studio/stargazers)

[**⬇️ Download**](https://github.com/M1sterchamp/RigWorks-Studio/releases/latest) · [**✨ Features**](#-features) · [**📸 Screenshots**](#-screenshots) · [**💬 Discord**](https://discord.gg/FmYvK2Uxwt)

<br />

<img src="https://i.postimg.cc/rs5CBMDF/render-day.jpg" width="100%" />

</div>

RigWorks Studio is a desktop app that reads the game's own files and rebuilds trucks and trailers exactly as the game defines them: every cab, chassis, part, paint job, light and interior.

- 🚚 **See your truck from your save** in 3D, in a photo studio or one of the game's own main-menu scenes.
- 🛠️ **Rebuild it** in the Save-Edit Builders: paint, parts, interior, engine and wheels, for trucks and trailers.
- 🎮 **Send it straight to the game** in two clicks, or import the one you're driving.
- 🎨 **Design your own skins and window stickers** for trucks and trailers: paint with brushes on the template or straight onto the 3D model, skin sideskirts, bumpers and other parts the game can't paint, and export them as local mods or as a paint job for the game's paint shop. *(Experimental)*
- 🇺🇸 **American Truck Simulator**: save editing for ATS trucks and trailers, including doubles, Rocky Mountain doubles and triples. *(Experimental)*
- 📦 **Export it as a 3D model** for Blender, game engines and other 3D software.

> [!NOTE]
> RigWorks Studio is a fan-made tool. It is not affiliated with or endorsed by SCS Software. You need your own copy of Euro Truck Simulator 2 or American Truck Simulator.

## 🚀 Getting started

**You need:** Windows 10 or 11 (64-bit), or Linux through Wine, and Euro Truck Simulator 2 or American Truck Simulator. DLCs you own are picked up automatically. **Blender** is optional, only for `.blend` and OBJ exports.

1. **Download** the installer from [Releases](https://github.com/M1sterchamp/RigWorks-Studio/releases/latest) and run it. On **Linux**, use the install script instead: see [Linux install](linux/LINUX-INSTALL.md).
2. **Open RigWorks Studio.** It finds the game through Steam and reads the game's archives directly. If it can't, set the game folder (the one containing `base.scs`) in **Settings** or with **Game…** in Render Mode.
3. **Pick your game** with the **ETS2 | ATS** switch at the top of the start page, then **pick what you want to do**. Switching game restarts the app.

<p align="center"><img src="https://i.postimg.cc/pTV27jKS/home.png" width="85%" /></p>

## ✨ Features

<details>
<summary><b>🎬 Render Mode</b>: your truck in 3D, with working lights, a photo studio and the game's own scenes</summary>
<br />

Rebuild a truck from your save and look around it. Paste its `vehicle_*_accessory` units or drop in a `.txt` file; add an owned trailer and it's hitched up with its cargo, lashing and plate. You can also browse every truck and trailer model in the game, and click any part for its name, price, icon and game files. A **build report** lists anything that couldn't be shown, such as parts from mods.

**Scene menu**

| Option | What it does |
|---|---|
| 📸 **Studio** | A car photo studio with a curved backdrop, softboxes and a turntable. Choose **Soft**, **Dramatic** or **High key** lights, a **White**, **Grey** or **Black** backdrop, a **glossy floor** and **turntable spin**. |
| ☀️ **Sky** | With the studio off, a **Dark** sky or a **Sunny** one with blue sky, warm sunlight and sky reflections on the paint. |
| 🏞️ **Showcase** | Parks your truck in a 3D scene from the game's main menu (see below). |
| 🖼️ **Background image** | Puts any picture of yours behind the truck. Screenshots include it, and it clears when the app closes. |
| 🪞 **Reflections** | A neutral studio setup or game-style reflections. Chrome always reflects like real chrome. |
| 🌙 **Night** · 🌧️ **Rain** | Working headlight beams in the dark; wet weather *(heavy on the graphics card)*. |
| 📐 **Grid** · 📍 **Attachment points** · 🚛 **Trailer** | Floor grid, the game's mount points, and show or hide the trailer. |

**🏞️ Showcase scenes** are the 3D sets from the game's own main menu, loaded from your game files with their lighting, baked shadows, reflections and animations: **Home at Last**, **Under the Bridge**, **Northern Lights**, **On Top of the World**, **Magic Time** and **Black Light Studio**.

| | |
|:---:|:---:|
| <img src="https://i.postimg.cc/d1WqK094/showcase-garage.png" /> **Home at Last** | <img src="https://i.postimg.cc/FRP9QKxW/showcase-northern-lights.png" /> **Northern Lights** |
| <img src="https://i.postimg.cc/85y1VCb4/showcase-bridge.png" /> **Under the Bridge** | <img src="https://i.postimg.cc/qRBkYK29/showcase-magic-time.png" /> **Magic Time** |

**💡 Working lights and animation**: headlights, high beams, tail and marker lights, rotating **beacons** and double-flash **strobes**, **brake lights**, **indicators** and hazards, the game's own **wiper** animations, and **turning wheels**.

**🧭 Getting around**: left-drag turns around the vehicle, right-drag moves the view and scroll zooms. The **XYZ view ball** in the corner jumps to a front, back, side or top view when you click an axis, or turns the view when you drag it. Inside the cab, the **Cab camera** panel moves the camera to where you want it. Every control is listed under **Controls**.

</details>

<details>
<summary><b>🛠️ Truck Save-Edit Builder</b>: paint, parts, interiors, engines and wheels</summary>
<br />

Start from any dealer truck in the game (browse by brand or search, e.g. `FH6 globetrotter 6x2`, and pick a chassis), or import your own from a code, a `.txt` file or straight from your save with **Import from game…**.

- 🎨 **Paint**: every paint job that fits the cab, sorted into **Colours**, **Metallic** and **Designs**, with a live colour editor where the paint allows it. Metallic paint has a clean, glossy flake finish.
- 🔧 **Parts**: click the pins on the truck to swap, fit or remove a part. Pins sit on the real part, cover both sides of paired parts and every light slot, and hide with <kbd>P</kbd>. Tick **Inside the cab** for pins on the interior items too.
  - The **part picker** lists parts made for your truck first. **Show all** adds parts that may not fit (marked ⚠️ with why), and **Other truck brands** borrows parts from other trucks.
  - ➕ **Add as an extra part** stacks a second part on the same pin. Only the part you picked is added, not the extras another truck would bring with it.
  - **+ Add any part…** fits any part to any slot, from this truck or others, even where there's no pin.
  - **+ Add part by code…** fits parts straight from their save-edit code or `data_path`, several at once.
  - 💡 Fit any light in the game to a light slot, and 🖌️ paint individual parts, with ⭐ favourite colours.
- 🛞 **Wheels**: a change goes on both wheels of the axle; tick **Change every axle** and rims, hubs, nuts, covers and their paint go on every wheel. Hubs, nuts and covers follow the rim's offset, and only matching ones are listed.
- 🪑 **Interior tab**: every interior for the cab, left- or right-hand drive, with prices. Picking one moves the view inside and shows it in full detail.
- ⚙️ **Core parts and performance**: change the chassis, cab, engine, transmission and headlights, from this truck or others. The **Performance** panel draws the engine's torque and power curves and shows horsepower, torque band, displacement, gears, retarder, final drive, engine speed at 85 km/h and top-gear speed.
- 🤝 What the game adds automatically is added for you (for example, camera mirrors bring their cab screens).
- 🧾 **DLCs needed**: a list in the top right shows every DLC the parts on your truck come from, so you know what a player needs to drive it. Hover over a DLC to see which parts need it.
- ↩️ **Undo** (<kbd>Ctrl</kbd> + <kbd>Z</kbd>) for every change, and **Save-edit code…** to copy or save the whole truck for **Project-ALM** and other save editors.
- 💾 **Save project…** keeps your build as a `.rws` project file. Pick **Open project…** on the start page to carry on later.

<table><tr>
<td><img src="https://i.postimg.cc/HxWpKMbK/interior.png" /><p align="center"><b>Interior tab</b></p></td>
<td><img src="https://i.postimg.cc/pT02tdBk/performance.png" /><p align="center"><b>Engine performance</b></p></td>
</tr></table>

</details>

<details>
<summary><b>🎮 Export to game and import from game</b>: no copying and pasting</summary>
<br />

1. Build your truck or trailer, then click **Export to game…**.
2. Pick the **profile** and **save**, listed by the names you see in game.
3. Click **Export to game**, then load that save in ETS2.

**Import from game…** in the truck or trailer dealer does the reverse: it loads the truck you're driving, or the trailer hooked to it, with its paint, parts and plate. Importing only reads the save.

- 💾 **A backup is made first**, every time. **Show backup** opens it, and the last 10 backups of each save are kept.
- 🎮 If the game is open, load the save from its menu after exporting, and don't save over it from the running game.
- 📁 Profiles are found in your game's `Documents` folder, both local and **Steam Cloud** profiles. If yours are elsewhere, set the profiles folder in **Settings**.
- ☁️ **Steam Cloud profiles**: close **Steam and the game completely** before exporting (in Steam: Steam menu → Exit), so Steam doesn't overwrite or break the save. On Linux, untick **Use Steam Cloud** on the profile in game, export, then tick it again. Turning Steam Cloud off for the profile is the simplest fix.
- 🌍 **Region unlock** *(trailers)* lets the trailer be used in every country (or state in ATS), not just where the game normally allows that combination, like HCTs and doubles.

> [!WARNING]
> Exporting **replaces your currently active vehicle** in that save: a truck replaces the truck you're driving, and a trailer replaces the trailer hooked to it (and any behind it).

<p align="center"><img src="https://i.postimg.cc/7LY3MD7x/export-to-game.png" width="85%" /></p>

</details>

<details>
<summary><b>🚚 Trailers and cargo</b>: doubles, B-doubles, custom sets, loads, lashing and plates</summary>
<br />

The **Trailer Save-Edit Builder** works like the truck one: pick an owned trailer at the dealers or import yours, change its paint and parts, load it, and export it or take the code.

- 🔗 **Combinations**: single, **double**, **B-double** or **HCT**, as the game's trailer shop offers them. Switch between **Trailer 1 · Dolly · Trailer 2** to edit each unit.
- 🧩 **Build custom set…** hitches trailers and dollies of any make together, up to **B-triples** and **drawbar triples**, with a preview of each trailer as you hover over it. Each unit is checked against the coupling in front. **Bypass 3 unit max** allows longer sets, but they may not behave in game and won't work on TruckersMP. *(Not sold by the game's shop, so at your own risk.)*
- 📦 **Cargo**: the green pin opens every load the game can show, each with a picture. Choose how many, **Copy to all** trailers, and tick **Real weight** to make it count in game. Select one for its mass, volume, pay rate, ADR class and more.
- ⛓️ **Lashing** with the game's own straps, chains, ratchets, binders and hooks, plus tie-down rings on lowbeds.
- 🔖 **Licence plates** on every trailer (`AB12 CDE|uk`), and **ADR plates and diamonds** on dangerous goods.
- 📋 The **save-edit code** has one linked unit per trailer or dolly; give it your trailer's ID and `trailer_definition` and it slots straight into `game.sii`.

<p align="center"><img src="https://i.postimg.cc/tR33LWq6/cargo-combination.png" width="85%" /></p>

</details>

<details>
<summary><b>🎨 Truck and Trailer Skin Makers</b> <i>(Experimental)</i>: design and paint skins and window stickers for your own truck or trailer, sideskirts and bumpers included</summary>
<br />

Design a skin on the game's own template for a truck or trailer, with a live 3D preview, and export it as a zipped local mod or as a paint job mod for the game's paint shop.

- 🖼️ Layers of **images**, **text**, **gradients** and **shapes** over a background colour, with snapping, zoom, undo and redo.
  - **Shapes**: stripes, rectangles, circles, triangles and **custom shapes** you draw point by point, with smoothing, rounded corners, slant and outlines. They can be moved and stretched like any other layer.
  - **Text** with your own fonts (**Load font…**), bold, shadow and outline. **Gradients** can be linear or radial, and you can save your favourites.
  - **Pictures** can be tinted and have their brightness, contrast, saturation, hue and blur changed, and **Remove background** cuts out a solid colour.
  - Every layer has opacity, **blend modes** and **Glow**, which makes it light up in game. Pick **Soft**, **Normal** or **Bright** glow when you export.
  - Select several layers to move, scale, turn, **align** and **space** them together. Copy and paste works between surfaces, and **Mirror to other side** copies a layer onto the opposite side of the vehicle.
- ✂️ **Crop pictures** by dragging a box over them with **Crop…**, or by exact percentages, and **Uncrop** to get the whole picture back.
- 🌫️ **Background opacity**: lower it to let the truck's own paint show through wherever nothing is drawn. This works in game too.
- 🧭 The **template** shows where each part of the vehicle sits, labelled front, back, left and right; a **test pattern** checks how it wraps.
- ↕️ **Resizable canvas**: narrow templates get a handle under the canvas. Drag it down to make the canvas taller, so there's more room when you zoom in. Double-click it to reset.
- 🔍 **High resolution** works on and exports skins at twice the size, for sharper pictures, text and paint.
- 📥 **Import paint job…** loads an existing paint job mod (a `.scs` file or a Steam Workshop mod) onto the template as a layer, so you can build on it and export it as a local-mod skin. You can also drop images, skin mod zips or saved designs straight onto the window.
- 💾 **Save project…** and **Open…** to keep working later. **Export skin image…** saves the texture alone, **Export all skin images…** saves every surface (cab, chassis, extra parts…) into one folder as DDS or PNG, and **Export local mod…** makes the finished mod. Extract it into your game's `Documents` folder and attach it with Project-ALM. Local mods work on TruckersMP too.
- 🏪 **Export Paint Job Mod…** makes a real `.scs` mod that adds your design to the game's paint shop, with your own name and price. Put it in your `mod` folder, tick it in the Mod Manager, and buy it at a service shop like any other paint job.

**🖌️ Paint with brushes.** Pick **Brush** (<kbd>B</kbd>) or **Eraser** (<kbd>E</kbd>) and paint on the template, or **straight onto the truck in the 3D view**.

- Five brush tips: **Round**, **Square**, **Marker** (follows the stroke), **Spray** and **Chalk**, with size, hardness, opacity, flow and smoothing.
- **Pen tablet pressure** can control the size and opacity.
- **Mirror to other side** paints the same stroke on the other side of the vehicle at the same time.
- **Stay inside panel** keeps each stroke on the panel it starts on, so paint can't spill onto the next one.
- **String pull** steadies the brush for clean lines and curves.
- Hold <kbd>Shift</kbd> and drag to turn the vehicle (or move the zoomed template) instead of painting. Every shortcut is listed under **Controls** in the top bar.

<p align="center"><img src="images/skin-brush.png" width="85%" /></p>

**🪟 Window Stickers** puts stickers on just a truck's windows, without painting the rest of it, and exports them as their own local mod. The stickers show from outside and, on cabs with a windscreen set mount, from inside the cab too.

**🚚 Skin your own truck or trailer, not just the cab.** The game's paint templates only cover the cab. RigWorks Studio can skin the rest of your vehicle too:

1. **Use my truck…** (or **Use my trailer…**) loads your own vehicle from its save-edit code or straight from your game, so the skin is made for its exact parts.
2. **Extra parts** lists the parts the game can't paint: sideskirts, bumpers, fenders, the tank, chassis covers, mirrors, door handles, sun visors, grilles *(highly experimental)* and more. Tick the ones you want.
3. Each ticked part gets **its own tab and texture**, with a template made from your truck's part. The panels people actually see get most of the space, labelled left and right, so designs come out sharp.
4. Export, and the extra parts go into the same mod as the cab.

| | |
|:---:|:---:|
| <img src="https://i.postimg.cc/Gmp4fHnf/skin-extra-parts.png" /> **Extra parts, with a generated sideskirt template** | <img src="https://i.postimg.cc/htGXYfRN/skin-in-game.png" /> **The skinned sideskirt in game** |

> [!NOTE]
> A skin built from your own truck **only fits that exact truck setup**. Changing a skinned part, or the parts the skin hangs on, means exporting it again. The holes in grilles and meshes stay see-through and can't be painted over.

> [!CAUTION]
> Local modding is **highly experimental** and may be removed in a future update if it causes too many issues. Install the mod before you load the truck.

<p align="center"><img src="https://i.postimg.cc/DZf2DG1M/skin-maker.png" width="85%" /></p>

</details>

<details>
<summary><b>📦 Exporting 3D models and pictures</b></summary>
<br />

| Format | What you get | Needs Blender? |
|---|---|:---:|
| **`.glb`** | The whole model and its textures in one file, for Blender, Windows 3D Viewer, game engines and more. | ❌ |
| **`.blend`** | A Blender file with textures packed inside. | ✅ |
| **OBJ (baked textures)** | One mesh with all colours baked into up to 5 textures (2048–8192, `.png`, `.tga` or `.tif`), glass kept separate. | ✅ |

Exports save what's shown, with its current look, variant and paint. Tick **Include the full interior** to take the detailed cab interior with it.

🖼️ **Screenshot** saves the view at **2× window size, 4K or 8K**, including any background image or showcase scene, and 🖥️ **Fullscreen** gives a clean look at your truck.

</details>

<details>
<summary><b>🇺🇸 American Truck Simulator</b> <i>(Experimental)</i>: save editing for ATS trucks and trailers</summary>
<br />

Switch the start page to **ATS** and the app restarts with your American Truck Simulator install and profiles.

- 🛠️ The **Truck** and **Trailer Save-Edit Builders** work as they do in ETS2: dealer trucks and trailers, paint, parts, interiors, engines, wheels, cargo, **Export to game** and **Import from game**.
- 🔗 ATS combinations: **doubles**, **Rocky Mountain doubles**, **triples** and **lowboy doubles**. Custom sets use the couplings the game's own trailer setups allow.
- 🌍 **Region unlock** lets a combination be used in every state.

> [!NOTE]
> ATS support is new and hasn't been fully tested yet. **Only save editing is available in ATS for now**: Render Mode, the Skin Makers and projects are ETS2 only.

</details>

<details>
<summary><b>🧪 Beta features</b>: modded parts and TruckersMP items in the save editor</summary>
<br />

These are switched on with **Beta access** on the start page and set up in **Settings**. Beta features are unfinished: they may change, break or be taken away in an update.

- 🧩 **Modded content**: use parts, paint jobs, wheels and tyres from your mods in the save editor. Choose the mods from one of your profiles, every installed mod, or none. The base game always comes first, and modded trucks and trailers aren't added. A save edit that uses them only works with those mods active.
- 🚛 **TruckersMP items**: adds the accessories, paint jobs and wheels from your TruckersMP install to the save editor, under **TruckersMP items…** in the Parts tab. They only work when you play on TruckersMP, not in singleplayer. Items TruckersMP keeps for its staff are hidden.

</details>

<details>
<summary><b>🧩 Other features and good to know</b></summary>
<br />

- ⚡ **Fast loading**: part lists are remembered after the first run, models load on several CPU threads, and changing one part only rebuilds that part.
- ⚙️ **Performance settings**: **3D quality**, a **frame rate limit**, slowing down while the app isn't the active window, a **frame rate counter**, the **graphics card** for the 3D view and how many **CPU threads** load models. Screenshots always use the highest quality.
- 🖼️ **Make it yours**: pick your own **start page background** (with darken and blur), and turn the menu sound effects on or off.
- 🐧 **Linux** through Wine, with an [install script](linux/LINUX-INSTALL.md). The app finds your game and profiles and updates itself, like on Windows.
- 🔄 **Automatic updates**, with a **changelog** on the start page.
- 🎮 **Discord Rich Presence** shows what you're working on.
- 🔒 **Usage data** is a random install ID and your app and Windows versions, so active users and installs can be counted. Nothing about you or your saves is sent ([privacy details](https://rigworks.app/privacy.html)). Turn it off in **Settings → Privacy**.
- 🗒️ **Log files** are one click away on the start page, for bug reports.
- 💛 **Supporters Wall** on the start page, next to a **Support me** button for [Buy Me a Coffee](https://buymeacoffee.com/rigworksstudio).
- 🧩 **Mods**: outside the modded content beta, mod parts aren't used. Render Mode lists them in the build report instead. Parts are only available from DLCs you own.
- 🚧 **Fleet Management** is coming in a future update.

</details>

## 📸 Screenshots

<details>
<summary><b>Show all screenshots</b></summary>
<br />

| | |
|:---:|:---:|
| <img src="https://i.postimg.cc/rs5CBMDF/render-day.jpg" /> **Render Mode** | <img src="https://i.postimg.cc/wMDcCg1B/render-night.jpg" /> **Night, lights on** |
| <img src="https://i.postimg.cc/63kNRF23/studio.png" /> **Photo studio** | <img src="https://i.postimg.cc/d1WqK094/showcase-garage.png" /> **Showcase: Home at Last** |
| <img src="https://i.postimg.cc/NFR73BKt/dealer.jpg" /> **Truck dealer** | <img src="https://i.postimg.cc/2ynFsr1z/paint.jpg" /> **Paint jobs** |
| <img src="https://i.postimg.cc/x8LywnXf/parts.jpg" /> **Parts and pins** | <img src="https://i.postimg.cc/LX4H7Pj0/chrome.png" /> **Chrome parts** |
| <img src="https://i.postimg.cc/HxWpKMbK/interior.png" /> **Interior tab** | <img src="https://i.postimg.cc/pT02tdBk/performance.png" /> **Engine performance** |
| <img src="https://i.postimg.cc/VvXBxmJ1/interior.jpg" /> **Inside the cab** | <img src="https://i.postimg.cc/DZf2DG1M/skin-maker.png" /> **Truck Skin Maker** |
| <img src="https://i.postimg.cc/Gmp4fHnf/skin-extra-parts.png" /> **Skinning extra parts** | <img src="https://i.postimg.cc/htGXYfRN/skin-in-game.png" /> **A skinned sideskirt in game** |
| <img src="images/skin-brush.png" /> **Painting with brushes** | |
| <img src="https://i.postimg.cc/7LY3MD7x/export-to-game.png" /> **Export to game** | <img src="https://i.postimg.cc/0NWpV3dR/import-from-game.png" /> **Import from game** |
| <img src="https://i.postimg.cc/QxjQsCCb/trailer-dealer.png" /> **Trailer dealer** | <img src="https://i.postimg.cc/8PTRDcc4/trailer-set-builder.png" /> **Custom trailer sets** |
| <img src="https://i.postimg.cc/tR33LWq6/cargo-combination.png" /> **A loaded double** | <img src="https://i.postimg.cc/sD3Yyxx5/cargo-overview.png" /> **Cargo and its details** |
| <img src="https://i.postimg.cc/RVv79hhZ/cargo-machine.png" /> **Machines on a lowbed** | <img src="https://i.postimg.cc/15yGPXXz/cargo-container.png" /> **Containers** |
| <img src="https://i.postimg.cc/gkGVdjjV/lashing-straps.png" /> **Straps and ratchets** | <img src="https://i.postimg.cc/yY7mBxxh/lashing-chains.png" /> **Chains and binders** |
| <img src="https://i.postimg.cc/NfQ6YFFm/hazard-plates.png" /> **Hazard and licence plates** | <img src="https://i.postimg.cc/BvQTcsDG/settings.png" /> **Performance settings** |

</details>

> [!IMPORTANT]
> Always **back up your save** before editing it. **Export to game** makes its own backup each time, but a copy of your own is still worth having.

> [!CAUTION]
> We take no responsibility for anyone whose save edit gets them banned from a multiplayer network.

<div align="center">
<br />

**Made for the ETS2 and ATS community** 🚛💨

</div>
