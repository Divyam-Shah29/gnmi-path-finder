# gNMI Path Finder

A single-file HTML page. Paste the output of `gnmic capabilities` from a device and it helps you find the gNMI paths to monitor and builds `gnmic get` commands. You choose the paths; the page only searches and suggests.

Open `gnmi-path-finder.html` in a browser. No server and no install.

## Where things live

| What | Where |
|---|---|
| The page | `gnmi-path-finder.html` (this repo) |
| YANG files (the paths) | read live from the fork https://github.com/Divyam-Shah29/yang, plus the vendors' own repos for models that are not in the fork |
| Origin and module-name rules | `rules/origin-rules.json` (this repo) |
| What the vendor docs say | `docs/research-notes.md` |

## Origin rules

Some devices need an origin such as `rfc7951` in front of a path and the module name on the first element. The page looks the rule up by **device vendor + model group (+ optional software version)**:

1. Rules you confirmed in your own browser (Worked on my device)
2. `rules/origin-rules.json` from this repo (downloaded once, kept in the browser for 6 hours, built-in copy used offline)
3. The page's built-in guess, shown as *not researched*

Each rule has a status: **tested** (worked on a real device), **documented** (the vendor guide states it), **example-only**, **unverified**.

To add a rule: confirm it in the page, click *Export rules I confirmed*, and add the entries to `rules/origin-rules.json`.

## Notes
- Nothing is sent anywhere except requests to GitHub for YANG files and the rules file. Passwords and tokens are never saved.
- The rules file is fetched from `https://raw.githubusercontent.com/Divyam-Shah29/gnmi-path-finder/main/rules/origin-rules.json`, so this repo must stay public for the page to read it without a token.
