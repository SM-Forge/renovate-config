# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for SM-Forge. Every repo's `renovate.json`:

```json
{ "extends": ["local>SM-Forge/renovate-config"] }
```

Actions pinned by SHA, Docker images by digest, minor/patch grouped weekly, dev-tooling patches auto-merged.
Chart versions in `platform/clusters/*/profile.yaml` are bumped by hand for now (each needs its chart repo URL).
