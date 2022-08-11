## User Manual

- [Japanese Manual of DaVinci Resolve 17](https://documents.blackmagicdesign.com/jp/UserManuals/DaVinci_Resolve_17_Reference_Manual.pdf)
- [English Manual of DaVinci Resolve 18](https://documents.blackmagicdesign.com/jp/UserManuals/DaVinci_Resolve_18_Reference_Manual.pdf)

## Development Manual

Note that documents can usually be opened from your browser even if they are on your hard disk.

- Scripting (except for fusion): [`C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting\README.txt`](file:///C:/ProgramData/Blackmagic%20Design/DaVinci%20Resolve/Support/Developer/Scripting/README.txt)
- Workflow Integrations (UIManager): [`C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Workflow Integrations\README.txt`](file:///C:\ProgramData\Blackmagic%20Design\DaVinci%20Resolve\Support\Developer\Workflow%20Integrations\README.txt)
- Fusion Fuse Manual: `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Fusion Fuse\Fusion Fuse Manual.pdf`
- Fusion Scripting (Old, does not seem to be updated [(Petition)](https://www.change.org/p/blackmagic-design-get-blackmagic-design-to-update-the-fusion-scripting-manual?lang=en-US)): [Fusion8 Scripting Guide.pdf](https://documents.blackmagicdesign.com/UserManuals/Fusion8_Scripting_Guide.pdf)

Below are copies (online versions) of the above.

- [DaVinci Resolve Scripting Doc](https://gist.github.com/X-Raym/2f2bf453fc481b9cca624d7ca0e19de8) (Copy of the official doc)
- [DaVinciResolve-API-Docs](https://deric.github.io/DaVinciResolve-API-Docs/) (Unofficial docs, not up-to-date unfortunately)

## UI

`composition:AskUser()` requires `composition` instance so use `fu.UIManager` alternatively.

## Lua

DaVinci Resolve uses `Lua 5.1`, `Python 2.7 64-bit`, `Python 3.6 64-bit`

- [Lua: documentation](https://www.lua.org/docs.html)
- [Lua Tutorial](https://www.tutorialspoint.com/lua/index.htm)

## Subrip (`.srt` file)

- [SubRip \- Wikipedia](https://en.wikipedia.org/wiki/SubRip)

Format:

```srt
1
00:02:14,622 --> 00:02:29,396
How are
you?

2
00:03:14,622 --> 00:03:29,396
I'm good.
```
