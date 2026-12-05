# Toolbars and window title

Full description:
[`docs/gui.md`](https://github.com/dstolz/phy/blob/master/docs/gui.md#toolbars) in this
repository. For the main window in general, see the
[upstream documentation](https://phy.readthedocs.io/en/latest/gui/).

## Two toolbar rows

* **First row: moving through clusters.** The arrows after **Clusters** move through the Cluster
  View (shown as up and down arrows, like their keys), and those after **Similar** through the
  Similarity View. The fork adds buttons for the previous and next batch of similar clusters,
  deselecting similar clusters, and selecting every good cluster.
* **Second row: changing clusters.** Merge mode, Merge, Split, the Good, MUA, Noise and Unsorted
  groups, Label, Undo, Redo and Save. A group button such as **Good** moves the Cluster View
  selection; its arrow moves the Similarity View selection or every selected cluster instead.

Every tooltip names the button's keyboard shortcuts, and follows a shortcut that a plugin rebinds.
Right-click a toolbar to hide a row, or drag a row by its handle to move it. A window layout saved
by an earlier phy keeps the new row below the first.

`Control+Alt+Space` now resets the wizard to the first cluster, as the shortcut reference says;
before, no action had that shortcut.

## Build in the window title

The title bar names the phy build: the version and, when phy runs from a Git checkout, the commit,
its date and time, and whether the checkout has uncommitted changes, for example:

```text
phy 2.2.0.dev0 (ec961bde, 2026-12-03 14:22, uncommitted changes)
```

When phy is installed with `uv tool install` rather than run from a checkout, only the version is
shown. Include the title when reporting a problem.
