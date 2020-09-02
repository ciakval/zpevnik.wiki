# Description

The user shall be able to use a filter file to limit and modify the songs in their songbook.

# Features
* **Limiting** - Only the songs listed in the filter are included. The filter may contain a special keyword which inverts this logic - chooses all songs by default and removes those listed. Alternatively, there may be special syntax for adding / removing and regex support.
* **Transposition** - The user may specify a custom chord for the song; all chords shall be transposed so that the first song's chord matches the one specified by the user (maybe we can have numeric transposition instead?).
* **Custom capo** - The user may specify a Capo value. It shall override the default Capo, or add if there is no Capo, or remove it.

# Syntax

* line-based
* lines beginning with `#` are comments
* songbook starts empty
* each line is:
  * optional `+`/`-` prefix
  * Python3 regexp matching song name (file name without `.tex`)
  * optional settings (each setting starts with semicolon):
    * `;trans=<NUM>` - specifies transposition in half-tones
    * `;capo=<NUM>` - specifies custom Capo, 0 means no Capo
* for each song, last encountered option applies; when options are not specified, the last previous specification of that option applies)

```ini
# My little filter
+A te Réhradice
+Amazonka;trans=+3
+Blues*
-Blues ply*
+Blues folsom*;capo=2
```
