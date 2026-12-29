# Solfa

Solfa lines use a voice marker and end with `||`:

```voxalfa fragment
[S] |d .r :m .f !s .l :t .d+1 ||
```

The voice must be declared in `voices` in the header. The marker selects which voice the line belongs to:

```voxalfa fragment
[S] |d :r !m :f ||
[A] |d :r !m :f ||
[T] |d :r !m :f ||
[B] |d :r !m :f ||
```

## Pulses and accents

A **pulse** is one beat. The time signature denominator defines the note value of that beat: in `4/4` a pulse is a quarter note, while in `6/8` a pulse is an eighth note. Each pulse starts with an accent:

| Accent | Meaning                                                                              |
| ------ | ------------------------------------------------------------------------------------ |
| `\|`   | Strong accent, normally at the beginning of a measure.                               |
| `!`    | Medium accent, normally on the second or third beat depending on the time signature. |
| `:`    | Weak accent.                                                                         |

```voxalfa fragment
[S] |d :r !m :f ||
;    ^  ^  ^  ^
;    |  :  !  :
```

In `4/4`, the first pulse is strong (`|`), the third is medium (`!`), and the others are weak (`:`). In `3/4`, only the first pulse is strong. The compiler and renderer use the time signature to validate and display the score, but accents are always written explicitly in the solfa line.

## Rests

A pulse with an accent but no note is a rest. Rests occupy time and count as lyric notes.

```voxalfa fragment
[S] |d : !m :f ||
```

In `2/4`, `| :` is a measure with rests: a rest on the strong pulse followed by a rest on the weak pulse. Such measures can be chained:

```voxalfa fragment
[S] | : | : |d :r ||
```

A pulse can also be partially silent. In `: .s`, the weak pulse has a rest on its first half and `s` on the second half:

```voxalfa fragment
[S] |d : .s ||
```

Rests matter for indexing and lyrics: they advance the index and occupy a lyric note. Use placeholders such as `~` or `~@4` in lyrics to reserve notes without rendering text (see [Lyrics](./lyrics.md#placeholders)).

## Notes

A note has three parts:

```text
base + optional variation + optional octave
```

The base notes are:

- `d`: do.
- `r`: re.
- `m`: mi.
- `f`: fa.
- `s`: sol.
- `l`: la.
- `t`: ti.

A variation lowers or raises the note:

| Variation | Meaning | Example |
| --------- | ------- | ------- |
| `a`       | Lowered | `da`    |
| `i`       | Raised  | `di`    |

An octave moves the note up or down:

| Octave | Meaning         | Example |
| ------ | --------------- | ------- |
| `+1`   | One octave up   | `d+1`   |
| `-1`   | One octave down | `d-1`   |

The parts can be combined:

```voxalfa fragment
[S] |d da di d+1 da-1 :r ri r+1 !m mi m-1 ||
```

## Beat dividers

A pulse can contain multiple notes. Beat dividers describe how the pulse is divided:

| Divider | Meaning                                                               |
| ------- | --------------------------------------------------------------------- |
| `,`     | Quarter division (1/4), also used as the explicit divider for thirds. |
| `.`     | Half division (1/2).                                                  |
| `.,`    | Three quarters (3/4), followed by one quarter.                        |

Successive notes without a divider are divided equally:

```voxalfa fragment
[S] |d .r :m .f !s .l :t .d+1 ||
;    |--|  |--|  |--|  |----|
;    1/2   1/2   1/2    1/2
```

`|d .r` is equivalent to `|dr`. Both divide the pulse into two halves.

Three consecutive notes form an implicit triplet:

```voxalfa fragment
[S] |d r m :f .s !l t d+1 :r ||
```

The same result can be written with explicit division marks:

```voxalfa fragment
[S] |d ,r ,m :f .s !l ,t ,d+1 :r ||
```

In `|d ,r ,m`, `,` acts as the explicit divider for thirds, even though its primary meaning is a quarter division.

A dotted rhythm uses a half division followed by a quarter division:

```voxalfa fragment
[S] |d .,r :m .,f !s .,l :t .,d+1 ||
```

## Prolongation and slurs

A hyphen `-` prolongs the previous note:

```voxalfa fragment
[S] |d :- !m - :f ||
```

A backtick marks a slur. Surround a range with two backticks to slur the notes inside it. A slur indicates that the notes should be played legato, as one connected group:

```voxalfa fragment
[S] |`d :r !m :f` ||
```

In lyrics, the same marker underlines the text that corresponds to the slur:

```voxalfa fragment
[1] `do re mi fa`
```

## Unison

A unison is one solfa line shared by several voices singing the same notes. It is written with the `[+]` marker instead of a single-voice marker such as `[S]`. The grouped voices share one note row, and the voice label combines their names, such as `S, A`.

The optional [unison](./parameters.md#unison) parameter selects which voices belong to the line. Voices are assigned to solfa lines in the order they are selected. A `[+]` line without `unison` consumes **all remaining voices** in the section:

```voxalfa
[$] key={C} | time={4,4} | tempo={100} | voices={S,A,T,B}

---

[+] |d :r !m :f ||
```

To group only part of the selected voices, declare `[$] unison={...}` in the same sub-section before the `[+]` line. The indices are 1-based positions in the header `voices={...}` list, not voice letters. They must be strictly increasing, be selected for the section, and match the next unassigned voices in order. The remaining voices are then assigned to the following lines:

```voxalfa
[$] key={C} | time={4,4} | voices={S,A,T,B}

---

[$] unison={1,2}
[+] |d :r !m :f ||
[T] |d :r !m :f ||
[B] |d :r !m :f ||
```

Here `[+]` groups the first two voices (S and A), then the single-voice lines T and B cover the remaining voices. The same ordering rule applies in every sub-section; the parameter applies only to the `[+]` line of its own sub-section.

For simultaneous unison groups, declare each group's `[$] unison` in its own sub-section:

```voxalfa
[$] key={C} | time={4,4} | voices={S,A,T,B}

---

[$] unison={1,2}
[+] |d :r !m :f ||

++

[$] unison={3,4}
[+] |d :r !m :f ||
```
