## Adding or editing languages

You will find a `template.json` file inside the `plugins\Ethereal\Locales` directory.

If you cannot find the `Ethereal` directory, please run the game with the Ethereal mod at least once.

You can copy the template file and start editing from there.

⚠️ Do NOT directly edit the template, it will be overwritten on every game update.

Localisation files should have the following properties:

-   `Name`: the language's name.  
    If a language with the same name is found, it will be edited.  
    Otherwise, a new language with this name will be created.

-   `Code`: the language code identified (LCID).  
    By default, `en-US`.

-   `GameVersion`: the version of the game this was made for.  
    Currently, this is only used as a visual indicator for players and modders.

-   `Addon`: if you are trying to edit an existing language, set this to `true`.  
    It will signal the API to load this file last (in chronological order of all addons).  
    While this may not matter much for the game's supported languages, it helps prevent overwriting another custom language made by yourself or another modder.

-   `Localisations`: a dictionary of localisation ID and their text.  
    This can easily be found in the template file.  
    Note: you can safely remove the text with ID `-1`: its text is aimed at modders, and is not visible in-game.

The `Localisations` property doesn't have to include everything.  
You can only include the text you will change.

If you are editing another language and not creating a new one, you should only include the entries that you changed.

## Custom fonts

Some languages use non-latin characters that aren't supported by the game.  
To work around this, you can include your own fonts inside the `plugins\Ethereal\Fonts` directory.

Import your ttf/otf file in the Unity editor, then open `Window > TextMeshPro > FontAssetCreator`.  
When asked, choose `Import TMP Essentials`.

Use the following settings:

-   Sampling Point Size: 90
-   Padding: 9
-   Atlas Resolution: should be large enough, 4096 x 4096 should work
-   Character Set: Custom Characters
-   Custom Character List: list all your characters here
-   Render Mode: SDF

You can now generate and save the font atlas.  
Then, add the font to an asset bundle as [explained here](https://github.com/minavoii/Ethereal/wiki/Asset-Bundles).
