# Similarity metrics

The Similarity View lists the clusters most similar to the selected one. Upstream phy ranks them
with the sorter's `similar_templates.npy`. This fork adds two metrics computed by phy and makes the
first one the default.

Full description, formulas and limits:
[`docs/similarity.md`](https://github.com/dstolz/phy/blob/master/docs/similarity.md) in this
repository. For the Similarity View and wizard in general, see the
[upstream documentation](https://phy.readthedocs.io/en/latest/clustering/).

## Choosing a metric

**Select > Similarity metric** offers:

| Metric | What it ranks by |
| --- | --- |
| **Primary channel** (default) | Mean waveform shape *and size* on the two clusters' primary channels. |
| **Merge evidence** | Mean waveform shape on all channels, whatever the size, checked against the spike trains. |
| **Peak channel** | Every cluster sharing the reference's peak channel, unranked. |
| **Template** | The sorter's `similar_templates.npy` (upstream's default). |

The choice re-ranks the view immediately and is remembered across sessions.

## Primary channel similarity

phy estimates each cluster's mean waveform from its templates and spike amplitudes, so the estimate
follows splits and merges and needs no raw data. The candidates are clusters near the reference's
primary channel (the channel of its largest peak-to-peak amplitude). The score is

```text
similarity = 2 <a, b> / (|a|² + |b|²)
```

on both primary channels, maximized over shifts of up to 0.2 ms. It is 1 for identical waveforms
and drops with differences in shape *or size*: a waveform twice as large scores at most 0.8.
Opposite polarities score below 0.

There is no merge threshold: drifting or bursting units change size, and different neurons can look
alike on one channel. Check correlograms and amplitudes before merging.

## Merge evidence

Use merge evidence when looking for fragments of one neuron that differ in size. It ranks the same
candidates by waveform **shape** on all their channels, then compares the spike trains of the 10
best: two parts of one neuron never fire within a few milliseconds of each other.

It adds these Similarity View columns:

| Column | Meaning |
| --- | --- |
| `shape` | Cosine similarity of the waveforms, −1 to 1. 1 is the same shape, even at a different size. |
| `size` | Candidate's waveform size relative to the selected cluster's (0.62 is 62%). |
| `ccg` | Kilosort 4's refractoriness ratio of the pair's cross-correlogram, in percent: near 0 for two parts of one neuron, near 100 for unrelated neurons. |
| `merged_contam` | The `ContamPct` Kilosort would give the two clusters merged. |

`similarity` is `shape`, halved when `ccg` clearly shows a different neuron. Candidates outside the
top 10 have empty `ccg` and `merged_contam` cells. Sparse clusters often give no verdict, and drifted
units may not make the top 10; see the limits in
[`docs/similarity.md`](https://github.com/dstolz/phy/blob/master/docs/similarity.md#merge-evidence).

Its settings are controller attributes that a plugin can change:

```python
from phy import IPlugin


class MergeEvidenceSettings(IPlugin):
    def attach_to_controller(self, controller):
        controller.merge_evidence_n_candidates = 20  # default 10
        controller.merge_evidence_demotion = 0       # default 0.5
        # Also: merge_evidence_max_pairs (100000), kilosort_ccg_threshold (0.25),
        # similarity_max_lag_ms (0.2)
```

## Adding a metric from a plugin

Add a function to `controller.similarity_functions`; it appears in **Select > Similarity metric**.
New in this fork, it can also fill columns of its own by returning `(cluster_id, score, values)`
triples and naming the columns:

```python
controller.similarity_functions['mean_waveform'] = mean_waveform_similarity
controller.similarity_columns['mean_waveform'] = ('distance',)
# mean_waveform_similarity(cluster_id) returns [(other_id, score, {'distance': d}), ...]
```

Functions returning `(cluster_id, score)` pairs work as before. Cache values per cluster or per pair,
not whole ranking lists, or the list will miss clusters created by later splits and merges.
