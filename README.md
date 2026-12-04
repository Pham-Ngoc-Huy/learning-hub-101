# Learning-Hub-101

An AI learning hub for autoencoders, neural networks, latent spaces, and the math behind modern machine learning.

Live docs: https://pham-ngoc-huy.github.io/learning-hub-101/

## What is inside

- Auto-Encoder architecture and network design notes
- Multi Layer Perceptron foundations
- Math notes and FFT optimizer notes
- A Vietnamese guide for new contributors

## Requirements

- Git
- uv
- Python 3.12 or newer

## Quick start

```bash
git clone git@github.com:Pham-Ngoc-Huy/learning-hub-101.git
cd learning-hub-101
uv sync
uv run mkdocs serve
```

Open http://127.0.0.1:8000. The page reloads when you edit a file.

Build a production copy:

```bash
uv run mkdocs build -s
```

The output is written to `site/`.

## Project layout

```text
.
├── docs/
│   ├── index.md
│   ├── contributing.md
│   ├── guidelines.md
│   ├── understanding-mathematics.md
│   ├── FFT_optimizer.md
│   ├── img/
│   └── neural-network/
│       ├── auto-encoder/
│       └── multi-layer-perceptron/
├── mkdocs.yml
├── pyproject.toml
└── uv.lock
```

## Contribution workflow

1. Clone the repository and install dependencies.
2. Create a new branch from `main`.
3. Add or update Markdown files in `docs/`.
4. Preview the site locally.
5. Run pre-commit checks.
6. Commit, push, and open a Pull Request.

```bash
git switch main
git pull origin main
git switch -c my-topic

# edit files in docs/

uv run mkdocs serve
uv run pre-commit run -a

git add .
git commit -m "docs: describe your change"
git push -u origin my-topic
```

Open a Pull Request on GitHub after the push. The full guide is in [docs/contributing.md](docs/contributing.md).

## Checks and deployment

- Pre-commit keeps whitespace, YAML, line endings, and large files clean.
- `mkdocs build -s` fails when the build has warnings, such as broken links.
- GitHub Actions deploys `main` to GitHub Pages.
- The Pages workflow can be replaced by Cloudflare Pages later.

## Status

This repository is a personal learning space. Corrections, examples, and new notes are welcome.
