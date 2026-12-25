# Source

Imported from `pedrambuilds/youtube-agent-skill`, folder
`skills/yt-human` (skill folder only; the repository's README install
script and plugin manifest are not included), at commit
`81ff0e012a2375c3edb882eb546e4f2f8bd9b289`.

Upstream: <https://github.com/pedrambuilds/youtube-agent-skill/tree/81ff0e012a2375c3edb882eb546e4f2f8bd9b289/skills/yt-human>

One change: four literal characters in `humanizer.py` (U+200D, U+2728,
U+2705, U+25AA) are written as Python escapes so the fork's Unicode
safety check passes; behaviour is unchanged.

Licensed under the MIT License. See `LICENSE` in this folder.
