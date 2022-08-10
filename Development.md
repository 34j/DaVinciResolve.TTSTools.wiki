## Image Files To Fusion Composition

DaVinci Resolve Fusion offers two ways to import/export node data. Both file formats can be opened in a text editor. The files are written in lua table format, and their contents are very similar, but the `.settings` file seems to be almost more "downward compatible".

- `.comp` file

    This file contains information such as frames and animations and is specific to the project.

- `.settings` file

    This file contains only node information and is suitable for use in multiple projects.

Thus, the `.settings` file is more consistent with our purpose.
A `.settings` file is usually written in the following format:

## Psd To Png Files

### [psd2pngs](https://github.com/34j/psd2pngs) (手前味噌)

```shell
> psd2pngs from.psd
```

### ImageMagick

```shell
> convert from.psd -set filename:layers %l out-%[filename:layers].png
```

#### Problems (Critical)

- Layer hierarchy is unknown
- Encoding Problems
- Cannot save a layer with a name that contains characters that cannot be used as a file name.

## Lua

### Code Style
- language server -> [sumneko/lua-language-server](https://github.com/sumneko/lua-language-server/wiki/Annotations)
    Use in default state.

### luarocks
[luarocks](https://github.com/luarocks/luarocks) can be installed comparably easily by using

- `luarocks-*.*.*-win32.zip` from [here](http://luarocks.github.io/luarocks/releases/)

To install packages which requires `c` compilation, below are also required

- installing [MinGW](https://sourceforge.net/projects/mingw/)
- installing [OpenSSL](https://wiki.openssl.org/index.php/Binaries)

However, such packages (e.g. [Lua File System](https://github.com/lunarmodules/luafilesystem), etc...) which requires compilation via `luarocks` do not work, probably because `DaVinci Resolve` does not use vanilla interpreter.

### Encoding problems

use `mediaStorage:GetFileList(folderPath)` instead of `io.popen("dir " .. folderPath .. "/b"):lines()` to avoid encoding problems.

## TTS

### Software that unifies various TTS software products

- [ruche7/VoiceroidUtil: The utility tool for VOICEROID\.](https://github.com/ruche7/VoiceroidUtil)
- [AssistantSeika の説明 \[努力したWiki\]](https://hgotoh.jp/wiki/doku.php/documents/voiceroid/assistantseika/assistantseika-000) Unfortunately, this is not open source.

### Api references of TTS software products

- [AI\.Talk\.Editor\.Api 名前空間](https://aivoice.jp/manual/editor/API/html/d7d48194-41c9-aeda-7971-a604090d36c9.htm)
- [voicevox\_engine API Document](https://voicevox.github.io/voicevox_engine/api/)