# Unit classifier (first-pass group suggestions)

The optional unit classifier suggests a group (`good`, `mua` or `noise`) for every cluster in the
Template GUI, so a curation pass starts from suggestions to check instead of from unsorted
clusters. It learns from datasets you have already curated and from every dataset you save
afterwards. **It never changes a group by itself**: a group changes only when you accept a
suggestion or move a cluster. Without a trained model, nothing changes in the GUI.

Full description:
[`docs/clustering.md`](https://github.com/dstolz/phy/blob/master/docs/clustering.md#first-pass-group-suggestions)
and the command reference in
[`docs/cli.md`](https://github.com/dstolz/phy/blob/master/docs/cli.md#unit-classifier) in this
repository.

## Setup

1. Install the fork with the `classifier` extra (scikit-learn); see
   [Installing this fork](Installing-This-Fork#unit-classifier).
2. Train a model on curated datasets, once:

   ```bash
   phy classifier-train /path/to/curated1/params.py /path/to/curated2/params.py
   phy classifier-train --recursive /path/to/curated
   ```

3. Open a dataset in the Template GUI.

Name only datasets whose groups a person has set or checked. Kilosort writes its own `KSLabel`
into `cluster_group.tsv`, so an uncurated dataset has groups too, and phy cannot tell them from
yours. For each dataset the command prints the clusters per group, how many groups equal
`KSLabel`, and whether phy has a record of a curation save, and warns when nothing shows that a
person changed the sorter's output. It writes nothing in the dataset directories.

With `--recursive` (`-r`), every `params.py` below a directory is taken, curated or not, except
in directories whose name starts with a dot. A `params.py` is opened only if its directory holds
`spike_clusters.npy`; phy runs `params.py` as Python code, so search only directories you trust.

## In the GUI

The Cluster View gains two computed columns, filled in over the first seconds of a session and
again for clusters made by merges and splits:

| Column | Meaning |
| --- | --- |
| `pred` | The suggested group. |
| `pred_conf` | Estimated probability (0 to 1) that the suggestion is the group you would give. |

They sort and filter like any column and cannot be labeled. Examples:

```text
group == None && pred == 'good' && pred_conf > 0.95
pred == 'noise' && group != 'noise'
```

| Action | Shortcut | Effect |
| --- | --- | --- |
| **Edit > Classifier suggestions > Accept suggestion** | `Alt+A` | Gives the selected clusters their suggested group, whatever their current group, then moves on. |
| **Accept suggestions above** | `:a 0.95` | Gives every *shown* cluster with no group (or `unsorted`) its suggestion, if `pred_conf` is at least the threshold. Clusters that have a group, or are hidden by the filter, are not changed. |

Both are single undo steps.

Groups accepted in bulk are recorded in a `bulk_accepted` label (saved as
`cluster_bulk_accepted.tsv`). A cluster stays unverified while `bulk_accepted == group`; filter with
`group != None && bulk_accepted == group`. Accepting the suggestion of a selected cluster
(`Alt+A`) or moving it to another group verifies it; moving it to the group it already has does
not.

A model applies only to datasets with the sampling rate and kind of templates (normalized or not)
of a dataset it was trained on. The classifier is also not used on a dataset that already has a
`pred` or `pred_conf` column (for example from a plugin metric). A session uses the model that existed when the dataset was opened.
A dataset already in the training data gets suggestions from a model that has seen its groups, so
they agree with your groups more often than on a new dataset.

## Learning from saves

When the classifier is active for a dataset (scikit-learn installed, a model trained, and the
model applicable to the dataset), each save adds the dataset's `good`, `mua` and `noise` clusters
to the training data, replacing that dataset's earlier entry, and retrains the model in the
background for the next dataset you open. Datasets opened without an active classifier are added
only with `phy classifier-train`.

* A group that differs from the suggestion shown counts twice in training.
* Unverified bulk acceptances are stored but not used for training.
* Unsorted clusters are not used.
* A classifier failure never prevents or changes a save.

## Commands

| Command | Purpose |
| --- | --- |
| `phy classifier-train [params.py ...]` | Add datasets to the training data and train. Without paths, retrains on the existing data. `--backend hgb\|logreg\|mlp` (default `hgb`), `--feature-groups` among `shape`, `footprint`, `raw`, `scalar`, `isolation` (default: all but `isolation`). Both are remembered. |
| `phy classifier-benchmark [--output f.json]` | Trains on some datasets, tests on held-out ones, and compares models, feature sets and the sorter's `KSLabel`: precision and recall per group, confusion matrix, calibration of `pred_conf`, accuracy per confidence threshold. Needs at least two datasets; can take from minutes to over an hour. |
| `phy classifier-report [--output report.html] [--no-benchmark]` | One self-contained HTML file of figures and tables: the training data, the benchmark, accuracy per held-out dataset, and the clusters where the classifier most confidently disagrees with the saved group. It names dataset paths and cluster ids; check before sharing. |
| `phy classifier-status` | Lists the datasets in the training data, the settings, the model and whether it is up to date. |

Use the benchmark to choose a threshold for **Accept suggestions above** and to decide whether
the suggestions are worth using on your recordings. With fewer than about a hundred labeled
clusters, the default model suggests the same group, with low confidence, for every cluster.

## Files

* `~/.phy/unit_classifier/`: `datasets/<id>.npz` (one per dataset), `settings.json`,
  `model.joblib` and `model.json`. The training data cannot be rebuilt without the curated
  datasets; the model can always be rebuilt with `phy classifier-train`. To remove a dataset,
  delete its file (named by `phy classifier-status`) and train again.
* The model file is a Python pickle, loaded only when its digest matches `model.json`. Do not put
  a model file from someone you do not trust there.
* A model made by another scikit-learn version is not used; phy logs it, and
  `phy classifier-train` without arguments rebuilds it.
* In the dataset: `cluster_info.tsv` gains `pred` and `pred_conf` as shown in the session (phy
  does not read them back); `cluster_bulk_accepted.tsv` exists once suggestions were accepted in
  bulk; features are cached in `.phy/unit_classifier/`.
