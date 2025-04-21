# Adding or editing languages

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
