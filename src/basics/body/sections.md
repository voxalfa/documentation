# Sections

The body is divided into sections. A section owns its notes and lyrics, and can override the current parameters. It can span any number of pulses and can be split into sub-sections.

Time signatures are declared at a section boundary and stay in effect until changed. Endings apply to one section. Indexed values such as key, tempo, marks, and jumps can change inside a section using [indices](./indexing.md). A new section resets those indices. Each section holds its solfa lines and lyrics. To give voices separate lyrics or independent `dynamics` markings, split the section into sub-sections.

Sections are independent of the final rendering. The renderer decides where to break systems and pages.

Indices restart at `0` in each section, but a value can still reach into the following sections. See [Indexing system](./indexing.md).

## New sections with `--`

`--` starts a new section and restarts the index at `0`:

```voxalfa fragment
;    0  1  2  3
[S] |d :r !m :f ||

--

;    0  1  2  3
[S] |s :l !t :d+1 ||
```

A value declared in one section can still reach past its last note by continuing the count into the following sections. The new section keeps its own `0`-based indices:

```voxalfa fragment
[$] dynamics={cresc:0..5}

;    0  1  2  3
[S] |d :r !m :f ||

--

;    4  5  6  7   continued
;    0  1  2  3   local
[S] |s :l !t :d+1 ||
```

Here `cresc` starts on `d` and ends on the second note of the next section. See [Indexing across sections](./indexing.md#across-sections).

## Sub-sections with `++`

Sub-sections are how per-voice lyrics and independent `dynamics` markings are written. `++` splits the voices and lyrics of one section into sub-sections. Sub-sections do not shift the index grid: each sub-section starts again at `0` for its first note, and each sub-section can contain a different set of voices and lyrics:

```voxalfa fragment
[S] |d :r !m :f ||
[A] |d :r !m :f ||

[1] do re mi fa

++

[T] |d :r !m :f ||
[B] |d :r !m :f ||

[1] do re mi fa
```
