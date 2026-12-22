# Wolfram Spiral 3D

[![A voxel structure with Sierpinski triangles for wings, floating over the sea at dusk](images/hero.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#3c-g6-dusk-128)

**Live at https://christianhagg.com/programs/wolfram-spiral-3d.html**

A 3D version of [Wolfram-Spiral](https://github.com/Zelaron/Wolfram-Spiral) in a single HTML file, with no libraries and no build step. A walker winds outward over nested cubes and writes each voxel once. A random rule looks at the six voxels touching it and picks a color, or leaves air. The result is ray traced live in the browser.

## How it works

![The same structure after 4, 14, 35 and all 64 shells](images/growth.jpg)

In 2D, the walker spirals over a square and colors each cell from its eight neighbors. Here the square rings become cube shells. The walker spirals out over the top of a shell, winds down its four sides, spirals in across the bottom, and starts on the next shell. At the default side length of 128, that makes 64 shells and 2,097,152 voxels.

- **The rule** is a table with one entry for every combination of the six neighbors. Air counts as one of the colors, so 2 colors need 64 entries, 3 need 729 and 7 need 117,649.
- **The choice of rule** is random, with some help. Each rule first draws how solid it tends to be, from 30% to 75%. Many rules still give plain, closed cubes, so the page tries 150 and keeps the one that looks most open and varied. Untick "Skip dull rules" to take the first one instead.
- **The glow** marks the entries of the rule that the walk used least.
- **The stone** changes shade with age, so a slice through the form shows its layers.
- **The picture** is drawn with plain WebGL 2. Each pixel follows a ray through the voxel grid, with soft shadows, bounced light and reflections in the sea. The resolution adapts to the graphics card.

## Eight kinds of light

Click a picture to open that form.

| Dusk | Night | Overcast | Ember |
|:-:|:-:|:-:|:-:|
| [![Dusk](images/dusk.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#2c-18nz7mj-dusk-128) | [![Night](images/night.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#2c-hzi9jg-night-128) | [![Overcast](images/overcast.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#2c-kfti9t-overcast-128) | [![Ember](images/ember.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#3c-29suyt-ember-128) |
| **Dawn** | **Polar** | **Storm** | **Eclipse** |
| [![Dawn](images/dawn.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#5c-2861wt-dawn-128) | [![Polar](images/polar.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#3c-1ev57b7-polar-128) | [![Storm](images/storm.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#3c-8rwbls-storm-128) | [![Eclipse](images/eclipse.jpg)](https://christianhagg.com/programs/wolfram-spiral-3d.html#5c-1qg15sx-eclipse-128) |

## Controls

- **Regenerate voxels** draws a new rule and grows it.
- **Drag** to orbit, **scroll or pinch** to zoom, **right-drag** or use two fingers to pan. Double-click to reset the view.
- **Walk** scrubs through the growth, **Slice** cuts the form open and **Sun** moves the light.
- **Settings** has the light, the number of colors, the side length, the rule code and an option to save an image.

## Repeating a form

Every form has a short code. `3c-g6-dusk-128` means 3 colors, seed `g6`, dusk light and a side length of 128. Paste a code into "Rule code" in the settings, or put it after a `#` in the address.

The URL parameters of the 2D version also work:

| Parameter | Meaning |
|---|---|
| `sidelength` | Voxels along each side, from 16 to 192. The default is 128, or 96 on phones. |
| `colors` | Number of colors from 2 to 7, counting air as one. |
| `rule` | A rule code, or a whole table such as `2c0110...` |
| `verbose` | `true` opens the settings with the whole rule table. |

Example: `index.html?sidelength=160&colors=5&verbose=true`

Tables from the 2D version load too, but give different shapes, since they were made for eight neighbors.

## Run it locally

```bash
git clone https://github.com/Zelaron/Wolfram-Spiral-3D.git
```

Then open `index.html` in a browser with WebGL 2. It also works offline: the only thing it loads is a web font, and it falls back to a system font. Tested in Chrome and Firefox on Windows.

## License

[MIT](LICENSE)
