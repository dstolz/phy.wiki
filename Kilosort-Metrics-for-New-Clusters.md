# Kilosort metrics for new clusters

In upstream phy, a cluster made by a split or a merge copies its columns from a parent, so both
halves of a split show the parent's Kilosort `ContamPct`, `KSLabel` and `Amplitude`. In this fork,
phy computes these columns from the new cluster's own spikes, with Kilosort's definitions.

Full description: [`docs/dataset.md`](https://github.com/dstolz/phy/blob/master/docs/dataset.md)
in this repository. For the dataset format in general, see the
[upstream documentation](https://phy.readthedocs.io/en/latest/dataset/).

## What is computed

* **`ContamPct`**: Kilosort 4's definition, the rate of spike pairs within a few milliseconds
  relative to the rate in the shoulders of the autocorrelogram, in percent.
* **`KSLabel`**: `good` when that rate is below Kilosort's `acg_threshold` and the refractory dip is
  significant, as in Kilosort 4.
* **`Amplitude`**: Kilosort 4's (norm of the cluster's template) or Kilosort 2.5's (mean template
  peak-to-peak times spike amplitude), whichever matches the file.
* **`amp`** (phy's own column) now also follows splits and merges.

## Checked against the sorter

Before using a formula, phy checks that it reproduces the sorter's own values on the clusters the
sorter made, and keeps the result in the dataset's `.phy` folder until the values change.

* When the formula matches, clusters made by splits and merges get computed values, and values that
  earlier phy versions copied from a parent are replaced.
* When it does not, as with Kilosort 2.5's `KSLabel`, new clusters get an empty cell instead of a
  parent's value, and clusters loaded from disk keep their saved value.
* Clusters the sorter made always keep the sorter's values.

Saving writes the values back to the `cluster_<field>.tsv` files.

## The `acg_threshold`

For `KSLabel`, phy tries `controller.kilosort_acg_threshold` (0.2 by default), then 0.2 (Kilosort 4's
default) and 0.1 (the Kilosort 4 paper's value), and uses the one that reproduces the sorter's
labels. The log says when it is not `controller.kilosort_acg_threshold`. If you sorted with another
value, set it in a plugin:

```python
from phy import IPlugin


class KilosortSettings(IPlugin):
    def attach_to_controller(self, controller):
        controller.kilosort_acg_threshold = 0.15
```
