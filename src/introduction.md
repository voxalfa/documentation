# Introduction

Voxalfa is a declarative, data-oriented language for composing and storing [Tonic sol-fa](https://en.wikipedia.org/wiki/Tonic_sol-fa) scores in a compact, human-readable format.

A Voxalfa file can be converted to MIDI, SVG, PDF, and MusicXML. You can also try it right now in your [browser](https://voxalfa.github.io/playground) with some limitations.

## Key Features

- **Human-readable & ergonomic:** Clear, uniform syntax with no whitespace rules.
- **Easy to write:** Intuitive notation for writing notes line by line.
- **Data-oriented:** Fully typed data for consistent documents.
- **Multiple outputs:** Compiles to SVG, MIDI, and more.
- **Musical control:** Covers different kinds of musical markings.
- **Rich lyrics support:** Simple templating and alignment system.
- **Optimized layout:** Efficient spacing with automatic lyric concatenation.
- **Extensive styling:** Powerful styling for beautiful scores.
- **Developer-first:** Built with developer tools in mind.

## A minimal score

Below is a simple Voxalfa score illustrating how metadata, per voice lyrics, and multiple endings are represented in a compact way. It also demonstrates Voxalfa’s CSS-like directive system for custom visual styling.

Try it yourself in your [browser](https://voxalfa.github.io/playground).

Download: [MIDI](assets/midi/follow-me.mid) · [PDF](assets/pdf/follow-me.pdf)

<div class="score-viewer-actions">
  <button type="button" class="score-viewer-button" data-score-toggle="follow-me" data-score-svg="assets/svg/follow-me.svg" data-score-alt="Sheet music for Follow me" aria-pressed="false">
    View rendered score
  </button>
  <button type="button" class="score-viewer-button" data-midi="assets/midi/follow-me.mid" aria-pressed="false">
    Play MIDI
  </button>
</div>

```voxalfa
{{#include assets/vfa/follow-me.vfa}}
```

Voxalfa is still in early development. Syntax and features may change before the first stable release. It is open-source and available on [GitHub](https://github.com/voxalfa/voxalfa).
