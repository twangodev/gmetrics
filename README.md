# gmetrics

![Go version](https://img.shields.io/github/go-mod/go-version/twangodev/gmetrics)
![Release](https://img.shields.io/github/v/release/twangodev/gmetrics)
![Build](https://img.shields.io/github/actions/workflow/status/twangodev/gmetrics/go.yml?branch=main)
![License](https://img.shields.io/github/license/twangodev/gmetrics)

A Go port of [lowlighter/metrics](https://github.com/lowlighter/metrics) for the SVG output path.

## Usage

```yaml
- uses: twangodev/gmetrics@v1
  with:
    token: ${{ secrets.METRICS_TOKEN }}
    plugin_languages: 'yes'
    plugin_languages_indepth: 'yes'
```

Use `@v1` for the latest compatible release, or a release tag/full commit SHA
with a published matching image. Requires a Linux runner with Docker.

People avatars keep their configured size and overlap only when needed, up to
40% by default, then wrap into additional rows. Each render shuffles the order.
Set `plugin_people_max_overlap` (YAML: `plugins.people.max_overlap`) to a ratio
from `0` to less than `1`; `0` disables overlap. `plugin_people_limit`
controls how many people are fetched (default and maximum: 100), with a `+N`
badge for the remainder.

When `plugin_languages_indepth` is enabled the action caches per-repo language
stats across runs automatically, so each run only processes commits added since
the previous one. No extra workflow steps are required.

In-depth language totals use the repository-root `exclusion.toml` file to omit
imported or generated assets. Set `GMETRICS_EXCLUSION_PATH` to use a different
file; the default template excludes common bundles and dependency trees.
