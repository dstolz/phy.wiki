# Installing this fork

The fork is not published on PyPI: `pip install phy` or `uv tool install phy` gives upstream's
release, without the features in this wiki. Install it from GitHub instead.

The fork needs the same things as upstream phy: Python 3.10 to 3.12 and
[`uv`](https://docs.astral.sh/uv/getting-started/installation/). See the
[upstream installation guide](https://phy.readthedocs.io/en/latest/installation/) for
installing `uv`, the Kwik GUI and troubleshooting.

## As a command-line tool

```bash
uv tool install --python 3.12 git+https://github.com/dstolz/phy.git
phy --version
```

The version reads `2.2.0.dev0`. If upstream phy is already installed as a uv tool, add `--force`
to replace it. To update to the latest commit of the fork later:

```bash
uv tool install --python 3.12 --force --reinstall git+https://github.com/dstolz/phy.git
```

macOS is no longer in the fork's automated tests (Linux and Windows are); it may work, but it is
not checked.

Then open a dataset as usual:

```bash
cd path/to/my/spikesorting/output
phy template-gui params.py
```

## From source

For development, or to follow the fork's commits:

```bash
git clone https://github.com/dstolz/phy.git
cd phy
uv sync --dev
uv run phy template-gui path/to/params.py
```

`uv sync` installs the released phylib. A few upstream features need unreleased phylib; see
[Reproduce the CI test environment](https://github.com/dstolz/phy/blob/master/docs/installation.md#reproduce-the-ci-test-environment).
None of this fork's own features need it.

## Unit classifier

The optional [[unit classifier|Unit-Classifier]] needs scikit-learn, installed by the
`classifier` extra:

```bash
uv tool install --python 3.12 --force "phy[classifier] @ git+https://github.com/dstolz/phy.git"
```

From source: `uv sync --dev --extra classifier` (then reinstall a phylib source override, if you
use one). Without scikit-learn, phy works as before and the `phy classifier-*` commands say what
to install. The model file is tied to the scikit-learn version that trained it: after an upgrade,
phy logs that the model is not used, and `phy classifier-train` without arguments rebuilds it.

## Datasets and saved state

The fork reads and writes the same dataset files as upstream phy, so a dataset curated with the
fork opens in upstream phy and the other way round. Two things differ:

* Saving writes recomputed Kilosort `ContamPct`, `KSLabel` and `Amplitude` values for clusters
  made by splits and merges (see [[Kilosort metrics for new clusters|Kilosort-Metrics-for-New-Clusters]]).
* The GUI state in `~/.phy/TemplateGUI/state.json` gains a few entries (the similarity metric,
  the multi-column Cluster View sort, the error band, the hover toggles). Upstream phy ignores
  them.
* With the unit classifier: `cluster_info.tsv` gains the `pred` and `pred_conf` columns, bulk
  acceptances are saved in `cluster_bulk_accepted.tsv` (upstream phy shows it as an ordinary label
  column), and each save adds the dataset's groups to the training data in
  `~/.phy/unit_classifier/`, outside the dataset.
