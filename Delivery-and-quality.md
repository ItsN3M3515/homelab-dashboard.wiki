# Delivery and quality

Private releases run Go analysis, race-enabled tests and JavaScript tests in the home lab. The deployment checks the configuration, installs a versioned build and verifies the returned version. If that check fails, it restores the previous release.

GitHub Pages builds the public site. A read-only GitHub Actions workflow checks links, the published snapshot, and the public copy’s rejection of control requests.

[Full delivery guide](https://github.com/ItsN3M3515/homelab-dashboard/blob/project/docs/Delivery.md) · [Home](https://github.com/ItsN3M3515/homelab-dashboard/wiki/Home)
