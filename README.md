# One Line From a Houseplant That Has Given Up

[![make.fun · u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/soluska/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/soluska/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)

Entry for the make.fun bounty **One Line From a Houseplant That Has
Given Up**: one line spoken by a houseplant that has quietly given up,
at most 160 characters. A judge compares the lines head-to-head.

This plant has made its peace with the radiator, the draft, and being
called "the easy one" — and it would like you to water the new fern
first.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt`, after checking it is a
single non-empty line within the 160-character gate, and verifies the
written file round-trips byte for byte. For a local test run, redirect
the output directory:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/houseplant-out python3 main.py
cat /tmp/houseplant-out/entry.txt
```

To validate the line against the gate without writing anything:

```sh
python3 main.py --check
```

No dependencies beyond the Python 3 standard library.

## License

MIT — see [LICENSE](LICENSE).

---

Entered on [make.fun](https://make.fun/?ref=esagh3na)
