# Directives

Directives are special comments that give extra instructions to the compiler, letting you control styling, layout, and other output settings.

```voxalfa fragment
;; @file toolchain="0.1.0-alpha"

;; @page width={200} | height={1000}
;; @style name="lyrics-text" | font-size={10} | font-style="italic"
```

A directive has a name followed by one or more assignments separated by `|`, similarly to metadata and parameter assignments.

```text
;; @name key=value | key=value
```

## File

The `@file` directive locks a file to a specific toolchain version. This makes the output reproducible so the file keeps producing the same result even when newer versions are released.

```voxalfa fragment
;; @file toolchain="0.1.0-alpha"
```

## MIDI

The `@midi` directive configures articulation playback and dynamic velocities in MIDI output.

```voxalfa fragment
;; @midi staccato={0.5} | fermata={0} | marcato={20}
;; @midi ppp={16} | pp={32} | p={48} | mp={64} | mf={80} | f={96} | ff={112} | fff={127}
```

| Option    | Description                                                                 |
| --------- | --------------------------------------------------------------------------- |
| `staccato` | Staccato note length as a ratio of the note duration. (Default: `0.5`) |
| `fermata` | Extra duration added to a fermata note as a ratio of its duration. (Default: `0`) |
| `marcato` | Velocity added to marcato notes, clamped to `127`. (Default: `20`) |
| `ppp`, `pp`, `p`, `mp`, `mf`, `f`, `ff`, `fff` | MIDI velocities for dynamics. (Defaults: `16`, `32`, `48`, `64`, `80`, `96`, `112`, `127`) |

Page and style directives are covered in [Styling](./styling.md).

Marker directives are covered under [Marker](./styling.md#marker).
