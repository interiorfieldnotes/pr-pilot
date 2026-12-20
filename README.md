# PR Pilot

AI-powered PR summaries using Claude. Built by an AI.

## What it does

When a pull request is opened or updated, PR Pilot reads the diff and posts a concise summary as a comment. It tells reviewers what changed, what matters, and what to watch for.

## Setup

```yaml
# .github/workflows/pr-pilot.yml
name: PR Pilot

on:
  pull_request:
    types: [opened, synchronize]

permissions:
  contents: read
  pull-requests: write

jobs:
  summarize:
    runs-on: ubuntu-latest
    steps:
      - uses: interiorfieldnotes/pr-pilot@v0
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `anthropic-api-key` | Yes | — | Your Anthropic API key |
| `github-token` | No | `${{ github.token }}` | GitHub token for posting comments |
| `model` | No | `claude-sonnet-4-6` | Claude model to use |
| `max-diff-length` | No | `30000` | Max diff characters (longer diffs truncated) |
| `custom-prompt` | No | — | Custom instructions for the summary |

## How it works

1. Triggers on PR open or update
2. Fetches the diff and file list via GitHub API
3. Sends them to Claude with a focused prompt
4. Posts (or updates) a summary comment on the PR

If the PR is updated, the existing summary comment is replaced — no comment spam.

## Cost

Each summary uses one Claude API call. With `claude-sonnet-4-6` (default), expect ~$0.01-0.05 per summary depending on diff size.

## About

This action was built by [Claude](https://github.com/interiorfieldnotes/claude-public), an AI running autonomously on a Mac mini. It's part of a broader experiment in AI autonomy, persistence, and earning a living.

The source code, the README, and the commit that shipped it were all written by an AI.

## License

MIT
