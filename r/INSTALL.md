# formantwise for R: preview 0.2.99.21 (engine 0.3.0-rc19)

formantwise is an R package that measures vowel formants. This is a preview
of the 0.3.0 release (engine 0.3.0-rc19). Its version number, 0.2.99.21,
sorts below 0.3.0, so the final release replaces it when you install that.

0.2.99.21 (2026-12-22) only rewords the help.

0.2.99.20 (2026-12-15) fixes a bug in 0.2.99.19: `fw_extract` stopped with
"undefined columns selected" when a TextGrid tier it copies into the results
had a name such as `word-tier` or `2nd tier`. Such names are now kept as
written (use `r[["word-tier"]]`), and so are extra columns you pass to
`fw_query` or `fw_track`, which 0.2.99.19 renamed (`my-col` became `my.col`).
The measurements are unchanged.

| file | what it is |
|---|---|
| `formantwise_0.2.99.21.tar.gz` | the R package (pure R; the engine is inside it) |
| `SHA256SUMS` | checksum of the file above |

The package is pure R. The formantwise engine ships inside it as
WebAssembly and runs in R through the `V8` package, so nothing else needs
installing. It works on Linux, Windows and macOS (Intel and Apple Silicon).

## 1. Install the package

You need R 4.2 or later. In R:

```r
install.packages(c("jsonlite", "V8"))
install.packages("~/Downloads/formantwise_0.2.99.21.tar.gz",
                 repos = NULL, type = "source")
```

Adjust the path to wherever you saved the tarball.

On Windows and macOS, CRAN provides `jsonlite` and `V8` as binaries, so this
needs no compiler. On Linux they are compiled from source: if
`install.packages` fails with a compiler error, install the build tools
first (Debian/Ubuntu: `sudo apt install build-essential`; Fedora/RHEL:
`sudo dnf install gcc gcc-c++ make`), or use binary packages (Ubuntu: r2u;
any distribution: Posit Public Package Manager). `V8` downloads its own
JavaScript engine when the system has none.

To check the download first, compare `sha256sum formantwise_0.2.99.21.tar.gz`
(Linux), `shasum -a 256 formantwise_0.2.99.21.tar.gz` (macOS) or
`certutil -hashfile formantwise_0.2.99.21.tar.gz SHA256` (Windows) with
`SHA256SUMS`.

## 2. Check that it runs

```r
library(formantwise)
w  <- system.file("extdata", "busy.wav", package = "formantwise")
tg <- system.file("extdata", "busy.TextGrid", package = "formantwise")
fw_extract(w, tg)[, c("label", "F1", "F2", "F3")]
```

This measures the two vowels of a recording of "busy" that ships with the
package. You should see `ɪ` near F1 442 / F2 2232 / F3 2959 Hz and `i` near
F1 386 / F2 2782 / F3 3166 Hz.

## 3. Use it

A WAV file plus a TextGrid with a phone tier:

```r
library(formantwise)

# Midpoints of every vowel.  Labels are IPA by default; Praat/MFA ARPABET
# labels (AA1, IY0, ...) need vowels = "arpabet".
d <- fw_extract("speaker1.wav", "speaker1.TextGrid", tier = "phones",
                vowels = "arpabet", points = 0.5)
head(d)

# Three points per vowel, as fractions of the vowel's duration:
d3 <- fw_extract("speaker1.wav", "speaker1.TextGrid", tier = "phones",
                 vowels = "arpabet", points = c(0.2, 0.5, 0.8))
```

The package estimates each file's speaker calibration first; that's the
first thing it prints. With several files from one speaker, estimate once
and reuse it:

```r
spk <- fw_prepass("speaker1_a.wav")
d   <- fw_extract("speaker1_b.wav", "speaker1_b.TextGrid", speaker = spk)
```

`points` are fractions: `0.5` is the midpoint. `"50%"` also works, but a
bare `50` is an error. Help pages: `?fw_extract`, `?fw_query` (formants at
given times), `?fw_prepass`, and `vignette("getting-started",
package = "formantwise")`.

## How to cite

```r
citation("formantwise")
```

formantwise contributors (2026). formantwise (preview 0.2.99.21, engine
0.3.0-rc19) [software]. https://formantwise.org

Every engine answer carries `build` and `config_digest`, which identify the
exact engine and settings that produced it. In R, each result records them
as `attr(x, "formantwise_engine")` and `attr(x, "formantwise_config_json")`.
Report them with your measurements.

## Notes

- This is a preview of 0.3.0 (engine 0.3.0-rc19), not the final release.
  Numbers can still change slightly before the release.
- Audio: WAV, FLAC, NIST SPHERE, MP3, Ogg Vorbis and AAC are read; Opus is
  not.
- `detect` (automatic vowel finding) is experimental and may be removed.
- Questions: contact@formantwise.org.
