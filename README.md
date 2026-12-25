# Bencher Examples

[Bencher](https://bencher.dev) is a suite of [continuous benchmarking](https://bencher.dev/docs/concepts/continuous-benchmarking/) tools.
The `.github` directory contains example workflows from [how to use Bencher in GitHub Actions](https://bencher.dev/docs/guides/github-actions/).

- [Benchmark pushes to `main` branch](.github/workflows/base_benchmarks.yml)
- Benchmark pull requests
  - [Run and track benchmarks](.github/workflows/pr_benchmarks.yml)
  - [Archive branches for closed pull requests](.github/workflows/pr_benchmarks_closed.yml)
- Benchmark pull requests from forks
  - [Run benchmarks](.github/workflows/fork_pr_benchmarks_run.yml)
  - [Track benchmarks](.github/workflows/fork_pr_benchmarks_track.yml)
  - [Archive branches for closed pull requests from forks, once a day](.github/workflows/fork_pr_benchmarks_archive.yml)
- Benchmark on Bare Metal
  - [Benchmark pushes to `main` branch](.github/workflows/base_bare_metal_benchmarks.yml)
  - [Benchmark pull requests](.github/workflows/pr_bare_metal_benchmarks.yml)

The runs on `main` set a [changepoint model](https://bencher.dev/docs/guides/detect-changepoints/), which finds a step in the results after it lands.
Each pull request run sets its own [percentage Threshold](https://bencher.dev/docs/concepts/thresholds/), which compares it with 1 run on `main`: the newest one up to its base commit.

These examples use the [Bencher CLI GitHub Action](https://github.com/marketplace/actions/bencher-cli).
The Bare Metal examples build their benchmark Image from the [Dockerfile](Dockerfile), which is the [Bencher CLI image](https://github.com/bencherdev/bencher/pkgs/container/bencher), whose entrypoint is `bencher` and which has no shell, so its benchmark command is `mock` with `--exec`.
