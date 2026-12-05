# Stream Sniffer ad lists

This repository holds copies of AdGuard filter lists for the Stream Sniffer app.

- The lists are made by [AdGuard](https://adguard.com/). Their source is at https://github.com/AdguardTeam/AdguardFilters
- AdGuard shares them under the GNU General Public License version 3 (GPL-3.0). A copy of that license is in the `LICENSE` file.
- The files are copied as they are. We do not change them.
- This is not an AdGuard project, and AdGuard has not approved it.

## What is here

| File | AdGuard list |
|------|--------------|
| `filters/2.txt` | Base filter |
| `filters/11.txt` | Mobile Ads filter |
| `filters/3.txt` | Tracking Protection filter |
| `filters/14.txt` | Annoyances filter |

A GitHub task (`.github/workflows/update-lists.yml`) downloads the newest version of each list from AdGuard once a day and puts it on this site.
