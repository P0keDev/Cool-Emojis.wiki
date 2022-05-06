Custom Minecraft emojis require a resource pack defining the emojis you want, as well as a config file telling the mod what the emojis are and what their names should be. Cool-Emojis makes it easy to generate both of these things, using whatever emojis you would like.

## Setting up your emojis

Create a folder in your server's `.minecraft` server called `emojis`. Inside this folder, place `.png` images of all the emojis you want to have on your server. There's no specific limits on the dimensions for emoji images, but for the best results you should avoid anything too finely detailed or narrow - images close in shape to a square work best. It's also best to ensure that your images are cropped to just the emoji itself, with no extra blank space.

_The names of these files matter!_ If an emoji is called `name.png` in this folder, players will use it by typing `:name:` (or equivalent) in chat.

## Generating the pack

Once you have all your emojis placed in `.minecraft/emojis`, type `/generateemojipack` in-game. You should get a message that the pack was generated successfully - if you don't, make sure that you put the images in the right place and that they have the correct file extension.

The resource pack and associated config file will be in `.minecraft/emojis/output`. `pack.zip` is a fully-functioning resource pack that you can copy into your resource packs folder and use right away, or upload and set as your server's resource pack to automatically apply it to everyone on the server (recommended). If you're already using a server resource pack, you'll have to merge the contents of the two.

Along with the resource pack, you need the `cool-emojis-map.txt` file to get the mod working. Simply copy it into the `.minecraft/config` folder, overwriting the file already there if necessary. You can also manually edit this file if you like, in order to tweak any emoji names or add aliases to emojis.

## Generation options

The default character for signifying emojis is `:`. That is, players will have to type `:emojiname:` in chat to use emojis. This can be changed in the Cool-Emojis config file, found in `.minecraft/config`. You'll have to change this _before_ running the generate command.

**Advanced:** By default, emojis are defined as free-use Unicode characters, which are unlikely to be used by anything else on your server. If you need to change the characters used, you can edit the initial character in the config.
