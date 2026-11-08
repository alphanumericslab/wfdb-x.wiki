# WFDB-x Cheat Sheet: Reading and Writing Records and Annotations

The most common tasks in each of the seven languages. Every function, option
and tool is documented in the
**[WFDB-x User's Manual (PDF)](https://github.com/alphanumericslab/wfdb-x/blob/main/docs/user-manual/wfdb-x-user-manual.pdf)**,
which has one chapter per language.

## Before you start

- **Record names** are given without `.hea`: `"100s"`, `"data/100s"`,
  `"~/Documents/100s"`, `"/abs/path/100s"`, or a URL (read only, with network
  access on).
- **Where files are found:** relative names are read from the input directory and
  written to the output directory; with neither set, the current directory. Set
  them per call (`input_dir=...`, `dir=...`) or for the whole session with
  `WFDBX_INPUT_DIR` / `WFDBX_OUTPUT_DIR`. Network access is off unless
  `WFDBX_NETWORK=1` (or `network=True` in the call).
- **Writing needs explicit signal parameters.** WFDB-x never assumes a sampling
  frequency, gain, ADC resolution or units: pass `fs`, `gains`, `adcres` and
  `units`.
- **The examples** use the sample record `100s` (two ECG signals at 360 Hz),
  found in `tests/data` of the repository and, for Python, in
  `wfdbx.sample_data_dir()`. Run them in a directory that holds `100s.hea`,
  `100s.dat` and `100s.atr`, or set `WFDBX_INPUT_DIR` to it. They write a record
  `rec` with two signals in mV, its annotations `rec.qrs`, and a metadata entry
  `# Age: 63` in its header.

| Language | Install | Import |
|---|---|---|
| Python | `pip install wfdb-x` | `import wfdbx` |
| C++ | `cmake -S cpp -B cpp/build && cmake --build cpp/build` | `#include <wfdbx/record.hpp>` |
| Rust | `wfdbx = { path = "wfdb-x/rust" }` in `Cargo.toml` | `use wfdbx::*;` |
| Julia | `Pkg.develop(path="wfdb-x/julia")` | `using WFDBX` |
| R | `R CMD INSTALL r` | `library(wfdbx)` |
| MATLAB/Octave | `addpath('wfdb-x/matlab')` | `wfdbx.` prefix |
| Kotlin | `implementation("io.github.alphanumericslab:wfdbx:1.2.1")` | `import wfdbx.*` |

## Python

```python
import numpy as np, wfdbx

hdr = wfdbx.read_header("100s")                       # header only: hdr.fs, hdr.nsig, hdr.siginfo
rec = wfdbx.read_record("100s", sampfrom="0:10", sampto="0:20", physical=True)
rec.signals                                            # (3600, 2) float64, one column per signal
rec.fs, rec.names, rec.gains                           # 360.0, ['MLII', 'V5'], ...
ann = wfdbx.read_annotations("100s", "atr")            # ann.samples, ann.symbols, ann.codes, ann.aux

t = np.arange(3600) / 50
x = np.column_stack([np.sin(t), np.cos(t)])            # one row per sample, in mV
wfdbx.write_record("rec", x, fs=360, physical=True, gains=200, adcres=12,
                   units="mV", names=["I", "II"], metadata={"Age": "63"})
wfdbx.write_annotations("rec", "qrs", [100, 460, 820], symbols=["N", "N", "V"])

wfdbx.get_metadata("rec", "age")                       # '63' (keys ignore letter case)
wfdbx.set_metadata("rec", "Sex", "F")                  # adds or replaces "# Sex: F"
print(wfdbx.check_record("rec", ["qrs"]))              # no problems found
```

Also: `channels=["MLII"]`, `sampfrom=0, sampto=3600` (sample numbers),
`input_dir="data"`, `network=True`, `wfdbx.wfdbx_set_input_dir("data")`.

## C++

```cpp
#include <wfdbx/record.hpp>

wfdbx::Header hdr = wfdbx::read_header("100s");        // hdr.fs, hdr.nsig, hdr.siginfo
wfdbx::ReadOptions o;  o.from = "0:10";  o.to = "0:20";
wfdbx::Record rec = wfdbx::read_record("100s", o);
rec.at(i, s);  rec.physical(i, s);                      // sample i of signal s: ADC units, mV
wfdbx::Annotations ann = wfdbx::read_annotations("100s", "atr");   // ann.samples, ann.symbols

std::vector<double> x;                                  // frame by frame: x[2*i], x[2*i+1]
for (int i = 0; i < 3600; i++) { x.push_back(std::sin(i / 50.0)); x.push_back(std::cos(i / 50.0)); }
wfdbx::WriteOptions w;
w.gains = {200};  w.adcres = {12};  w.units = {"mV"};  w.names = {"I", "II"};
w.metadata = {{"Age", "63"}};
wfdbx::write_record_physical("rec", x, 2, 360, w);      // write_record(...) for ADC units
wfdbx::Annotations a;
a.samples = {100, 460, 820};  a.symbols = {"N", "N", "V"};
wfdbx::write_annotations("rec", "qrs", a);

*wfdbx::get_metadata("rec", "age");                     // "63"
std::printf("%s\n", wfdbx::check_record("rec", {"qrs"}).to_string().c_str());
```

Link with `cpp/build/libwfdbx.a` (C++17). Errors are thrown as `wfdbx::Error`.

## Rust

```rust
use wfdbx::*;

let hdr = read_header("100s", false)?;                     // hdr.fs, hdr.nsig, hdr.siginfo
let opt = ReadOptions { from: Some("0:10".into()), to: Some("0:20".into()), ..Default::default() };
let rec = read_record("100s", &opt)?;
rec.at(i, s); rec.physical(i, s)?;                        // sample i of signal s: ADC units, mV
let ann = read_annotations("100s", "atr", None, None, None, false)?;   // ann.samples, ann.symbols

let mut x = Vec::new();                                   // frame by frame
for i in 0..3600 { let t = i as f64 / 50.0; x.push(t.sin()); x.push(t.cos()); }
let w = WriteOptions {
    gains: vec![200.0], adcres: vec![12], units: vec![Some("mV".into())],
    names: vec!["I".into(), "II".into()], metadata: vec![("Age".into(), "63".into())],
    ..Default::default()
};
write_record_physical("rec", &x, 2, 360.0, &w)?;         // write_record(...) for ADC units
let a = Annotations { samples: vec![100, 460, 820],
                      symbols: vec!["N".into(), "N".into(), "V".into()], ..Default::default() };
write_annotations("rec", "qrs", &a, 0.0, None)?;

get_metadata("rec", "age")?;                              // Some(b"63") (text is bytes)
println!("{}", check_record("rec", &["qrs"])?);
```

`input_dir` and `network` go in `ReadOptions`; `*_with` variants take options.

## Julia

```julia
using WFDBX

hdr = read_header("100s")                              # hdr.fs, hdr.nsig, hdr.siginfo
rec = read_record("100s"; from="0:10", to="0:20")      # rec.samples: 3600×2, ADC units
x = physical(rec)                                      # in mV
ann = read_annotations("100s", "atr")                  # ann.samples, ann.symbols (bytes)

t = (0:3599) ./ 50
x = hcat(sin.(t), cos.(t))                             # one row per sample, in mV
write_record_physical("rec", x, 360; gains=200.0, adcres=12, units="mV",
                      names=["I", "II"], metadata=["Age" => "63"])   # write_record for ADC units
write_annotations("rec", "qrs", Annotations(samples=[100, 460, 820], symbols=[b"N", b"N", b"V"]))

String(get_metadata("rec", "age"))                     # "63"
println(check_record("rec"; annotators=["qrs"]))
```

Also: `channels=...`, `input_dir="data"`, `network=true`.

## R

```r
library(wfdbx)

hdr <- read_header("100s")                             # hdr$fs, hdr$nsig, hdr$siginfo
rec <- read_record("100s", sampfrom = "0:10", sampto = "0:20", physical = TRUE)
dim(rec$signals)                                       # 3600 2
ann <- read_annotations("100s", "atr")                 # data frame: ann$sample, ann$symbol, ann$aux

x <- cbind(sin((0:3599) / 50), cos((0:3599) / 50))     # one row per sample, in mV
write_record("rec", x, fs = 360, physical = TRUE, gains = 200, adcres = 12,
             units = "mV", names = c("I", "II"), metadata = c(Age = "63"))
write_annotations("rec", "qrs", c(100, 460, 820), symbol = c("N", "N", "V"))

get_metadata("rec", "age")                             # "63"
print(check_record("rec", "qrs"))
```

Also: `channels = "MLII"`, `input_dir = "data"`, `network = TRUE`.

## MATLAB / Octave

```matlab
addpath('/path/to/wfdb-x/matlab');

hdr = wfdbx.read_header('100s');                       % hdr.fs, hdr.nsig, hdr.siginfo
rec = wfdbx.read_record('100s', 'sampfrom', '0:10', 'sampto', '0:20', 'physical', true);
size(rec.signals)                                      % 3600 2
ann = wfdbx.read_annotations('100s', 'atr');           % ann.samples, ann.symbols, ann.aux

t = (0:3599)' / 50;  x = [sin(t) cos(t)];              % one row per sample, in mV
wfdbx.write_record('rec', x, 360, 'physical', true, 'gains', 200, 'adcres', 12, ...
    'units', 'mV', 'names', {'I', 'II'}, 'metadata', {'Age', '63'});
wfdbx.write_annotations('rec', 'qrs', [100 460 820], 'symbols', {'N', 'N', 'V'});

wfdbx.get_metadata('rec', 'age')                       % '63'
wfdbx.check_record('rec', 'annotators', {'qrs'});      % prints: no problems found
```

Also: `'channels', {'MLII'}`, `'input_dir', 'data'`, `'network', true`.

## Kotlin (JVM, Android)

```kotlin
import wfdbx.*

val hdr = readHeader("100s")                           // hdr.fs, hdr.nsig, hdr.siginfo
val rec = readRecord("100s", from = TimeSpec("0:10"), to = TimeSpec("0:20"), physical = true)
rec.physicalAt(0, 1)                                   // sample 0 of signal 1, in mV
val ann = readAnnotations("100s", "atr")               // ann.samples, ann.symbols, ann.aux

val x = DoubleArray(2 * 3600) { val t = it / 2 / 50.0; if (it % 2 == 0) sin(t) else cos(t) }  // frame by frame
writeRecord("rec", x, 2, 360.0, gains = doubleArrayOf(200.0), adcres = intArrayOf(12),
            units = listOf("mV"), names = listOf("I", "II"), metadata = listOf("Age" to "63"))
writeAnnotations("rec", "qrs", longArrayOf(100, 460, 820), symbols = listOf("N", "N", "V"))

getMetadata("rec", "age")                              // "63"
println(checkRecord("rec", listOf("qrs")))
```

`sin` and `cos` come from `kotlin.math`. A `DoubleArray` is written in physical
units, an `IntArray` in ADC units. Also: `inputDir = "data"`, `network = true`.

## Command-line tools (every language)

```sh
wfdbx rdsamp -r 100s -t 10 -p        # first 10 s, in physical units
wfdbx rdann -r 100s -a atr           # annotations
wfdbx wfdbdesc 100s                  # header contents
```

The command is `wfdbx TOOL` in Python, Julia, R and MATLAB/Octave,
`kotlin/bin/wfdbx TOOL` in Kotlin, and plain `TOOL` in C++ and Rust. All 33 tools
of the WFDB Software Package are available, with the same options; add `--legacy`
for the exact behavior of the original C tools.

## Common time and annotation forms

| Form | Meaning |
|---|---|
| `"0:10"`, `"1:05:30"` | elapsed time: 10 s; 1 h 5 min 30 s |
| `3600` | a sample number |
| `"[08:30:00]"` | absolute time of day (if the header has a start time) |
| `"N"`, `"V"`, `"+"` | normal beat, PVC, rhythm change (`aux` holds the rhythm, such as `"(N"`) |

---

WFDB-x reimplements the WFDB Software Package 10.7.0 (George B. Moody,
Benjamin Moody and contributors). Library: LGPL-2.1-or-later; tools:
GPL-3.0-or-later. To cite WFDB-x:
[arXiv:2611.01358](https://arxiv.org/abs/2611.01358).
