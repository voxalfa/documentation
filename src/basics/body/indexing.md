# Indexing system

Music often needs directions attached to individual notes: a crescendo starting here, a fermata on one note, a key or tempo change later, or a jump after a particular note.

Voxalfa uses a simple indexing system to place these values. To choose the note where a value applies, give it an index. The values that accept indices are `key`, `bridge`, `tempo`, `jump`, `mark`, `touches`, `barline`, and `dynamics`.

## How indices work

Think of the section as a row of pulses. The first pulse is `0`, the next is `1`, and so on. The index depends on how many notes share a pulse.

One note in a pulse:

```voxalfa fragment
;    0
[S] |d ||
```

Two notes using a half division:

```voxalfa fragment
;    0   0.5
[S] |d  .r ||
```

Three notes using explicit thirds:

```voxalfa fragment
;    0   0.3 0.7
[S] |d  ,r  ,m ||
```

Triplets use the rounded values `0.3` and `0.7` for convenience instead of exact thirds.

Four notes using explicit quarters:

```voxalfa fragment
;    0   0.25 0.5  0.75
[S] |d  ,r   ,m   ,f ||
```

Dotted rhythm using `.,`:

```voxalfa fragment
;    0    0.75
[S] |d  .,r ||
```

Add the pulse number to find the final index. Here, the second note of pulse `2` is `2.5`:

```voxalfa fragment
;    0   0.5 1   1.5 2   2.5
[S] |d  .r  :m  .f  !s  .l ||
```

Rests and prolonged notes still take their place and move the count forward.

All indexed values in a section use the same indices, starting at `0` for the section that declares them. An index can go past the section's last note: the count continues into the following sections. The next section still starts again at `0` for the values it declares.

Use `value:index` for a single note or `value:start..end` for a range:

```voxalfa fragment
[$] key={C, G:4}
[$] tempo={96, 120:4}
[$] dynamics={p, cresc:2..5, f:5}
[$] touches={fermata:6}
```

```voxalfa fragment
[$] dynamics={p, cresc:0.5..1, f:1.5}

;    p          cresc.......    f
;    0    0.25  0.5  0.75  1    1.5
[S] |d    ,r    .m   ,f    :s   .l ||
```

Here `p` is on `d`, the crescendo starts at `m` and includes `s`, and `f` is on `l`.

## Default placement

When no index is written, the parameter uses its default position:

| Parameter       | Default position |
| --------------- | ---------------- |
| `key`           | start of section |
| `bridge`        | start of sub-section |
| `tempo` static  | start of section |
| `tempo` gradual | whole section    |
| `dynamics`      | first note       |
| `touches`       | first note       |
| `mark={S/C}`    | start of section |
| `mark={F/TC}`   | end of section   |
| `jump`          | end of section   |
| `barline`       | start of section |

`time`, `ending`, and `repeat` are not indexed values.

## Ranges

A range uses `start..end` and is inclusive. Both endpoints must match note starts, and the end may lie in a following section. The end note receives the final value.

```voxalfa fragment
[$] dynamics={cresc:0.5..1}
```

This starts the crescendo at `m` and includes `s`. Visually, the hairpin stops at the end note.

## Across sections

`--` starts a new section. Values declared in the new section use `0` for its first note. Sub-sections created with `++` only split voices and lyrics; they do not shift indices, so each sub-section starts at `0` for its first note.

Indices declared in the previous section keep counting into the next one. A range can therefore finish after a section boundary:

```voxalfa fragment
[$] dynamics={p:2, cresc:2..5, f:5}

;          p cresc...
;    0  1  2  3
[S] |d :r !m :f ||

--

;    ...f
;    4  5  6  7   continued
;    0  1  2  3   local
[S] |s :l !t :d+1 ||
```

The first section counts to `3`, so `4` and `5` point to the first and second notes of the second section. Values declared in the second section are still local to it:

```voxalfa fragment
[S] |d :r !m :f ||

--

;    0  1  2  3
[$] tempo={96:0}

[S] |s :l !t :d+1 ||
```

Here `adagio` applies to the first note of the second section.
