# Forbidden Intersections

Aaron Dunbar, with ChatGPT assistance.

## Eleven-point saturation census · November 18, 2026

This checkpoint concerns families of distinct five-subsets of an eleven-point set. No two blocks may meet in exactly one point, and each block may have at most one disjoint partner. A family is saturated if no further five-set can be added while preserving those rules.

The recorded census has **89,569,890** isomorphism classes and **3,096,612,864,680,402** labelled families across 66 attainable sizes. The maximum size is 91 blocks. These are finite census results for the model above, not claims about arbitrary ground-set or block sizes.

- [Proof and census summary (PDF)](FI_Eleven_Point_Saturation_Census_20261118.pdf)
- [Full proof notes (Markdown)](PROOF.md)
- [Size-by-size census (CSV)](FI_Eleven_Point_Saturation_Census_20261118.csv)
- [Replay and regeneration source (ZIP)](FI_Replay_Source_20261118.zip)

### Reproducing the result

The small source ZIP preserves the scripts, program sources, sector totals and manifest from the original. It is **not** a stand-alone replay: the original data and baseline are required. The complete evidence bundle, `FI_Eleven_Point_Saturation_Census_20261118.zip` (158,747,390 bytes), is retained separately in the author's archive. Its SHA-256 is:

```
a7aeeb7f4720f49c7a8b6e70a17a194e3f20654da5604caefd951e16935cb54c
```

In a fresh extraction of that full bundle, run `python3 -B REPLAY.py --jobs 3` with Python 3.11+ and a GNU C++20 toolchain. See the bundle's README for regeneration and baseline checks.

### Checksums for the primary files

```
3271fe7e12b6df2de58aa215127b3f3a37358f7a42ecad35435f86a57b59e093  FI_Eleven_Point_Saturation_Census_20261118.pdf
bf02a2f7ccab113bfb963659095e8e3edc61f66b585bc2c6b03e5702937de052  FI_Eleven_Point_Saturation_Census_20261118.csv
640fa0ab3e7647929887ae312f8fd625353ac36a7453120a0ebe307ae9ec716a  PROOF.md
e758ba9ed962a71c27913066d12257d3eb5d0c83ff0a4b1ba7015ae5e3f46ebc  FI_Replay_Source_20261118.zip
```
