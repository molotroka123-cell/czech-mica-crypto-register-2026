# Which Czech MiCA records cover both custody and exchange for funds?

**Snapshot · 10 December 2026 · Czech home state only**

Nine of the twelve records list custody (service **a**). Nine list exchange of crypto-assets for funds (**c**). Only **eight** list both. Someone checking a provider that would hold assets and later exchange them for money needs to look up both services against the same contracting entity.

| Custody (a) | Exchange for funds (c) | Unique LEIs |
|---|---|---:|
| Yes | Yes | 8 |
| Yes | No | 1 |
| No | Yes | 1 |
| No | No | 2 |

The two off-diagonal records make the difference easy to verify. MipSoftware s.r.o. (record 54) lists **a, e, j**. wBTCb.cz, s.r.o. (record 58) lists **c**. Record numbers count parsed data rows starting at one, excluding the header.

## Reproduce the result

- [Archived ESMA CASP file, 10 December](https://cryptoczechia.com/assets/data/CC-RES-2026-02_esma_CASPS_2026-12-10.csv)
- [Twelve-row extract with service codes, LEIs and source row numbers](https://cryptoczechia.com/assets/data/mica-czech-services-2026-12-10.csv)
- [Chart of eight observed service categories, in Czech](https://charted.cc/c/fast-lunar-6771)

Run this with Python 3.9+ and an internet connection. It reads both files without writing to disk. A search for the letter `c` anywhere in the service description incorrectly matches **all twelve** records because the prose itself contains that letter. Split the field at the pipe and compare the code before the first period.

```python
import csv
from collections import Counter
from io import StringIO
from urllib.request import urlopen

base = "https://cryptoczechia.com/assets/data/"

def rows(name):
    with urlopen(base + name, timeout=20) as response:
        text = response.read().decode("utf-8-sig")
    return list(csv.DictReader(StringIO(text, newline="")))

raw = rows("CC-RES-2026-02_esma_CASPS_2026-12-10.csv")
extract = rows("mica-czech-services-2026-12-10.csv")
by_id = {}
for n, row in enumerate(raw, 1):
    if row["ae_homeMemberState"].strip() != "CZ":
        continue
    if row["ac_authorisationEndDate"].strip():
        continue
    lei = row["ae_lei"].strip()
    if not lei or lei in by_id:
        raise ValueError(f"Check identifier at record {n}")
    services = set()
    for part in row["ac_serviceCode"].split("|"):
        key, dot, label = part.strip().partition(".")
        if not dot or key not in set("abcdefghij") or not label.strip():
            raise ValueError(f"Check service at record {n}: {part}")
        services.add(key)
    by_id[lei] = (n, services)

expected = {r["LEI"]: (int(r["source_record_1_based_excl_header"]),
                       set(r["service_codes"].split())) for r in extract}
if by_id != expected or len(expected) != len(extract):
    raise ValueError("The extract does not match the archived rows")
groups = Counter(("a" in s, "c" in s) for _, s in by_id.values())
for key in [(True, True), (True, False), (False, True), (False, False)]:
    print(key, groups[key])
print(sorted(Counter(k for _, s in by_id.values() for k in s).items()))
```

The four group counts should be **8, 1, 1, 2** in that order. The service totals are **a 9, b 2, c 9, d 8, e 5, g 4, h 2, j 9**. A single entity can supply several services, so these totals overlap.

## Scope and limitations

The extract contains eleven Article 63 authorisations and one Article 60 notification. It excludes incoming cross-border providers and rows with an end date. That filter reproduces this snapshot only. For other dates, check effective dates, withdrawals and duplicate identifiers before counting.

Code **c** does not identify a currency, an active trading pair or a payout channel. Check the current [ESMA register](https://www.esma.europa.eu/publications-and-data/databases-and-registers) and the contracting entity before drawing conclusions about a particular service. The [MiCA regulation](https://eur-lex.europa.eu/eli/reg/2023/1114/oj/eng) defines the services in Article 3(1), point 16.

Compiled by CryptoCzechia from the archived ESMA data. This note is a historical calculation, separate from the repository's 3 December snapshot.
