# phy (dstolz fork)

This is a fork of [cortex-lab/phy](https://github.com/cortex-lab/phy), the GUI for
manual curation of spike sorting output. It follows upstream `master` (the unreleased
2.2 development line) and adds curation tools aimed at Kilosort 4 datasets.

**This wiki only covers what the fork changes.** For everything else, such as installing,
preparing a dataset, the views, the wizard, shortcuts, plugins and troubleshooting, use the
original documentation:

* [phy documentation (Read the Docs)](https://phy.readthedocs.io/en/latest/)
* [Upstream repository and issues](https://github.com/cortex-lab/phy)

Please report problems with the features below on this fork's
[issues](https://github.com/dstolz/phy/issues), not upstream.

## Pages

* [[Installing this fork|Installing-This-Fork]]
* [[What's new in this fork|Whats-New-in-This-Fork]]: the full list of changes
* [[Unit classifier|Unit-Classifier]]: first-pass `good`/`mua`/`noise` suggestions learned
  from your curated datasets
* [[Similarity metrics|Similarity-Metrics]]: primary channel similarity (the new default)
  and merge evidence
* [[Splitting with waveform boxes|Splitting-With-Waveform-Boxes]]
* [[Waveform display|Waveform-Display]]: error bands, hover highlight and waveform popups
* [[Cluster View sorting and selection|Cluster-View-Sorting-and-Selection]]
* [[Toolbars and window title|Toolbars-and-Window-Title]]
* [[Kilosort metrics for new clusters|Kilosort-Metrics-for-New-Clusters]]
* [[Running the tests on Windows|Running-Tests-on-Windows]] (developers)

## Where the full details are

The pages here are short guides. The fork's own copy of the documentation, in the
[`docs/`](https://github.com/dstolz/phy/tree/master/docs) folder of this repository, has the
complete description of each feature; Read the Docs shows upstream's version, without them.
The fork's changes are listed in the unreleased section of
[`docs/changelog.md`](https://github.com/dstolz/phy/blob/master/docs/changelog.md).
