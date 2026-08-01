# dep-scan (Claude Code plugin)

Dependency-manifest CVE scanning for Claude Code, backed by [Spidercob's dep-scanner](https://github.com/SpiderCob/osv-scan) (`osv-scan` on PyPI) and the free [OSV.dev](https://osv.dev) database. No API key, no signup.

## Install

```
/plugin marketplace add SpiderCob/dep-scan-plugin
/plugin install dep-scan@dep-scan
```

## What it does

Adds a `dep-scan` skill: point it at a manifest (`requirements.txt`, `package.json`, `package-lock.json`, `go.mod`, `Cargo.toml`, `pom.xml`) or let it auto-detect one in the project root, and it reports known CVEs grouped by severity with suggested fix versions.

For CI enforcement, see [`osv-scan-action`](https://github.com/SpiderCob/osv-scan-action).

## License

Apache-2.0
