# Running the tests on Windows

`make` is usually missing on Windows, so the fork adds `tools\Run-Tests.ps1`. It runs pytest on a
hidden Windows desktop, so no test window comes over your work or takes the focus.

For the development setup in general, see
[`docs/installation.md`](https://github.com/dstolz/phy/blob/master/docs/installation.md) and the
[upstream installation guide](https://phy.readthedocs.io/en/latest/installation/).

## Usage

From a PowerShell prompt in the checkout, after `uv sync --dev`:

```powershell
& tools\Run-Tests.ps1 -Target test     # everything outside phy/apps (like `make test`, without lint)
& tools\Run-Tests.ps1 -Target apps     # phy/apps (like `make test-apps`)
& tools\Run-Tests.ps1 -Target full     # both
& tools\Run-Tests.ps1 -- phy/cluster/tests/test_supervisor.py -x   # any pytest paths and options
```

Call it in the session with `&`, not with `pwsh -File`, which does not pass `--` through.

| Option | Effect |
| --- | --- |
| `-Visible` | Runs on your desktop with real windows (`QT_QPA_PLATFORM=windows`), to watch a run. |
| `-Coverage` | Turns coverage on; it is off by default. |
| `-TimeoutMin <n>` | Stops the run, and kills its processes, after `n` minutes. |
| `-Python <path>` | The Python to use, e.g. `<checkout>\.venv\Scripts\python.exe` from a worktree without its own `.venv`. |

## Results

* The log is written under `%LOCALAPPDATA%\phy\test_logs\`.
* The exit code is pytest's, except:
  * **3**: a native dialog is waiting for a person; an `ACTION NEEDED` block names it.
  * **124**: the run timed out.
* Lint and format checks are not included; run them with `uv run ruff check ...` and
  `uv run ruff format --check ...` (see `CLAUDE.md` for the paths).
