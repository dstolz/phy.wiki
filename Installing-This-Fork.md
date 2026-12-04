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

## Datasets and saved state

The fork reads and writes the same dataset files as upstream phy, so a dataset curated with the
fork opens in upstream phy and the other way round. Two things differ:

* Saving writes recomputed Kilosort `ContamPct`, `KSLabel` and `Amplitude` values for clusters
  made by splits and merges (see [[Kilosort metrics for new clusters|Kilosort-Metrics-for-New-Clusters]]).
* The GUI state in `~/.phy/TemplateGUI/state.json` gains a few entries (the similarity metric,
  the multi-column Cluster View sort). Upstream phy ignores them.
