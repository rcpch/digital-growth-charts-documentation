# `s/`

The `s/` directory contains some simple convenience scripts to speed up and standardise working with this repository.

## Scripts

- `s/version++` creates a dated version tag for documentation releases.
  - `./s/version++` - creates a minor release tag (YYYY.MM.DD format)
  - `./s/version++ major` - major documentation revision
  - `./s/version++ minor` - minor documentation revision (default)
  - `./s/version++ patch` - patch/small documentation update
- `s/up` starts the local Zensical (documentation) server via Docker Compose.
  - `./s/up`
  - `./s/up -d` (detached)
- `s/down` stops the Docker Compose stack (keeps containers/images).
  - `./s/down`
  - `./s/down --remove-orphans`
- `s/remove-containers-and-images` stops Docker Compose and removes local images.
  - `./s/remove-containers-and-images`
- `s/lint` runs a Markdown linter (PyMarkdown) in Docker.
  - `./s/lint` checks the default docs/spec paths.
  - `./s/lint docs/about/team.md` checks a specific file.
- `s/spellcheck` runs `codespell` in Docker.
  - `./s/spellcheck` checks the default docs/spec paths.
  - `./s/spellcheck docs/about/team.md` checks a specific file.
- `s/linkcheck` runs a clean Zensical build in strict mode to validate internal links and anchors.
  - `./s/linkcheck` builds the site and fails if Zensical reports an issue.
  - Additional arguments are passed to `zensical build`.
  - `./s/linkcheck --help` shows available options.
- `s/build-pdf` builds the site in strict mode and produces the complete-site and controlled safety-documentation PDFs. Local builds, CI, Azure previews and deployments, and releases use the Python image in `Dockerfile`. Update the image tag there when upgrading Python.
- `s/docs` is the canonical documentation-preview command and delegates to `s/up`.
  - `./s/docs`
  - `./s/docs -d` (detached)
- `s/check-docs-nav` verifies that every Markdown page is either in navigation or recorded as an explicit exception.
  - `./s/check-docs-nav`
- `s/audit` resolves and checks the declared Python dependency set for published vulnerabilities.
  - `./s/audit`
