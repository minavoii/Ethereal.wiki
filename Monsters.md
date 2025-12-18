Please take a look at the [`Monsters` example](https://github.com/minavoii/Ethereal/tree/main/examples) to create custom monsters.  
The [asset bundles](https://github.com/minavoii/Ethereal/wiki/Asset-Bundles) contain simple animations created from spritesheets.  
Currently, you should not manually add the spritesheet itself to the bundle to avoid any issue when calling `Sprites.LoadAllFromBundle()`. See the [example](https://github.com/minavoii/Ethereal/blob/main/examples/Monsters/src/Monsters/WaterWheel.cs#L24C1-L47C89).

The spritesheet for its shifted variant must however be manually included, and have the "\_Shifted" suffix.
