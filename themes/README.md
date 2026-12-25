# Themes for Inter

Themes change how Big Picture looks: colors, background, cards and where things are placed.
The normal window always keeps its own look.

## Use a theme

1. Open Big Picture with the Xbox/PS button or F9.
2. Open the menu (Menu button or M) and choose **Themes**.
3. Select a theme and press A or Enter. It is downloaded and applied right away.

## Make your own

1. On the Themes page choose **Open folder**.
2. Create a folder in there, for example `my-theme`. Use only `a-z`, `0-9`, `-` and `_`.
3. Copy [`_template/theme.json`](_template/theme.json) into it and change what you like.
4. Back in Inter choose **Reload** and select your theme.

Changed something? Save the file and choose **Reload** to see it.
If the file has a mistake, Inter tells you what is wrong and shows the default look.

Every value is optional. Whatever you leave out comes from the default look.

| Value | Meaning |
|---|---|
| `name`, `author`, `description` | Shown on the Themes page |
| `version` | Raise it by 1 with every change you publish, so others get the update |
| `format` | `2`. With `1` the theme also works in Inter 1.1.0, but then leave out `tiles` and `colors` in variants |
| `layout` | `"rows"` (rows of covers), `"cross"` (icon bar with a list) or `"tiles"` (square tiles above round buttons) |
| `text_scale` | Text size, 0.8 to 1.3 |
| `speed` | Speed of animations, 0.3 to 3.0 |

**`colors`** are written as `#RRGGBB`, or `#RRGGBBAA` with transparency.

| Value | Used for |
|---|---|
| `background` | Behind everything |
| `text`, `dim` | Normal and quieter text |
| `accent`, `on_accent` | Selection and main button, and the text on them |
| `panel`, `edge` | Menu and buttons, and their outlines |
| `gold`, `danger` | Favorite star, error messages |

**`background`**

| Value | Meaning |
|---|---|
| `kind` | `game` (art of the selected game), `image`, `gradient`, `wave` (gradient with a moving wave) or `color` |
| `file` | For `image`: name of the picture, for example `background.jpg` |
| `top`, `bottom` | For `gradient` and `wave`: the two colors |
| `wave` | For `wave`: color of the wave |
| `brightness` | Strength of the picture, 0 to 1 |
| `shade_left`, `shade_bottom` | How much the picture fades out there, 0 to 1 |

**`variants`** lets people choose a color in the settings. It is a list of up to 12 colors for `gradient` or `wave`:

```json
"variants": [
  { "name": "Blue", "top": "#08244E", "bottom": "#2C62A6", "wave": "#9CC4F2" },
  { "name": "Red", "top": "#4A0C10", "bottom": "#A03034", "wave": "#F0A2A0" }
]
```

A variant can also have its own `colors`. They replace the ones of the theme, for example for a light and a dark version:

```json
"variants": [
  { "name": "Black" },
  { "name": "White", "colors": { "background": "#EBEBEB", "text": "#2D2D2D" } }
]
```

The first one is used until someone picks another. With exactly 12 there is also **By month**: January uses the first color, December the last, and it gets darker at night.
See [`crosswave/theme.json`](crosswave/theme.json) and [`docked/theme.json`](docked/theme.json) for full examples.

**`cards`** (with `cross` and `tiles` only used in the library and on the details page. With `tiles`, square cards show the best part of the cover)

| Value | Meaning |
|---|---|
| `width`, `height` | Size. Covers are cropped if the shape is not 2:3 |
| `gap`, `radius` | Space between cards, roundness of the corners |
| `grow` | Size of the selected card, 1.0 to 1.25 |
| `focus` | `ring`, `glow`, `bar` (line below) or `lift` (only grows) |
| `ring` | Thickness of the ring or line, 1 to 8 |

**`screen`**: the screen is always 720 units high. On a 16:9 screen it is 1280 wide.

| Value | Meaning |
|---|---|
| `margin` | Space on the left and right |
| `rows_top` | Where the first row starts, 150 to 480 (only `rows`) |
| `hero` | Game title `left` or `center` (only `rows`) |
| `clock` | `right`, `center` or `hidden` |
| `title` | Show the page name at the top, `true` or `false` |
| `menu`, `menu_width` | Menu on the `left` or `right`, and its width |

## Rules for files

- `theme.json`, `preview.jpg` (16:9, for example 960x540) and up to 10 more pictures
- Pictures: `.jpg`, `.png` or `.webp`, at most 4096 pixels wide or high
- At most 5 MB per file and 15 MB per theme
- Themes contain only data, never programs
- Only use pictures you are allowed to share. No logos, icons or art from games or consoles

## Share your theme

Zip your theme folder and send it to your friends. They unpack it into the folder that **Open folder** shows.
To suggest it for the list in Inter, open an issue in this repository.
