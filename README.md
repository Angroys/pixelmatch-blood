# pixelmatch-blood: a port of the Python library pixelmatch in Blood

pixelmatch-blood is an independent port of part of the Python library [pixelmatch](https://github.com/whtsky/pixelmatch-py) 0.4.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: compare two screenshots and mark the differences. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/graphics.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`pixelmatch` with all its options, on raw RGBA data

**Limits:** The PIL helper in `pixelmatch.contrib` is not included. Image values and colours must be whole numbers from 0 to 255, and `alpha` must be from 0 to 1.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pixelmatch-blood.git
cd pixelmatch-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pixelmatch")
```

## Tests

3 tests in Blood, and 285 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Compare 100 x 80 pixels, 5% changed, and draw the result | 16.6 | 0.742 | 22 times faster |
| The same as bytes, without drawing | 11.5 | 0.0465 | 247 times faster |
| Two equal images of 4 x 4 pixels | 0.000295 | 0.000301 | about the same |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pixelmatch-blood replace the Python library pixelmatch?

Only for the part it covers: `pixelmatch` with all its options, on raw RGBA data. The PIL helper in `pixelmatch.contrib` is not included. Image values and colours must be whole numbers from 0 to 255, and `alpha` must be from 0 to 1. For input it does not cover it stops with an error. You build it yourself, and importing pixelmatch still loads the original.

### Is pixelmatch-blood faster than pixelmatch?

In the main task (Compare 100 x 80 pixels, 5% changed, and draw the result) this project measured 16.6 ms for the original and 0.742 ms for the Blood version, which is 22 times faster. No measured task was slower.

### Does pixelmatch-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under ISC, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
