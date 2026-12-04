# What's new in this fork

Changes compared with upstream [cortex-lab/phy](https://github.com/cortex-lab/phy) `master`.
Each is described in full in the fork's
[`docs/changelog.md`](https://github.com/dstolz/phy/blob/master/docs/changelog.md).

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

See [[Splitting with waveform boxes|Splitting-With-Waveform-Boxes]].

## Waveform View

* Mean waveforms (`M`) are drawn over a ±1 standard deviation band, in a fainter shade of the
  cluster color. Set `WaveformView.std_band_alpha` in a plugin to change its opacity.

## Cluster View

* Sort by several columns: click a header to sort by it alone, `Ctrl`+click (`Cmd`+click on macOS)
  to add it as a tie-breaker. Headers show each key's rank and direction, and the sort is
  remembered across sessions and survives merges and splits.
* `Shift+G` (**Select > Select all good**) selects every shown cluster labeled `good`.
* Computed columns (`n_spikes`, `amp`, `KSLabel`, `ContamPct`, ...) can no longer be overwritten by
  a label.

See [[Cluster View sorting and selection|Cluster-View-Sorting-and-Selection]].

## Cluster metrics

* Clusters made by splits and merges get their own Kilosort `ContamPct`, `KSLabel` and `Amplitude`,
  computed from their spikes, instead of a parent's values.
* The `amp` column follows splits and merges.
* Autocorrelograms for these metrics are about 9 times faster on a million spikes, with the same
  counts.

See [[Kilosort metrics for new clusters|Kilosort-Metrics-for-New-Clusters]].

## Fixes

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
