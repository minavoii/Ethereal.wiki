## Importing 2D Textures

As Aethermancer uses pixel art, this means you should import your textures in the Unity Editor with the following settings:

-   Pixels Per Unity: `1`
-   Mesh Type: `Full Rect`
-   Filter Mode: `Point (no filter)`

## Bulk replacing sprites

You can easily overwrite many sprites by placing your images or asset bundles inside the `plugins\Ethereal\Sprites` directory.  
You can also use the `Sprites` API to load them at runtime from any other path.

Your directory or asset bundle should have the following folders inside:

-   `Actions`: uses the `_small` suffix when not hovered, and the `_cut` suffix when the monster isn't focused

-   `Artifacts`: uses the `_big` and `_small` suffixes for combat icons.

-   `Buffs`: this folder is also used for debuffs.

-   `Elements` uses the `_empty` and `_filled` suffixes for combat icons.

-   `Equipments` uses the `_rare` and `_epic` suffixes, with no suffix for the common item.

-   `Mementos`: both `Mandragora` or `Mandragora Memento` work.

-   `Traits`

-   `Types`

Inside of each folder, you should have an image named after what it aims to replace (e.g. `Water` for the element, `Schadenfreude` for Mephisto's trait, etc.).

Note that both underscore and spaces are valid (`Ancient_Blast_small` can be `Ancient Blast_small` or `Ancient Blast small`, etc.).

If you don't want to replace one type of icons (e.g. monster mementos), you don't need to include that folder.
