<h3 align="center">
	<img src="./assets/icon.png" width="100" alt="Logo"/><br/>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
	Yūgure (夕暮れ) / Asayake (朝焼け) for <a href="https://logseq.com/">Logseq</a>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
</h3>

<p align="center">
	<img src="./assets/preview.webp"/>
</p>


# Yūgure (夕暮れ) / Asayake (朝焼け)

A Japanese sunset-inspired theme for Logseq, in dark (**Yūgure**, "dusk") and
light (**Asayake**, "morning glow") variants. Palette pulled from a retro
Hokusai "Great Wave" / Tokyo ramen print set: cream paper or deep indigo
night, magenta-to-lavender-to-sunlight gradient accents, and wave blue —
plus a signature sunset gradient line under the header.

## Palette

| Key | Yūgure (dark) | Asayake (light) |
|---|---|---|
| pink (accent) | `#f0709f` | `#e15a94` |
| lavender | `#b79bd6` | `#8670b0` |
| yellow | `#f4de7e` | `#e8c24a` |
| sapphire (wave blue) | `#6fa0d8` | `#3e6fa8` |
| text | `#ede6d6` | `#2b2550` |
| base | `#191830` | `#fbf7ee` |
| mantle | `#14132a` | `#f3ecdf` |
| crust | `#0f0e22` | `#eae1ce` |

Full palette: `scss/_yugure-palette.scss`.

## Installation

**Option A — Local plugin folder (recommended)**

1. Unzip this package.
2. Copy the whole `logseq-yugure` folder into your Logseq plugins directory:
   - macOS/Linux: `~/.logseq/plugins/`
   - Windows: `%USERPROFILE%\.logseq\plugins\`
3. In Logseq: `... (three dots menu) → Settings → Advanced → Developer mode` → enable it if not already.
4. Go to `Plugins` (puzzle-piece icon in the top bar) → `Load unpacked plugin` → select the `logseq-yugure` folder.
5. Open `Plugins → Installed → Themes` and select **Yūgure (Dark)** or **Asayake (Light)**.

**Option B — Just the CSS, no plugin install**

Paste the contents of `dist/dark.css` (or `dist/light.css`) directly into
your graph’s `logseq/custom.css`. It applies on top of whatever base theme
you’re using.

## Rebuilding from source

```bash
npm install --save-dev sass@1.55 @catppuccin/palette
npx sass -I node_modules --no-charset --no-source-map \
  scss/yugure-dark.scss:dist/dark.css \
  scss/yugure-light.scss:dist/light.css
```

## License

MIT
