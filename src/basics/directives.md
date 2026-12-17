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

Page and style directives are covered in [Styling](./styling.md).

Marker directives are covered under [Marker](./styling.md#marker).
