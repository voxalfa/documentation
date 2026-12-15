# Lyrics

Lyrics use a verse marker (`[N]`) or a refrain marker (`[*]`), they are attached to solfa notes by order:

```voxalfa fragment
[S] |d .r :m .f !s .l :t .d+1 ||
[1] do re mi fa so la ti do
```

The model is simple. A lyric token covers one note by default, and tokens are matched to notes from left to right. Empty notes and prolongations also count as notes. Placeholders reserve empty notes without text; each note must be covered by a corresponding lyric or placeholder.

This section only covers basic lyrics building blocks, alignment is fully covered in [Lyric alignment](./lyrics-alignment.md).

## Notes

A lyric token maps to a note in a solfa line. A note can be:

- a sounded note (`d`, `r`, ...),
- an empty note — a rest, either a full pulse or half of a pulse,
- a prolongation (`-`) of the previous note.

Empty notes and prolongations still occupy time and count as lyric notes. This matters when a word should cover a rest, when a voice enters later, or when a note is followed by a prolongation. See [Rests](./solfa.md#rests).

## Placeholders

The placeholder `~` reserves a note without rendering text. It should be used for empty notes, not to skip a real note:

```voxalfa fragment
[S] |d : !m :f ||
[1] do ~ mi fa
```

Above, the second pulse is empty, so `~` reserves it and `mi`/`fa` stay aligned with the following notes.

## Operators

Tokens are joined with operators that describe spacing, concatenation, and line breaks. The operators exist so that lyrics can be rendered as normal text outside the score: they tell the lyric renderer where spaces, joins, and line breaks belong, without relying on visual alignment.

| Operator | Meaning                      | Example |
| -------- | ---------------------------- | ------- |
| space    | Word space.                  | `do re` |
| `_`      | Concatenate without a space. | `re_mi` |
| `\`      | Line break.                  | `mi\fa` |

Spaces may follow `_` or `\` and are ignored for readability: `re_ mi` is equivalent to `re_mi`, and `mi\ fa` to `mi\fa`.

```voxalfa fragment
[S] |d :r !m :f ||
[1] do re_mi\fa
```

The lyrics render as:

```text
do remi
fa
```

## Anchors

The anchor `@@` is needed to chain the trailing operator of a lyric line to the lyrics of the next section. This is especially important for a space, which has no visible character: without `@@`, the trailing space cannot be seen or carried across the boundary. It must be preceded by an operator (space, `_`, or `\`).

In a file with multiple sections, **every lyric line in a non-final section must end with an anchor**, even if the text does not visually continue. The final section must not have an anchor.

```voxalfa fragment
[S] |d :r !m :f ||
[1] do re mi fa\@@

--

[S] |s :l !t :d+1 ||
[1] so la ti do
```

The anchor carries the trailing operator into the next section; here `\` continues the lyrics on a new line.

With per-voice lyrics, each lyric line in each non-final sub-section needs its own anchor:

```voxalfa fragment
[S] |d :r !m :f ||
[1] do re mi fa @@

++

[A] |d :r !m :f ||
[1] la ti do re @@

--

[S] |s :l !t :d+1 ||
[1] so la ti do
```

Anchors are not needed only when the section is the last one. They are also how a word can continue across a section break.

Spans, unaligned voices, and special lyric formatting are covered in [Advanced lyric alignment](./lyrics-alignment.md).

## Per-voice lyrics

To give each voice its own lyrics, put each voice and its lyric line in a separate sub-section with `++`:

```voxalfa fragment
[S] |d :r !m :f ||
[1] do re mi fa

++

[A] |d :r !m :f ||
[1] la ti do re
```

Sub-sections are simultaneous: they split the declarations of one section, not the timeline. Use this when voices need different texts or independent dynamics.

If a declared voice is silent in a section, still write its line with rests and reserve its lyric notes with placeholders:

```voxalfa fragment
[S] | : | : |d :r .r ||
[1]  ~ ~ ~ ~ June, love_ly

++

[A] | : | : | : | : ||
[1]  ~ ~ ~ ~ ~ ~ ~ ~
```

## Refrains

Use `[*]` instead of a verse number to declare one line that belongs to a refrain:

```voxalfa
;; @version 0.1.0-alpha

[#] verses={2}

[$] key={C} | time={4,4} | voices={S}

---

[S] |d :r !m :f ||

[*] do re mi fa
```

Per-voice lyrics can use a refrain line in each sub-section:

```voxalfa fragment
[S] |d :r !m :f ||
[*] do re mi fa @@

++

[A] |s :l !t :d+1 ||
[*] so la ti do @@
```

Do not mix `[*]` with numbered lines in the same sub-section.

## Shared lyrics

Use `[0]` to represent lines that are not refrains but are shared across verses:

```voxalfa fragment
[S] |d :r !m :f ||
[0] do re mi fa @@
```

This line will duplicated across verses when previewing the lyrics as plain text.

## Underlining

Backticks put an underline around the surrounded lyric tokens when rendered:

```voxalfa fragment
[S] |d :r !`m :f` ||
[1] `do` re m`i f`a
```

Backticks can be placed inside or outside a lyric token.

## Special characters

Some characters have a syntactic meaning in lyrics. Use the corresponding escape when they must appear as text:

| Escape | Character |
| ------ | --------- |
| `&bls` | `\`       |
| `&tld` | `~`       |
| `&btk` | `` ` ``   |
| `&lpr` | `(`       |
| `&rpr` | `)`       |
| `&atr` | `@`       |
| `&amp` | `&`       |
| `&scl` | `;`       |

```voxalfa fragment
[S] |d :r !m :f ||
[1] do re&amp mi fa
```

Special characters are written as separate tokens. They do not consume an extra note. Keep an operator around them: `&scl The` and `&scl @@`, not `&sclThe` or `&scl@@`.
