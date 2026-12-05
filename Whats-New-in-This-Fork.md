# What's new in this fork

Changes compared with upstream [cortex-lab/phy](https://github.com/cortex-lab/phy) `master`.
Each is described in full in the fork's
[`docs/changelog.md`](https://github.com/dstolz/phy/blob/master/docs/changelog.md).

## Unit classifier

* **Optional first-pass group suggestions** (`phy[classifier]`, scikit-learn). Trained with
  `phy classifier-train` on curated datasets, it suggests `good`, `mua` or `noise` for every
  cluster, shown in the Cluster View columns `pred` and `pred_conf`. Groups change only when you
  accept: `Alt+A` for the selected clusters, `:a 0.95` for every shown unsorted cluster above a
  confidence (marked `bulk_accepted` until verified). While the classifier is active, each save
  adds the dataset to the training data and retrains the model.
* `phy classifier-benchmark`, `phy classifier-report` (HTML figures of the training data and
  held-out performance) and `phy classifier-status`. `phy classifier-train --recursive` takes every
  dataset below a directory.

See [[Unit classifier|Unit-Classifier]].

## Similarity

* **Primary channel similarity is the Template GUI's default.** It ranks nearby clusters by how
  alike their mean waveforms are on their primary channels, follows splits and merges, and needs
  neither raw data nor `similar_templates.npy`.
* **Merge evidence similarity**, a new choice, ranks by waveform shape whatever the size, then
  checks the spike trains of the 10 best candidates. It adds the Similarity View columns `shape`,
  `size`, `ccg` and `merged_contam`.
* **Select > Similarity metric** switches between primary channel, merge evidence, peak channel
  and template similarity, and remembers the choice.
* A similarity function from a plugin can fill Similarity View columns of its own.

See [[Similarity metrics|Similarity-Metrics]].

## Splitting

* **Waveform box split**: split one cluster with voltage/time boxes drawn on its waveforms, like a
  window discriminator. `Alt`+drag draws, `K` splits every matching spike, a progress dialog with
  **Cancel** appears for long splits, and the modifier key can be changed for Linux desktops.
* The boxes show how many spikes of the whole cluster they capture, such as
  `412 of 5,310 spikes captured (7.8%)`, counted in the background, and the captured waveforms are
  drawn in orange behind the displayed ones. `K` then splits without testing the spikes again.

See [[Splitting with waveform boxes|Splitting-With-Waveform-Boxes]].

## Waveform display

* Mean waveforms (`M`) are drawn over a selectable error band: none, ±1 SD (default), ±1 SEM,
  95% CI of the mean, 25th–75th or 5th–95th percentile, or min–max. Choose it in the view menu or
  with `E`/`Shift+E`. `WaveformView.error_band_alpha` sets the opacity (it replaces
  `std_band_alpha`).
* Raw and mean waveforms share the y axis when toggled with `M`, so they compare at the same scale.
* **View > Toggle highlight waveform on hover** in the Waveform View draws the waveform under the
  cursor in white and names its spike and cluster.
* **View > Toggle waveform on hover** shows a popup of the spike's waveform in the Amplitude View,
  and of the cluster's templates or mean waveform in the Cluster Scatter View.

See [[Waveform display|Waveform-Display]].

## Main window

* A second toolbar row holds the curation commands (Merge mode, Merge, Split, the groups, Label,
  Undo, Redo, Save); the first row gains buttons for similar-cluster batches, deselecting similar
  clusters and selecting all good clusters. Tooltips name each button's keyboard shortcuts.
* The window title names the phy build: version and, from a Git checkout, the commit, its date and
  whether there are uncommitted changes.

See [[Toolbars and window title|Toolbars-and-Window-Title]].

## Cluster View

* Sort by several columns: click a header to sort by it alone, `Ctrl`+click (`Cmd`+click on macOS)
  to add it as a tie-breaker. Headers show each key's rank and direction, and the sort is
  remembered across sessions and survives merges and splits.
* `Shift+G` (**Select > Select all good**) selects every shown cluster labeled `good`.
* Computed columns (`n_spikes`, `amp`, `KSLabel`, `ContamPct`, ...) can no longer be overwritten by
  a label.
* Merges and splits keep the order of rows that tie on every sort column.
* Cluster View and Similarity View scroll to keep the selected row in view when it moves.

See [[Cluster View sorting and selection|Cluster-View-Sorting-and-Selection]].

## Cluster metrics

* Clusters made by splits and merges get their own Kilosort `ContamPct`, `KSLabel` and `Amplitude`,
  computed from their spikes, instead of a parent's values.
* The `amp` column follows splits and merges.
* Autocorrelograms for these metrics are about 9 times faster on a million spikes, with the same
  counts.

See [[Kilosort metrics for new clusters|Kilosort-Metrics-for-New-Clusters]].

## Fixes

* A cluster made by a merge or a split keeps the group and labels it inherited when a later label
  change is undone. Undo used to drop them, so the cluster silently became unsorted and was saved
  that way.
* Undoing a merge or a split no longer gives the restored clusters the group or labels of the
  cluster the undo removes (undoing the merge of a `good` and an unsorted cluster used to leave both
  `good`).
* `Control+Alt+Space` resets the wizard, as documented; no action had that shortcut.

* `Space` selects the next similar cluster again after an action that changed nothing (an empty
  split, an undo with nothing to undo, `Home`/`End`/`V` with no selection, ...).
* An action started while a previous merge, split, undo or redo is still updating the views no
  longer makes the previous action complete twice and select the wrong clusters.
* A split request when no view can select spikes reports that no spikes are selected instead of
  raising an error.
* Sorting a column with NaN values orders the other rows correctly; NaN cells sort with the empty
  cells.
* Peak channel similarity and the example mean-waveform similarity plugin list clusters created
  after the first comparison.
* Opening and closing Merge View no longer resizes the other views.

## For developers

* `tools\Run-Tests.ps1` runs the tests on Windows on a hidden desktop. See
  [[Running the tests on Windows|Running-Tests-on-Windows]].
* `gui.add_view(view, below=other_view)` adds a view below another one in the same dock column.
* CI tests Linux and Windows on Python 3.10–3.12, with the `recluster` and `classifier` extras;
  macOS was removed from the test matrix.
