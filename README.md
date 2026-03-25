# Marsel Benchmark Upload Action

Upload benchmark results to [Marsel](https://github.com/marselphong/marsel-cli) for anomaly detection and trend visualization.

## Usage

`yaml
- name: Upload to Marsel
  uses: marselphong/marsel-action@v1
  with:
    token: ${{ secrets.MARSEL_TOKEN }}
    project-id: ${{ secrets.MARSEL_PROJECT_ID }}
`

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `token` | Yes | | Marsel API token (project-scoped) |
| `project-id` | Yes | | Marsel project ID |
| `path` | No | Auto-detect | Path to benchmark results |
| `format` | No | Auto-detect | Benchmark format (criterion, benchmarkdotnet, marsel) |
| `url` | No | Preview URL | Marsel API base URL |
| `channel` | No | `stable` | CLI release channel (`stable` or `preview`) |

## Supported Formats

- **Criterion** (Rust) — auto-detects `target/criterion/` output
- **BenchmarkDotNet** (.NET) — auto-detects `BenchmarkDotNet.Artifacts/` output
- **Generic JSON** — Marsel `marsel/v1` schema
