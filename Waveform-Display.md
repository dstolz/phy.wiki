# Waveform display

Additions to how waveforms are shown in the Waveform, Amplitude and Cluster Scatter views.

Full description:
[`docs/visualization.md`](https://github.com/dstolz/phy/blob/master/docs/visualization.md) in this
repository. For the views in general, see the
[upstream documentation](https://phy.readthedocs.io/en/latest/visualization/).

## Error band of the mean waveforms

Mean waveforms (`M`) in the Waveform View are drawn over an error band, in a fainter shade of the
cluster color. Choose it in the view menu (**Error band of the mean waveforms**) or cycle with
`E` / `Shift+E`:

| Band | Lower and upper edges |
| --- | --- |
| none | no band |
| ±1 SD (default) | mean ± sample standard deviation (`ddof=1`) |
| ±1 SEM | mean ± SD / √n |
| 95% CI of the mean | mean ± t·SEM, t from Student's t with n − 1 degrees of freedom |
| 25th–75th percentile | interquartile range |
| 5th–95th percentile | |
| min–max | range of the waveforms |

* Every band is computed at each sample and channel over the same `n` sampled spikes as the mean
  and the individual waveforms (`n_spikes_waveforms`), after the same median subtraction and raw
  data filter. SEM and the CI describe the mean of that sample, not of every spike in the
  cluster.
* With one sampled spike, SD, SEM and CI are undefined and no band is drawn.
* The view's status bar shows the current band; the choice is remembered across sessions.
* When the mean waveforms set the y axis, it is scaled to fit the band. Changing the band keeps
  the y axis, so a wide band (min–max) can overflow the channel boxes; `Ctrl+Down` shrinks the
  waveforms.
* Raw and mean waveforms are in the same units: toggling between them with `M` keeps the y axis,
  so they can be compared at the same scale. Switching to or from templates rescales it.

Plugin settings, set before the view is created:

```python
from phy import IPlugin
from phy.cluster.views import WaveformView


class ErrorBandSettings(IPlugin):
    def attach_to_controller(self, controller):
        WaveformView.error_band_alpha = 0.3     # band opacity (default 0.3)
        WaveformView.default_error_band = 'sd'  # band used when no choice was saved
```

`WaveformView.error_band_alpha` replaces `std_band_alpha` from earlier versions of the fork.

## Highlighting the waveform under the cursor

**View > Toggle highlight waveform on hover** in the Waveform View draws the individual waveform
under the mouse cursor in white over the others, and the view's status bar names its spike and
cluster. A waveform is under the cursor when it passes within a few pixels; among several, the one
nearest at the cursor's time is chosen. Off by default; the choice is remembered.

## Waveform popups in other views

**View > Toggle waveform on hover**, in each view, shows a popup next to the cursor:

* **Amplitude View**: the waveform of the spike under the cursor, on the best channels of its
  cluster, with the Waveform View's median subtraction and raw data filter. Spikes of the selected
  clusters take precedence over the gray background spikes. The waveform comes from the stored
  waveform subset or the raw data; without either, no popup is shown.
* **Cluster Scatter View**: the templates of the cluster under the cursor (fainter for the less
  important templates of a merged cluster), or else its mean waveform, laid out following the
  probe geometry.

Off by default; the choice is remembered across sessions.
