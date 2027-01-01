# eikobar

**eikobar** is the linear bar-code family of the claricle program: the
format-neutral super-model for linear (1-D) bar codes, its symbology format
models and its projections.

The Eikobar Bar Symbol Model is the super-model — one `Bars` symbol
(symbology, data, module and element structure, quiet zones, checksum) with
the `ToBars` / `FromBars` projection traits and the shared `LossReport`.
Code 128, EAN-13, UPC-A and Code 39 are the first symbologies; each encoder
validates its input, and `FromBars` validates and decodes a symbol back.

## Repositories

| repository | role |
|------------|------|
| [eikobar](https://github.com/eikobar/eikobar) | The Rust crate `eikobar` 0.1.0: the `Bars` super-model, `ToBars` / `FromBars`, `LossReport`, the Code 128, EAN-13, UPC-A and Code 39 encoders and decoders, and the SVG projection. |
| [eikobar.github.io](https://github.com/eikobar/eikobar.github.io) | The public site, [www.eikobar.org](https://www.eikobar.org): docs, examples and roadmap. |
| [.github](https://github.com/eikobar/.github) | This organization profile. |

## The wider suite

- [eikogram](https://github.com/eikogram) — the vector drawing super-model
  (Eikogram Drawing Model); [www.eikogram.org](https://www.eikogram.org).
  The optional `eikogram` feature of `eikobar` projects `Bars` into an
  `eikogram::Drawing`.
- [eikopixel](https://github.com/eikopixel) — the raster super-model
  (Eikogram Pixel Model); [www.eikopixel.org](https://www.eikopixel.org).
- [eikomatrix](https://github.com/eikomatrix) — the two-dimensional
  matrix-symbol super-model; [www.eikomatrix.org](https://www.eikomatrix.org).
- [claricle](https://github.com/claricle) — the suite and hub that compose
  the family libraries.

## Quickstart

```toml
[dependencies]
eikobar = { git = "https://github.com/eikobar/eikobar" }
```

```rust
use eikobar::{to_svg, Code128, FromBars, SvgOptions, ToBars};

let symbol = Code128::encode("HELLO").unwrap();
let bars = symbol.to_bars().unwrap();
assert_eq!(bars.width(), 90);
assert_eq!(bars.checksum.unwrap().value, 40);
assert_eq!(Code128::from_bars(&bars).unwrap(), symbol);

let svg = to_svg(&bars, &SvgOptions::default()).unwrap();
assert!(svg.starts_with("<svg"));
```

`eikobar` is pure Rust (edition 2021, MSRV 1.73) with no required
dependencies. Optional features: `serde` (derives for the super-model types)
and `eikogram` (the `Bars` → `eikogram::Drawing` projection).

## Symbologies

| symbology | standard | check | quiet zone (modules) |
|-----------|----------|-------|----------------------|
| Code 128 | ISO/IEC 15417 | modulo-103 check symbol | 10 / 10 |
| EAN-13 | ISO/IEC 15420; GS1 General Specifications | modulo-10 check digit | 11 / 7 |
| UPC-A | GS1 General Specifications | modulo-10 check digit | 9 / 9 |
| Code 39 (basic) | ISO/IEC 16388 | none | 10 / 10 |

PDF417 is not implemented yet; see the
[roadmap](https://www.eikobar.org/roadmap/). The first crates.io
publication is pending — until then, depend on the repository as above.

## License

Code is licensed under BSD-2-Clause (see [LICENSE](LICENSE)); site content
is licensed under CC BY 4.0. An open source project of
[Ribose Inc.](https://www.ribose.com).
