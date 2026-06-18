# Key Signature Trainer

A free, browser-based flash-card trainer for learning the key signatures, and
the major and minor scales that go with them. It runs entirely in your web
browser — nothing to install.

**▶ Live app:** https://filmnoises.github.io/Key-Signature-Trainer/

It's one of a family of four musicianship trainers:

- [Ear Trainer](https://filmnoises.github.io/Ear-Training/) — hear intervals and chords by ear
- [Music Reading Trainer](https://filmnoises.github.io/Music-Reading/) — read notes on the staff, one step at a time
- [Harmony & Scales Trainer](https://filmnoises.github.io/Harmony-and-Scales/) — build chords, scales, and blues voicings
- **Key Signature Trainer** (this one)

## What it does

The trainer works through all 15 key signatures as flash cards. You can study
them three ways:

- **Level 1 — Signatures.** See a key signature on the staff and learn the major
  and relative-minor keys it belongs to. A **Quiz** mode hides the names and asks
  you to read the signature and name the key.
- **Level 2 — Major scale.** The major scale of the key, written out on the staff.
- **Level 3 — Natural minor.** The relative natural minor scale of the same
  signature.

You can set the **clef** (treble, bass, or random), choose the **order** the
cards appear in (alphabetical, chromatic from C, around the Circle of Fifths in
either direction, or shuffled), and jump straight to any key from a menu.

Scales can start two ways. **Tonic** (the default) plays a clean one-octave
scale from the home note. **Lowest staff note** is a more advanced view that
fills the staff edge to edge, so you practise reading the ledger lines above and
below.

Each scale can be played back on a real piano sound, and you can turn audio off
entirely whenever you need silence.

### Keyboard shortcuts

- **← / →** — previous / next card
- **Space** — play the current scale
- **R** — reveal the answer (Quiz mode)

## Accessibility

Accessibility is a core goal of this project, not an afterthought. The app uses
real button controls, ARIA labelling and live regions for screen readers,
visible keyboard focus outlines, a skip link, and respects the system
"reduce motion" setting.

If you use the app with assistive technology and something doesn't work the way
it should, please open an issue — that feedback is genuinely wanted.

## How it's built

A single `index.html` file with no build step — plain HTML, CSS, and JavaScript.
It loads three libraries from a CDN at runtime:

- [Tone.js](https://github.com/Tonejs/Tone.js) — audio engine
- [VexFlow](https://github.com/0xfe/vexflow) — music notation rendering
- [Salamander Grand Piano](https://archive.org/details/SalamanderGrandPianoV3)
  samples — piano sound

To run it locally, just open `index.html` in a web browser.

## Credits

- Piano samples: **Salamander Grand Piano** by Alexander Holm —
  [CC-BY 3.0](https://creativecommons.org/licenses/by/3.0/)
- Audio engine: **Tone.js** by Yotam Mann — MIT
- Notation: **VexFlow** — MIT

## License

See the repository for license details.
