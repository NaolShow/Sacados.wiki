Sacados uses **Scripting Symbols**, so that you can exclude some part of the code for certain builds.

This can be useful if, for example you don't want your players to see the **server** code (Can avoid cheating..).

### Summary

| Symbols | Description |
|:--------|:-------------------------------|
| IS_SERVER | Makes a **server-only** build. No client code included |
| IS_CLIENT | Makes a **client-only** build. No server code included |
| IS_SERVER & IS_CLIENT | Makes a **host** build. Both client and server code included |

It is recommended to **ALWAYS** keep both **IS_CLIENT** and **IS_SERVER** symbols for the Editor.

### Edit scripting symbols

In order to edit your scripting symbols, you have to go to:
(Top bar menu): Edit > Project Settings > Player

And then scroll down and you should find "Scripting Define Symbols".
Just add a ';' at the end, and then add what you want.

![](https://raw.githubusercontent.com/NaolShow/Sacados/main/Documentation/Edit%20Scripting%20Symbols.jpg)