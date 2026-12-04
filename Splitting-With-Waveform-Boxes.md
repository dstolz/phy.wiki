# Splitting with waveform boxes

The fork lets you split a cluster in the Waveform View by drawing voltage/time boxes on its
individual waveforms, like a window discriminator. Spikes whose waveforms pass through **every** box
are split off.

Full description:
[`docs/visualization.md`](https://github.com/dstolz/phy/blob/master/docs/visualization.md#splitting-with-waveform-boxes)
in this repository. For the other ways to split (lasso, amplitude threshold), see the
[upstream documentation](https://phy.readthedocs.io/en/latest/clustering/).

## How to

1. Select exactly one cluster, in Normal mode, with individual waveforms shown (not mean or
   template waveforms).
2. **Alt+left-drag** on a channel to draw a box. Draw as many as you need, on one or more channels.
   * **Alt+left-drag** inside a box moves it; on an edge or corner, resizes it.
   * **Alt+right-click** on a box deletes it. **View > Clear waveform split boxes** deletes all.
3. Matching waveforms turn orange as you edit, and the status bar shows how many of the displayed
   waveforms pass.
4. Press **`K`** to split. The matching spikes form one new cluster and the rest another.

Notes:

* A waveform passes a box if its trace touches it, including the line between two samples, so a
  steep edge cannot jump over a thin box. Box edges count as inside.
* The split tests **every** spike of the cluster, not only the displayed ones, with the same median
  subtraction and filtering as the view. Only the boxed channels are loaded (all displayed channels
  when a plugin adds a raw data filter). Spikes outside a stored waveform subset need the raw data.
* Splits that take more than a second show a progress dialog. **Cancel** leaves the cluster and the
  boxes unchanged.
* Boxes that select no spike or every spike cannot be committed.
* Boxes are cleared when you select another cluster, after any clustering change including undo and
  redo, and when you start a lasso or an amplitude threshold elsewhere.

## Changing the modifier key (Linux)

Many Linux desktops (KDE, XFCE, older GNOME) use Alt+drag to move windows, so phy never sees it.
Use `Shift` or `Meta` instead with a plugin in `~/.phy/plugins/`:

```python
from phy import IPlugin
from phy.cluster.views import WaveformView


class SplitBoxModifierPlugin(IPlugin):
    def attach_to_controller(self, controller):
        WaveformView.split_box_modifier = 'Shift'
```

and activate it in `~/.phy/phy_config.py` with `c.TemplateGUI.plugins = ['SplitBoxModifierPlugin']`.
`Control` is not allowed (Control+click selects a channel). See
[Customization](https://phy.readthedocs.io/en/latest/customization/) for how plugins are loaded.

## Mean waveform band

Also in the Waveform View: mean waveforms (`M`) are drawn over a ±1 standard deviation band of the
sampled waveforms. Set `WaveformView.std_band_alpha` (default `0.3`) in a plugin to change its
opacity.
