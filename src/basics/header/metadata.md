# Metadata

Metadata lines use the `[#]` marker and describe the score. They are fully typed and may only appear in the header.

| Field         | Type                  | Description                              |
| ------------- | --------------------- | ---------------------------------------- |
| `title`       | string                | Score title.                             |
| `author`      | string or string list | Lyricist or text author.                 |
| `composer`    | string or string list | Composer.                                |
| `arranger`    | string or string list | Arranger.                                |
| `verses`      | number                | Number of lyric verses.                  |
| `meter`       | string                | Poetic meter.                            |
| `release`     | number                | Release year.                            |
| `language`    | string                | Language code, for example `en` or `mg`. |
| `description` | string                | Short description.                       |
| `tags`        | string list           | Searchable tags.                         |

`verses` defaults to `0`, so a file without lyrics does not need to declare it. Other metadata fields are optional.

## Example

```voxalfa fragment
[#] title="Ry Tanindrazanay Malala ô!"
[#] author={"Norbert Raharisoa", "Pasteur Rahajason"}
[#] description="The national anthem of Madagascar"
[#] verses={1}
[#] meter="L.M"
[#] release={1958}
[#] language="mg"
[#] tags={"anthem", "madagascar"}
```

Multiple metadata lines can be used. Values may also be grouped on one line with `|`:

```voxalfa fragment
[#] title="Hello" | language="en" | verses={1}
```
