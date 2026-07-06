# Commit Changelog Generator

**Generate clean, grouped release notes from your Git commits — with zero dependencies.**

This GitHub Action reads your [Conventional Commit](https://www.conventionalcommits.org/) messages between two refs and produces a Markdown changelog grouped into **New / Improved / Fixed**, with breaking changes flagged. Use it in a release workflow, a PR check, or as a plain CLI.

```markdown
## v1.4.0 → v1.5.0

### 🎉 New
- Dark mode across the dashboard (a1b2c3d)

### ⚡ Improved
- CSV exports ~3× faster for large datasets (d4e5f6a)

### 🐛 Fixed
- Calendar sync no longer offsets events by the wrong time zone (b7c8d9e)
```

> **Want AI-written, *user-facing* release notes instead of grouped commit lines?**
> This Action groups your raw commits. [**ChangeNote**](https://www.mychangenote.com) goes further — it reads your commits and pull requests and uses AI to write polished, benefit-led release notes your customers will actually read, then publishes them to a hosted changelog or widget. [Try it free →](https://www.mychangenote.com)

## Usage

Add a workflow that runs on new tags:

```yaml
name: Changelog
on:
  push:
    tags: ['v*']

jobs:
  changelog:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0        # needed so the Action can read history & tags

      - id: notes
        uses: ebroadwayAI/commit-changelog-action@v1

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          body: ${{ steps.notes.outputs.changelog }}
```

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `from` | latest tag before `to` | Ref to start the range from |
| `to` | `HEAD` | Ref to end the range at |
| `output` | _(none)_ | Optional file path to write the markdown to |
| `heading` | auto (`from → to`) | Custom heading for the section |

## Outputs

| Output | Description |
|--------|-------------|
| `changelog` | The generated changelog markdown |

## How commits are grouped

| Commit prefix | Section |
|---------------|---------|
| `feat:` / `feature:` | 🎉 New |
| `perf:` / `refactor:` / `improve:` / `style:` | ⚡ Improved |
| `fix:` / `bugfix:` | 🐛 Fixed |
| `!:` or `BREAKING CHANGE:` in body | ⚠️ Breaking changes |
| `chore:` `ci:` `build:` `test:` `docs:` | ignored (internal) |
| anything else | Other |

## Use as a CLI (no Action required)

```bash
node index.js --from v1.0.0 --to HEAD --output CHANGELOG_SNIPPET.md
```

Requires only Node.js and `git` — no `npm install`.

## Why this exists

We build [ChangeNote](https://www.mychangenote.com), an AI changelog tool for SaaS teams. We open-sourced this Action because grouping commits is the easy 20% of a good changelog — and we wanted to give that away. The hard 80% (turning technical commits into clear, user-facing prose) is what ChangeNote automates. If you outgrow grouped commit lines, [we'd love to help](https://www.mychangenote.com).

## License

MIT © ChangeNote — see [LICENSE](LICENSE).
