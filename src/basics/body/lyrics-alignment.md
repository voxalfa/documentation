# Lyric alignment

The basic lyric rules cover one token per note. This page covers lyrics that span several notes, voices with different pulse divisions, grouping, and special formatting.

## Explicit spans

The span modifier `@N` makes one lyric token cover `N` notes:

```voxalfa fragment
[S] |m :- .m |s : .s ||
[1] June,@2 now ground, ~ The
```

`June,@2` covers the `m` and its prolongation (`-`).

The span modifier must be placed after backticks if the lyric token ends with one.

```voxalfa fragment
[s] |d :r :- ||
[1] do `re`@2
```

It can also be used with placeholders:

```voxalfa fragement
[S] | : : ||
[1] ~@3
```

The compiler does **not** infer spans from spacing. If you omit `@N`, later tokens shift left and the text is no longer aligned. Add spans explicitly when a lyric covers multiple notes.

## Unaligned voices

When voices divide the same pulse differently, their notes cannot be aligned one-to-one. A lyric token then attaches to the whole pulse instead of a single note:

```voxalfa fragment
[S] |d .d :m !f ||
[A] |d    :m !f ||
[1] do    mi fa
```

The first pulse has two soprano notes and one alto note. The lyric token `do` covers the whole pulse, so it is sung over both soprano notes and the single alto note. The same rule applies whenever voices have different beat divisions inside a pulse. This pulse-wide attachment is the main exception to the default one-token-per-note rule.

## Grouping

Parentheses group multiple words under a single note:

```voxalfa fragment
[S] |d :r !m :f ||
[1] (do o) re mi fa
```

Operators may be used inside a group.

## Formatting

The formatter aligns lyrics for readability, but it does not add spans for you. Write `@N` in the source; formatting only changes whitespace.
