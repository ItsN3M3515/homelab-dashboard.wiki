# Architecture

The private Go dashboard collects machine and service health. A publisher on the home server selects public fields and checks the result, then sends the snapshot to GitHub Pages. The public browser can render the snapshot and refuses control requests.

When the publisher stops sending updates, GitHub Pages keeps the previous snapshot. The timestamp tells you when that data was captured.

[Full architecture and diagram](https://github.com/ItsN3M3515/homelab-dashboard/blob/project/docs/Architecture.md) · [Home](https://github.com/ItsN3M3515/homelab-dashboard/wiki/Home)
