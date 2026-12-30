# Happy Birthday 💐

A bouquet of flowers that grows on screen, built entirely out of small words.

## [▶ Open the bouquet](https://kn1ghtfreak.github.io/Happy-Birthday/)

[![A bouquet made of words, with a "for you" tag and "Happy birthday" underneath](preview.png)](https://kn1ghtfreak.github.io/Happy-Birthday/)

The bouquet takes about 12 seconds to grow. Then zoom in and read it.

## Controls

| Action | Computer | Phone |
|---|---|---|
| Zoom | Mouse wheel or trackpad pinch | Pinch |
| Jump in / back out | Double-click | Double-tap |
| Move around while zoomed in | Drag | Drag |
| Turn the bouquet at normal size | Drag | Drag |
| Play it again | Repeat button | Repeat button |
| Music on or off | Music note button | Music note button |

## Change the words

Everything is in one file, `index.html`. Edit these lines at the top of the script:

| Setting | What it changes |
|---|---|
| `NAME` | The phrase repeated most often through the bouquet |
| `WORDS` | The other phrases the flowers are made of |
| `TAG` | The text on the gift tag |

The "Happy birthday" lettering is drawn stroke by stroke in the `wish` function. To change it, edit `T` there. Only the letters in "Happy birthday" have shapes, so any new letter needs one added to `L`.

## Run it on your computer

Download `index.html` and open it in a browser. There is nothing to install or build. The browser needs WebGL 2, which current versions of Chrome, Edge, Firefox and Safari have.

## How it works

- Plain HTML and JavaScript with WebGL 2, and no libraries.
- Each word is a small textured rectangle placed along the curve of a petal, stem, leaf or ribbon.
- The font is embedded in the file.
- The bouquet grows once and stays. The Repeat button plays it again from the start.
- The music is embedded in the file and plays once. Browsers block sound until someone taps, so the page opens with "Tap to open".
- The page loads a Cloudflare Web Analytics script that came with the original file.

## Credits

Music: background music from the *Dar-e-Nijaat* soundtrack. It belongs to its owners.

The original "bouquet of words" was made by [slovami.uz](https://slovami.uz) ([Instagram](https://instagram.com/slovami.uz)). This version adds the "Happy birthday" lettering, the tag text, and the zoom and pan controls.
