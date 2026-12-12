<img width="1363" height="729" alt="Preview 1" src="https://github.com/user-attachments/assets/4a86a8d9-21f4-4d65-a855-2aef0193f95a" /># JX2 Resource Manager

**Current version · 4.0**  
**Platform · Windows x86**

JX2 Resource Manager is a desktop toolkit for browsing, previewing, extracting, and repacking JX game assets. It works with loose game files and PAK archives. Its built-in studios let you inspect maps, effects, and skill casts using assets from your game folder.

## Screnshot
<img width="1363" height="729" alt="Preview 1" src="https://github.com/user-attachments/assets/ec332904-8112-467a-a476-6c79d30bb226" />
<img width="1365" height="730" alt="Preview 2" src="https://github.com/user-attachments/assets/e146e026-2ab8-4b60-970d-e22ce1214fb6" />
<img width="1365" height="730" alt="Preview 3" src="https://github.com/user-attachments/assets/ee2e607e-509c-481c-abfa-03cc9b82a916" />
<img width="1365" height="730" alt="Preview 4" src="https://github.com/user-attachments/assets/4e2e8533-db1e-410a-b88b-807ccabc191b" />
<img width="1365" height="730" alt="Preview 5" src="https://github.com/user-attachments/assets/a720d30b-e207-41b9-9266-e94a09b2949a" />


## Free and PRO editions

PRO includes the Free tools and adds the editing and export workflows listed below.

| Tool | Free | PRO additions |
| --- | --- | --- |
| **Resource Browser** | Browse PAK archives and loose files. Search by resource ID or game-relative path, filter by file type, and preview supported sprites, textures, models, animations, effects, text, and audio. Extract selected entries, a whole PAK, individual sprite frames, or all sprite frames as PNG. | Same features. |
| **Batch Extractor** | Extract resources from a path list or PAK manifest. Keep the original folder structure when needed. | Enable **Decrypt** for configured encrypted resources during extraction. |
| **Pack Folder** | Create a PAK and its companion `.pak.txt` manifest from a folder. Choose **Fragmented SPR** or **Normal SPR** packing. | Same features. |
| **MTL Viewer** | Inspect materials, copy texture references, and extract referenced textures. | Same features. |
| **NPC Viewer** and **Equipment Viewer** | Browse assets, preview 2D sprites and available 3D models, and inspect animations and the 3D skeleton. | Export sprite assets and supported 3D models as GLB or 2D sprites. |
| **Map Extractor** | Open the dialog, browse map IDs and names, and inspect map rectangles and region counts. | Extract selected maps. Include sprite frames to create a `MapCoordinate.txt` file for Map Painter. |
| **Map Painter** | PRO required. | Rebuild map images from `MapCoordinate.txt`. Select the scale and layers, then save the result as PNG, JPG, or BMP. |
| **Map Studio** | Explore maps, toggle layers, and inspect map placements and Building lights. Preview edits in the viewport. | Save map edits, create or clone a map, and export map images, minimaps, original assets, or tiles, sounds, and coordinates. |
| **VFX Studio** | Browse skill and decoration effect catalogs. Open and preview `.3e` effects, inspect tracks, and make temporary edits. | Add or insert effect elements, import glTF or Blender models, save `.3e` effects, and export JSON or game assets. **Export Visible** writes a copy with every element visible. |
| **Skill Studio** | Browse skills and preview cast timelines with available characters, animations, effects, and audio. | Open an effect cue for editing. Export cast JSON with game assets or create a baked or editable Godot project. |

## Get started

1. Click **Open Folder** and choose your game or resource folder.
2. Click **Set Output** and choose where to save extracted files.
3. Select a loose file or PAK entry to preview it, or open one of the dedicated viewers or studios.

Game assets are read from your local files. Preview and export coverage depends on the assets available and the format variants the tool supports.

In the Free edition, use **Buy Pro Version** in the main window for purchase information.

## Contact

Email: rice_powder9@gmail.com  
Telegram: @rice_powder

## Download Free Version
https://github.com/ricepowder1/jx2resourcemanager/tree/main/Download

## Buy Pro Version

https://buymeacoffee.com/rice_powder/e/447005
