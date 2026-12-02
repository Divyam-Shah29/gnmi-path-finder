# gNMI Path Finder

A single-file HTML page. Paste the output of `gnmic capabilities` from a device and it helps you find the gNMI paths to monitor. You choose the paths; the page only searches and suggests. It also tells you which origin (for example `rfc7951`) and module-name prefix the paths need on that device.

Live page: https://divyam-shah29.github.io/gnmi-path-finder/

## Where things live

| What | Where |
|---|---|
| The page | `gnmi-path-finder.html` |
| YANG files (the paths) | read live from the fork https://github.com/Divyam-Shah29/yang, plus the vendors' own repos for models that are not in the fork |
| Documented origin rules and vendor notes | `rules/origin-rules.json` |
| Origin results tested on real devices | `rules/origin-results.csv` |
| What the vendor docs say | `docs/research-notes.md` |

## How the origin is found (no manual lookup)

When you paste Capabilities the page works out the device vendor from the model names. With the device model and software version you type, it answers in this order:

1. A result you saved in this browser
2. `rules/origin-results.csv`: a device tested before. The same vendor, model group and software version match; the same device model (platform) wins over the others.
3. `rules/origin-rules.json`: what the vendor documentation says
4. The page's built-in guess, shown as *not researched* with the origins to try, in order

The answer is shown in the **Origin and module name** card (always visible) and applied to every path automatically.

## Saving a result

Select one path from a model group, test it on the device, then click **Worked on my device**. With a GitHub token that has write access (Settings, kept only until the tab closes) the row is committed to `rules/origin-results.csv`. Without a token the row is kept in the browser and **Download results** gives you a CSV to add to the repo. **Didn't work, try next** moves to the next origin and remembers the one that failed in your browser.

### Columns of `rules/origin-results.csv`

| Column | Meaning |
|---|---|
| vendor | Device vendor as the page detects it, e.g. `Cisco IOS XE` |
| platform | Device model you typed, e.g. `Catalyst 9300-24T` |
| os_version | Software version you typed, e.g. `17.15.04` |
| group | Model group id, e.g. `cisco-xe`, `openconfig` |
| origin | Origin used, empty for none |
| module_prefix | `first` (module name on the first element), `change`, or `none` |
| encoding | Encoding used |
| gnmi_version | gNMI version from Capabilities |
| source_doc | Documentation link, if any |

Only results that worked are written to the file. A row that is already in the file is not added twice. Attempts marked *Didn't work* are kept only in your browser so the same origin is not suggested again.

## Notes
- Nothing is sent anywhere except requests to GitHub for YANG files, the two rules files, and (only when you click save with a token) one commit to this repo. Passwords are never stored; the token is kept in memory only.
- This repo must stay public so the page can read the rules files without a token.
