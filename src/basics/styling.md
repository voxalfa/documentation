# Styling

Styling directives use the `;; @` syntax described in [Directives](./directives.md).

```voxalfa fragment
;; @page width={200} | height={1000}
;; @style name="title-text" | font-size={20}
;; @style name="lyrics-text" | font-style="italic"
```

All measurements are in pixels.

A score is built from five main parts:

- **Page**: holds the layout across all pages.
- **Header**: appears at the top of the first page.
- **Systems**: flow across the pages.
- **Extra rows**: appear after the last system.
- **Footer**: sits in the bottom margin.

## Page

`@page` sets the page size and margins.

| Option                                                       | Description                     |
| ------------------------------------------------------------ | ------------------------------- |
| `width`                                                      | Page width. Must be positive.   |
| `height`                                                     | Page height. Must be positive.  |
| `margin`                                                     | Margin on all sides.            |
| `margin-top`, `margin-right`, `margin-bottom`, `margin-left` | Individual margins.             |
| `margin-x`, `margin-y`                                       | Horizontal or vertical margins. |

```voxalfa fragment
;; @page width={200} | height={1000} | margin={20}
```

Without `@page`, the page is A4 with a `56.7` margin. `@page` replaces those defaults: omitted width and height fall back to A4, and omitted margins become `0`. Only the last `@page` is used.

## Box layout

The header, footer, and extra rows all use the same box layout properties:

| Option         | Description                          |
| -------------- | ------------------------------------ |
| `margin`       | Space outside the box.               |
| `border`       | Border around the box.               |
| `border-color` | Border color. Defaults to `#000000`. |
| `padding`      | Space inside the box.                |

Use side modifiers `-top`, `-right`, `-bottom`, `-left`, `-x`, and `-y` with `margin`, `border`, and `padding`. Set them directly on `@header` and `@footer`, or through a row's `style`.

## Header

`@header` controls the space around the header using the [box layout properties](#box-layout).

```voxalfa fragment
;; @header margin-top={0} | margin-bottom={20} | border-bottom={1} | border-color="#333333"
```

Vertical values add space above and below the header; horizontal values change its width. Custom header rows are covered under [Rows](#rows).

## System

`@system` controls system spacing and the pulse grid.

| Option           | Description                                                                     |
| ---------------- | ------------------------------------------------------------------------------- |
| `margin`         | Space outside the system.                                                       |
| `padding`        | Space inside the system.                                                        |
| `pulse-padding`  | Extra space reserved at the end of each pulse.                                  |
| `marker-gap`     | Spacing between markers.                                                        |
| `voice-label`    | Voice label before the left brace: "never", "once" or "always" (Default: never) |
| `barline-stroke` | Barline and accent thickness.                                                   |
| `brace-stroke`   | Brace thickness.                                                                |
| `pickup`         | Pickup layout: `"offset"` or `"stretch"`. (Default: strech)                     |
| `layout`         | Barline layout: `"classic"` or `"simplified"`. (Default: classic)               |

```voxalfa fragment
;; @system margin-bottom={10} | pulse-padding={3} | marker-gap={4}
;; @system pickup="stretch"
;; @system layout="simplified"
```

`margin` and `padding` accept side modifiers. Borders are not displayed for systems.

## Extra

Extra rows are placed after the last system, before the footer. Add them with `@extra-row`. They use the same row properties and [box layout](#box-layout) as the other rows. See [Extra rows](#extra-rows) for fields, styles, and pagination.

## Footer

`@footer` controls the space around the footer using the [box layout properties](#box-layout).

| Option   | Description                                  |
| -------- | -------------------------------------------- |
| `center` | Centers rows vertically. Defaults to `true`. |

```voxalfa fragment
;; @footer margin-top={8} | padding={4} | border-top={1} | center={true}
```

Footer rows are covered under [Footer rows](#footer-rows).

## Text styles

Use `@style` to change font, color, and spacing. Every style needs a `name`.

```voxalfa fragment
;; @style name="title-text" | font-family="serif" | font-size={24} | font-weight="bold"
;; @style name="lyrics-text" | font-size={10} | font-style="italic" | color="#333333"
```

### Built-in styles

| Name                 | Target                                |
| -------------------- | ------------------------------------- |
| `title-text`         | Score title.                          |
| `author-text`        | Author line.                          |
| `composer-text`      | Composer line.                        |
| `arranger-text`      | Arranger line.                        |
| `header-text`        | Generic custom header text.           |
| `title-row`          | Title row spacing.                    |
| `author-row`         | Author and composer row spacing.      |
| `key-text`           | Key signature text.                   |
| `time-text`          | Time signature text.                  |
| `meter-text`         | Meter text.                           |
| `note-text`          | Solfa note text.                      |
| `octave-text`        | Octave numbers.                       |
| `bridge-text`        | Bridge tones at key changes.          |
| `bridge-octave-text` | Bridge tone octave numbers.           |
| `lyrics-text`        | Lyrics.                               |
| `divider-text`       | Dividers and barlines.                |
| `footer-text`        | Footer page number.                   |
| `voice-label`        | Voice label.                          |
| `key-label`          | Key label.                            |
| `time-label`         | Time label.                           |
| `tempo-label`        | Custom tempo display label.           |
| `bpm-label`          | Numeric tempo mark, such as `M. 120`. |
| `jump-label`         | Jump label.                           |
| `mark-label`         | Mark label.                           |
| `dynamic-label`      | Dynamic label.                        |
| `volta-label`        | Volta label.                          |

Custom names can be used in rows. See [Advanced styling](#advanced-styling).

### Style properties

| Property           | Value                                                                                                                                              |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `font-family`      | Font family name.                                                                                                                                  |
| `font-size`        | Font size. Must be positive.                                                                                                                       |
| `font-style`       | `normal` or `italic`.                                                                                                                              |
| `font-stretch`     | `ultra-condensed`, `extra-condensed`, `condensed`, `semi-condensed`, `normal`, `semi-expanded`, `expanded`, `extra-expanded`, or `ultra-expanded`. |
| `font-weight`      | `thin`, `extra-light`, `light`, `normal`, `medium`, `semibold`, `bold`, `extra-bold`, or `black`.                                                  |
| `text-align`       | `left`, `center`, or `right`.                                                                                                                      |
| `color`            | Text color.                                                                                                                                        |
| `underline-stroke` | Underline thickness.                                                                                                                               |
| `underline-gap`    | Space between text and underline.                                                                                                                  |

Styles accept the [box layout properties](#box-layout) as well.

### Row spacing

`note-text` and `lyrics-text` margins control system row height. Use vertical margins for row spacing and horizontal margins for note/lyric placement.

```voxalfa fragment
;; @style name="note-text" | margin-top={2} | margin-bottom={6}
;; @style name="lyrics-text" | margin-top={3} | margin-bottom={3}
```

### Underlines

`underline-stroke` sets underline thickness and enables underlining. For `note-text` and `lyrics-text`, it styles the lines created by slurs and backticks. `underline-gap` moves the line away from the text.

```voxalfa fragment
;; @style name="note-text" | underline-stroke={2}
;; @style name="lyrics-text" | underline-stroke={1.5} | underline-gap={3}
```

A style only changes the properties you list. Reusing a name replaces the earlier declaration.

## Marker

### Labels

`@label` attaches arbitrary text to a note. It can appear anywhere in a section and does not affect playback.

```voxalfa fragment
;; @label text="Fin." | index={2} | align="end" | style="mark-label"
```

| Option  | Type   | Description                                                                    |
| ------- | ------ | ------------------------------------------------------------------------------ |
| `text`  | string | Label text. Required.                                                          |
| `index` | number | Note index in the section. Required.                                           |
| `align` | string | `"start"`, `"center"`, or `"end"` relative to the note. Defaults to `"start"`. |
| `style` | string | Optional style name. Defaults to `mark-label`.                                 |

### Tempo labels

`@tempo` sets the display label for tempo markers in systems. Use a custom header row to format the tempo for the header.

```voxalfa fragment
;; @tempo value={70} | text="Adagio"
;; @tempo value={130} | text="Allegro" | style="tempo-label"
```

| Option  | Type   | Description                                        |
| ------- | ------ | -------------------------------------------------- |
| `value` | number | BPM value to label. Required.                      |
| `text`  | string | Text shown for this BPM. Required.                 |
| `style` | string | Optional style name for the displayed tempo label. |

```voxalfa fragment
[$] key={C} | time={4,4} | tempo={70} | voices={S}
```

Without a label, system tempo markers show `M. <bpm>.`.

### Key prefix

`@key` is used to customize the display of key overrides. By default, the prefix is choosen according to the `language` metadata which defaults to english if not defined.

```voxalfa fragment
;; @key prefix="Do:" label-style="custom-key-label"
```

| Option        | Type    | Description                                                    |
| ------------- | ------- | -------------------------------------------------------------- |
| `prefix`      | string  | Custom prefix for key overrides                                |
| `label-style` | string  | Optional style name for the override label.                    |
| `bridge-tone` | boolean | Show previous-key note names at key changes. (Default: `true`) |

## Advanced styling

### Rows

Header, extra, and footer rows share the same properties:

| Option                                      | Description                                                        |
| ------------------------------------------- | ------------------------------------------------------------------ |
| `left`, `center`, `right`                   | Row cells. Each cell contains one template or a list of templates. |
| `left-style`, `center-style`, `right-style` | Styles for the templates in the matching cell.                     |
| `style`                                     | Style controlling the row's spacing and border.                    |

A cell contains one template or a list of templates. Use `{{field}}` to insert a field; single braces are normal text.

| Field                                                                         | Description       |
| ----------------------------------------------------------------------------- | ----------------- |
| `title`, `author`, `composer`, `arranger`, `description`, `meter`, `language` | Score metadata.   |
| `key`, `time`, `tempo`,                                                       | Score parameters. |

List fields (`author`, `composer`, and `arranger`) accept an optional index using `:<index>`. Indices start at `1`, and an out-of-range index renders nothing. Without an index, all values are joined with a comma.

```voxalfa fragment
;; @header-row left="{{author:1}}" | right="{{composer:2}}"
```

`left-style`, `center-style`, and `right-style` choose styles per template. If there are more templates than styles, the remaining templates use `header-text`.

A row's `style` controls its margin, border, border-color, and padding:

```voxalfa fragment
;; @style name="row-box" | margin={4} | padding={2} | border={1} | border-bottom={2} | border-color="#333333"
;; @header-row left="{{author}}" | right="{{composer}}" | style="row-box"
```

Rows render in declaration order. Each row shares the printable width between non-empty cells, and text wraps when needed.

### Header rows

`@header-row` replaces the default header layout with custom rows.

```voxalfa fragment
;; @header-row center="{{title}}" | center-style="title-text"
;; @header-row left="Author: {{author}}" | left-style="author-text" | right="{{composer}}" | right-style="composer-text"
;; @header-row left={"{{key}}", "{{time}}", "{{tempo}}"} | left-style={"key-text", "time-text", "bpm-label"}
```

Any `@header-row` replaces the default layout.

### Extra rows

`@extra-row` adds a row after the last system. It uses the same row properties and [box layout](#box-layout) as the other rows. If a row does not fit on the current page, it moves to the next page.

```voxalfa fragment
;; @extra-row left="Extra text"
```

### Footer rows

`@footer-row` works like the other rows, plus `{{page}}`.

```voxalfa fragment
;; @footer-row center="Page {{page}}" | center-style="footer-text"
```

Without `@footer-row`, the page number is shown only when the score has more than one page. Declaring any footer row replaces that default and renders on every page.
