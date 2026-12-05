# Cluster View sorting and selection

Full description: [`docs/gui.md`](https://github.com/dstolz/phy/blob/master/docs/gui.md#sorting-and-filtering)
and [`docs/clustering.md`](https://github.com/dstolz/phy/blob/master/docs/clustering.md) in this
repository. For filtering, labels and the wizard in general, see the
[upstream documentation](https://phy.readthedocs.io/en/latest/gui/).

## Sorting by several columns

* **Click** a header to sort by that column alone; click again to reverse it.
* **Ctrl+click** (**Cmd+click** on macOS) another header to add it as the next tie-breaker, or to
  reverse it if it is already a sort key.
* With several keys, each sorted header shows its rank and direction, such as `n_spikes 1▼` and
  `shank 2▲`. Hover over a header to list every key.
* A plain click drops the extra keys.

Example: to list clusters by decreasing spike count, then by shank, click `n_spikes` twice, then
Ctrl+click `shank`.

The full sort is remembered across sessions and survives merges, splits and new label columns. NaN
cells now sort with the empty cells, in both Cluster View and Similarity View.

Merges and splits also keep the order of rows that tie on every sort column, such as clusters on
one channel sorted by channel: they stay in the order they were shown. A new cluster that ties with
a cluster it replaces takes that cluster's place; other new clusters come after the rows they tie
with.

## Keeping the selected row in view

Cluster View and Similarity View scroll to keep the selected row visible whenever it moves: after a
wizard step, labeling, undo or redo, a split, or a sort, and when a new label or value moves the
selected row in a sorted table. Updates that leave the selected row where it was do not scroll, so
a table you scrolled away from stays where you put it.

## Select all good clusters

**`Shift+G`** (**Select > Select all good**) selects every cluster labeled `good` that Cluster View
shows, in table order, for example to view all accepted units together in the Raster or Template
View. The first one becomes the Similarity View reference.

* Labels changed in this session count, saved or not.
* The Cluster View filter applies: hidden good clusters are left out, and the status bar says how
  many. Press `Esc` to clear the filter first.
* Not available in Merge mode.

## Computed columns cannot be labeled

Labels such as `:l KSLabel good` or `:l amp 10` on a computed column (`n_spikes`, `amp`, `ch`,
`depth`, `fr`, `KSLabel`, `ContamPct`, `Amplitude`, and the unit classifier's `pred` and
`pred_conf`) are refused with a status bar message. Upstream,
such a label emptied the column for every other cluster. Use another label name.
