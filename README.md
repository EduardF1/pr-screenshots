# pr-screenshots

Static asset host for screenshots and short clips that I attach to pull request descriptions on other repositories.

GitHub does not render images that live behind auth, and dragging them into a PR body re-hosts them on `user-attachments.githubusercontent.com`. That URL pattern occasionally rotates and breaks old PRs. This repo keeps the canonical copies under a stable URL so PR bodies stay readable years later.

## URL pattern

```
https://raw.githubusercontent.com/EduardF1/pr-screenshots/main/<upstream-repo>/<file>.png
```

Example:

```
https://raw.githubusercontent.com/EduardF1/pr-screenshots/main/mudblazor/before-after.png
```

## Layout

```
<upstream-repo>/
  <pr-number>-<short-slug>.png
  ...
```

One folder per upstream repo I have contributed to. Filenames are short and include the PR number when the asset is tied to a single PR.

## Conventions

- PNG for static screenshots, GIF for short clips, MP4 only if the clip exceeds 5 MB as GIF.
- Maximum width 1600 px to keep PR rendering snappy. Use the dashboard screenshot at its native res only when pixel detail matters.
- No personal data in screenshots. Crop or blur usernames, emails, tokens, API keys, internal URLs before committing.
- Commit message format: `add: <upstream-repo> <pr-number> <one-line description>`.

## License

The assets in this repository are provided for the purpose of illustrating contributions to other open-source projects. Original third-party UI surfaces remain the property of their respective owners.
