# Licence requirements: plugin-integrator-datahub

What this repository's licence allows, what the parts that are not ours ask, and what the data it fetches allows.

## This repository's code

The code in this repository is released under the BSD Zero Clause License (**0BSD**); the full text is in
[LICENSE](LICENSE). You may use, copy, modify and distribute it for any purpose, with or without fee, with no
conditions at all: no notice to keep, no credit to give. It comes with no warranty.

The copyright holder (the Liminal authors, pcxmac-dev) may release future versions under a stricter licence. Every
version already released stays 0BSD for good. Outside contributions are accepted only under 0BSD terms that keep that
freedom: a contribution is licensed under 0BSD, and may be released later under a stricter licence with the rest.

## Third-party parts in this repository

None copied in as a file. `tests/test_datahub.py` holds two rows in the shape of datasets/s-and-p-500-companies' `constituents.csv` (Apple and JPMorgan Chase: names, GICS sectors, headquarters, dates, CIK numbers) and two Shiller-shaped rows. They are single facts, apparently taken from those files, whose upstream terms are below (the company list: CC BY-SA 4.0, from Wikipedia). That is too little to carry a licence duty; made-up rows would remove the question.

## Dependencies (installed, not included)

Declared in `pyproject.toml`: only `liminal-libs`, and `pytest` for the tests.

- `liminal-libs` (>= 1.49.0): Liminal's own library, 0BSD under the same decision (D21); its own LICENSE.md lists what it brings in (pandas, numpy, requests and others).
- `pytest` (>= 8, MIT): the `dev` extra, for the tests only.
- The CI workflow (`.github/workflows/ci.yml`) uses GitHub's `actions/checkout@v4` and `actions/setup-python@v5`: build-time only, never shipped; their licence is UNKNOWN (to check).

The packages above are notice-only (MIT, BSD, Apache-2.0): whoever redistributes them keeps their licence and copyright notices. Nothing here ships any of them; pip installs them.

## Software and services it drives

The plugin starts and links no program: it only sends HTTPS requests, through `liminal-libs`' clients. The services below are run by their providers. Liminal ships nothing of theirs and passes on no right in their data: the user runs the downloads (and installs git, where it is used).

- Datahub's core datasets on GitHub (the `datasets` organization), read as raw files from `https://raw.githubusercontent.com/datasets/`, no key: [Datahub terms of service](https://docs.datahub.io/terms-of-service), plus each dataset's own source's terms (below).
- git (GPL-2.0), where the app has a dataset as a git submodule: Liminal (its library or the app) runs `git fetch` and `git log` on it as a separate program. git is installed by the user, never shipped or linked by Liminal, so its GPL asks nothing of this code.

## Data terms

What the provider allows, as this repository states it; points marked "to confirm" come from general knowledge of the provider and are to be checked against its current terms and the user's own plan or agreement. These terms bind whoever fetches and uses the data, not this code: the code is 0BSD.

### S&P 500 members with GICS sectors (datasets/s-and-p-500-companies)

Terms: the dataset's own licence, now **CC BY-SA 4.0**: since 2026-11-30 its `datapackage.json` and README say the list is derived from Wikipedia's "List of S&P 500 companies" and licensed under the same terms.

Stated in this repository: "ODC PDDL (datasets/s-and-p-500-companies)" (`__init__.py`, README.md). That label is stale: the plugin downloads the dataset's `main` branch, which is the CC BY-SA version, and is to be corrected.

- **Personal use:** yes.
- **Commercial use:** yes, under CC BY-SA 4.0.
- **Redistribution:** yes, under CC BY-SA 4.0 only: credit Wikipedia's "List of S&P 500 companies", link the licence, say what was changed, and offer the adapted data under CC BY-SA 4.0 (share-alike).
- **Attribution:** required whenever the list, or a database built from it, is shared.

Known, to confirm: GICS is MSCI's and S&P Dow Jones Indices' classification and trademark, and "S&P 500" is S&P Dow Jones Indices' trademark; republishing the GICS fields commercially may need their licence.

For Liminal: nothing to do while it is stored and shown on the user's own machine.

### Robert J. Shiller's US stock market data, monthly from 1871 (datasets/s-and-p-500)

Terms: none stated by Shiller (shillerdata.com): UNKNOWN (to check). The mirror's maintainer assumes the data is public domain and dedicates the mirror under the ODC PDDL.

Stated in this repository: credited as "Robert J. Shiller (shillerdata.com) via datasets/s-and-p-500, ODC PDDL" (`__init__.py`).

- **Personal use:** yes.
- **Commercial use:** not established (to confirm).
- **Redistribution:** Shiller's own rows: not established (to confirm). The rows from 2023-10 on: no, without S&P Dow Jones Indices' permission (below).
- **Attribution:** keep crediting Shiller; credit "S&P Dow Jones Indices LLC, via FRED" for the later rows.

The mirror now extends Shiller's series past 2023-06 with S&P 500 levels from FRED's SP500 series: the rows from 2023-10 to 2026-09 hold only that S&P value. They are S&P Dow Jones Indices' index data, and FRED's SP500 page carries S&P DJI's copyright notice restricting reproduction (to confirm). Stopping the series at Shiller's own last month would remove this.

For Liminal: private display only, until the rows' terms are confirmed.

### IMF primary commodity prices, monthly 1980-2017 (datasets/commodity-prices)

Terms: the IMF's terms, whatever the mirror's ODC PDDL says.

Stated in this repository: "IMF terms (personal, non-commercial use)" (`__init__.py`, README.md).

- **Personal use:** yes.
- **Commercial use:** no.
- **Redistribution:** no.
- **Attribution:** not stated in this repository (to confirm).

Known, to confirm: the IMF revised its copyright and usage terms around 2020, and they may now allow broader reuse with attribution. Check the IMF's current page before relying on either reading.

For Liminal: store it and show it only to the person whose account or key fetched it; never to another Liminal user, a shared or hosted instance, an export, a public repository or anything commercial.

Liminal's master licence summary: https://github.com/pcxmac-dev/liminal/blob/main/LICENSES.md
