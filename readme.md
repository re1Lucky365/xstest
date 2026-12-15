Versatile-Ui/
├── .github/
│   └── workflows/
│       └── ci-versatile-ui.yml
├── docs/
│   ├── SECURITY.md
│   └── ARCHITECTURE.md
├── schemas/
│   └── ui-manifest.schema.json
├── scripts/
│   ├── validate_ui_manifest.py
│   └── seal_release_bundle.sh
├── src/
│   ├── index.html
│   ├── styles/
│   │   ├── tokens.css
│   │   └── components.css
│   └── js/
│       └── versatile-ui.js
├── tests/
│   └── test_validate_ui_manifest.py
├── .gitignore
├── .pre-commit-config.yaml
├── LICENSE
├── Makefile
├── README.md
└── ui.manifest.json
Https://github.com/re1Lucky365/Versatile-Ui
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

:root {
  --vui-bg-primary: #0d1117;
  --vui-bg-surface: #161b22;
  --vui-bg-elevated: #21262d;
  --vui-border-default: #30363d;
  --vui-border-accent: #58a6ff;

  --vui-text-primary: #f0f6fc;
  --vui-text-secondary: #8b949e;
  --vui-text-muted: #6e7681;

  --vui-accent-primary: #2f81f7;
  --vui-accent-hover: #58a6ff;
  --vui-status-ok: #3fb950;
  --vui-status-warn: #d29922;
  --vui-status-err: #f85149;

  --vui-radius-sm: 4px;
  --vui-radius-md: 8px;
  --vui-radius-lg: 12px;

  --vui-space-xs: 0.25rem;
  --vui-space-sm: 0.5rem;
  --vui-space-md: 1rem;
  --vui-space-lg: 1.5rem;
  --vui-space-xl: 2.5rem;

  --vui-font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --vui-font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
}

[data-theme="light"] {
  --vui-bg-primary: #ffffff;
  --vui-bg-surface: #f6f8fa;
  --vui-bg-elevated: #eaeef2;
  --vui-border-default: #d0d7de;
  --vui-border-accent: #0969da;

  --vui-text-primary: #1f2328;
  --vui-text-secondary: #656d76;
  --vui-text-muted: #8c959f;

  --vui-accent-primary: #0969da;
  --vui-accent-hover: #0550ae;
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

"use strict";

(() => {
  const STORAGE_KEY = "vui_theme";
  const root = document.documentElement;
  const toggleBtn = document.getElementById("vui-theme-toggle");
  const statusEl = document.getElementById("vui-integrity-status");

  function applyTheme(theme) {
    const normalized = theme === "light" ? "light" : "dark";
    root.setAttribute("data-theme", normalized);
    try {
      localStorage.setItem(STORAGE_KEY, normalized);
    } catch (_) {
      // Ignore storage errors in restricted contexts
    }
  }

  function initTheme() {
    let saved = "dark";
    try {
      saved = localStorage.getItem(STORAGE_KEY) || "dark";
    } catch (_) {
      saved = "dark";
    }
    applyTheme(saved);
  }

  if (toggleBtn) {
    toggleBtn.addEventListener("click", () => {
      const next = root.getAttribute("data-theme") === "light" ? "dark" : "light";
      applyTheme(next);
    });
  }

  if (statusEl) {
    statusEl.textContent = "CSP: STRICT | ZERO-EXTERNAL-TRACKERS";
  }

  initTheme();
})();
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta
    http-equiv="Content-Security-Policy"
    content="default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none';"
  />
  <meta name="referrer" content="no-referrer" />
  <title>Versatile-Ui — Modular Zero-Dependency UI Kit</title>
  <link rel="stylesheet" href="./styles/tokens.css" />
  <link rel="stylesheet" href="./styles/components.css" />
</head>
<body>
  <main class="vui-shell">
    <header class="vui-header">
      <div>
        <h1>Versatile-Ui</h1>
        <span id="vui-integrity-status" class="vui-badge vui-badge--ok">INITIALIZING</span>
      </div>
      <button id="vui-theme-toggle" class="vui-btn vui-btn--primary" type="button">
        Toggle Theme
      </button>
    </header>

    <section class="vui-grid" aria-label="Component Showcase">
      <article class="vui-card">
        <h2>Design Tokens</h2>
        <p>CSS custom properties supporting deterministic dark and light modes with zero runtime overhead.</p>
        <span class="vui-badge">tokens.css</span>
      </article>

      <article class="vui-card">
        <h2>Hardened CSP</h2>
        <p>Strict Content-Security-Policy blocking inline scripts, remote CDNs, and unauthorized egress.</p>
        <span class="vui-badge">default-src 'none'</span>
      </article>

      <article class="vui-card">
        <h2>Schema Governance</h2>
        <p>Every component and release artifact is validated against Draft 2020-12 JSON Schema and SHA-256 manifests.</p>
        <span class="vui-badge">ui-manifest.schema.json</span>
      </article>
    </section>
  </main>

  <script src="./js/versatile-ui.js" defer></script>
</body>
</html>
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://github.com/re1Lucky365/Versatile-Ui/schemas/ui-manifest.schema.json",
  "title": "Versatile-Ui Manifest Schema",
  "type": "object",
  "required": ["name", "version", "license", "security", "components"],
  "additionalProperties": false,
  "properties": {
    "name": {
      "type": "string",
      "const": "Versatile-Ui"
    },
    "version": {
      "type": "string",
      "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
    },
    "license": {
      "type": "string",
      "enum": ["MIT", "Apache-2.0"]
    },
    "security": {
      "type": "object",
      "required": ["csp_strict", "external_cdn_allowed", "sri_required"],
      "additionalProperties": false,
      "properties": {
        "csp_strict": { "type": "boolean", "const": true },
        "external_cdn_allowed": { "type": "boolean", "const": false },
        "sri_required": { "type": "boolean", "const": true }
      }
    },
    "components": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["id", "path", "category", "status"],
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^vui-[a-z0-9-]+$"
          },
          "path": {
            "type": "string",
            "pattern": "^src/[a-zA-Z0-9_./-]+$"
          },
          "category": {
            "type": "string",
            "enum": ["tokens", "layout", "controls", "runtime"]
          },
          "status": {
            "type": "string",
            "enum": ["stable", "beta", "deprecated"]
          }
        }
      }
    }
  }
}
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

"""Validate ui.manifest.json against Draft 2020-12 schema and verify file existence."""

from __future__ import annotations

import hashlib
import json
import sys
from pathlib import Path

from jsonschema import Draft202012Validator


def sha256_file(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def validate_repository(repo_root: Path) -> list[str]:
    errors: list[str] = []
    schema_path = repo_root / "schemas" / "ui-manifest.schema.json"
    manifest_path = repo_root / "ui.manifest.json"

    if not schema_path.is_file():
        return [f"Missing schema file: {schema_path}"]
    if not manifest_path.is_file():
        return [f"Missing manifest file: {manifest_path}"]

    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    manifest = json.loads(manifest_path.read_text(encoding="utf-8"))

    validator = Draft202012Validator(schema)
    for err in sorted(validator.iter_errors(manifest), key=lambda e: list(e.path)):
        errors.append(f"Schema error at {list(err.path)}: {err.message}")

    seen_ids: set[str] = set()
    for comp in manifest.get("components", []):
        comp_id = comp.get("id", "")
        if comp_id in seen_ids:
            errors.append(f"Duplicate component ID: {comp_id}")
        seen_ids.add(comp_id)

        rel_path = comp.get("path", "")
        target = (repo_root / rel_path).resolve()
        try:
            target.relative_to(repo_root.resolve())
        except ValueError:
            errors.append(f"Path traversal blocked for component {comp_id}: {rel_path}")
            continue

        if not target.is_file():
            errors.append(f"Missing component file for {comp_id}: {rel_path}")

    return errors


def main() -> int:
    repo_root = Path(__file__).resolve().parent.parent
    errors = validate_repository(repo_root)
    if errors:
        for error in errors:
            print(f"[ERROR] {error}", file=sys.stderr)
        return 1

    manifest = json.loads((repo_root / "ui.manifest.json").read_text(encoding="utf-8"))
    for comp in manifest["components"]:
        digest = sha256_file(repo_root / comp["path"])
        print(f"[OK] {comp['id']} -> {comp['path']} (sha256:{digest})")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

from __future__ import annotations

import json
from pathlib import Path

from scripts.validate_ui_manifest import validate_repository


def test_valid_repository_passes() -> None:
    repo_root = Path(__file__).resolve().parent.parent
    assert validate_repository(repo_root) == []


def test_missing_component_file_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    bad_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-missing",
                "path": "src/js/does-not-exist.js",
                "category": "runtime",
                "status": "stable",
            }
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(bad_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Missing component file" in e for e in errors)


def test_duplicate_component_id_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "src" / "styles").mkdir(parents=True)
    (tmp_path / "src" / "styles" / "tokens.css").write_text(":root {}", encoding="utf-8")
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    dup_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(dup_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Duplicate component ID" in e for e in errors)
name: Versatile-Ui CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install jsonschema pytest ruff black

      - name: Run Ruff & Black checks
        run: |
          ruff check scripts tests
          black --check scripts tests

      - name: Validate UI Manifest
        run: python scripts/validate_ui_manifest.py

      - name: Run pytest suite
        run: pytest -v

      - name: Seal and verify release bundle
        run: |
          bash scripts/seal_release_bundle.sh
          cd dist && sha256sum -c MANIFEST.sha256
.PHONY: validate test lint format seal clean

validate:
	python3 scripts/validate_ui_manifest.py

test:
	pytest -v

lint:
	ruff check scripts tests
	black --check scripts tests

format:
	ruff check --fix scripts tests
	black scripts tests

seal: validate test
	bash scripts/seal_release_bundle.sh

clean:
	rm -rf dist .pytest_cache __pycache__ */__pycache__
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.4
    hHttps://github.com/re1Lucky365/Versatile-Ui2026Https://github.com/re1Lucky365/Versatile-Ui0bundle.sh1manifest.py1
---

### 6. Single-Command Bootstrap Deployment

Run this from an empty local clone of `re1Lucky365/Versatile-Ui` after saving the files above to initialize permissions, verify all checks, and push to `main`:

```bash
chmod +x scripts/validate_ui_manifest.py scripts/seal_release_bundle.sh && \
make validate && \
make test && \
make seal && \
git add . && \
git commit -S -m "feat: initialize hardened Versatile-Ui architecture, schema validation, and release sealing" && \
git push -u origin main2020-1manifest.py2020-1# Versatile-Ui

Zero-dependency, CSP-hardened modular UI token and component kit governed by Draft 2020-12 JSON Schema validation and SHA-256 release manifests.

## Security & Architecture Guarantees
- **Strict Content Security Policy:** Enforces `default-src 'none'` with self-hosted scripts and stylesheets only.
- **Zero External Tracking or CDNs:** Fully self-contained static assets suitable for air-gapped or high-assurance deployments.
- **Deterministic Build & Release Sealing:** `scripts/seal_release_bundle.sh` generates read-only (`chmod a-w`) staged artifacts and a verified `MANIFEST.sha256`.

## Quick Start
```bash
# Validate component manifest against Draft 2020-12 JSON Schema
make validate

# Run test suite
make test

# Build and cryptographically seal release archive
make seal
2020-1MIT License

Copyright (c) 2026 Robert Edward Evans (re1Lucky365)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
2020-1dist/
.pytest_cache/
__pycache__/
*.py[cod]
.venv/
venv/
.DS_Store
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.4
    hooks:
      - id: ruff
      - id: ruff-format
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
.PHONY: validate test lint format seal clean

validate:
	python3 scripts/validate_ui_manifest.py

test:
	pytest -v

lint:
	ruff check scripts tests
	black --check scripts tests

format:
	ruff check --fix scripts tests
	black scripts tests

seal: validate test
	bash scripts/seal_release_bundle.sh

clean:
	rm -rf dist .pytest_cache __pycache__ */__pycache__
name: Versatile-Ui CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install jsonschema pytest ruff black

      - name: Run Ruff & Black checks
        run: |
          ruff check scripts tests
          black --check scripts tests

      - name: Validate UI Manifest
        run: python scripts/validate_ui_manifest.py

      - name: Run pytest suite
        run: pytest -v

      - name: Seal and verify release bundle
        run: |
          bash scripts/seal_release_bundle.sh
          cd dist && sha256sum -c MANIFEST.sha256
3.1# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

from __future__ import annotations

import json
from pathlib import Path

from scripts.validate_ui_manifest import validate_repository


def test_valid_repository_passes() -> None:
    repo_root = Path(__file__).resolve().parent.parent
    assert validate_repository(repo_root) == []


def test_missing_component_file_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    bad_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-missing",
                "path": "src/js/does-not-exist.js",
                "category": "runtime",
                "status": "stable",
            }
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(bad_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Missing component file" in e for e in errors)


def test_duplicate_component_id_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "src" / "styles").mkdir(parents=True)
    (tmp_path / "src" / "styles" / "tokens.css").write_text(":root {}", encoding="utf-8")
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    dup_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(dup_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Duplicate component ID" in e for e in errors)
3.1#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

"""Validate ui.manifest.json against Draft 2020-12 schema and verify file existence."""

from __future__ import annotations

import hashlib
import json
import sys
from pathlib import Path

from jsonschema import Draft202012Validator


def sha256_file(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def validate_repository(repo_root: Path) -> list[str]:
    errors: list[str] = []
    schema_path = repo_root / "schemas" / "ui-manifest.schema.json"
    manifest_path = repo_root / "ui.manifest.json"

    if not schema_path.is_file():
        return [f"Missing schema file: {schema_path}"]
    if not manifest_path.is_file():
        return [f"Missing manifest file: {manifest_path}"]

    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    manifest = json.loads(manifest_path.read_text(encoding="utf-8"))

    validator = Draft202012Validator(schema)
    for err in sorted(validator.iter_errors(manifest), key=lambda e: list(e.path)):
        errors.append(f"Schema error at {list(err.path)}: {err.message}")

    seen_ids: set[str] = set()
    for comp in manifest.get("components", []):
        comp_id = comp.get("id", "")
        if comp_id in seen_ids:
            errors.append(f"Duplicate component ID: {comp_id}")
        seen_ids.add(comp_id)

        rel_path = comp.get("path", "")
        target = (repo_root / rel_path).resolve()
        try:
            target.relative_to(repo_root.resolve())
        except ValueError:
            errors.append(f"Path traversal blocked for component {comp_id}: {rel_path}")
            continue

        if not target.is_file():
            errors.append(f"Missing component file for {comp_id}: {rel_path}")

    return errors


def main() -> int:
    repo_root = Path(__file__).resolve().parent.parent
    errors = validate_repository(repo_root)
    if errors:
        for error in errors:
            print(f"[ERROR] {error}", file=sys.stderr)
        return 1

    manifest = json.loads((repo_root / "ui.manifest.json").read_text(encoding="utf-8"))
    for comp in manifest["components"]:
        digest = sha256_file(repo_root / comp["path"])
        print(f"[OK] {comp['id']} -> {comp['path']} (sha256:{digest})")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
3.1path.is{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://github.com/re1Lucky365/Versatile-Ui/schemas/ui-manifest.schema.json",
  "title": "Versatile-Ui Manifest Schema",
  "type": "object",
  "required": ["name", "version", "license", "security", "components"],
  "additionalProperties": false,
  "properties": {
    "name": {
      "type": "string",
      "const": "Versatile-Ui"
    },
    "version": {
      "type": "string",
      "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
    },
    "license": {
      "type": "string",
      "enum": ["MIT", "Apache-2.0"]
    },
    "security": {
      "type": "object",
      "required": ["csp_strict", "external_cdn_allowed", "sri_required"],
      "additionalProperties": false,
      "properties": {
        "csp_strict": { "type": "boolean", "const": true },
        "external_cdn_allowed": { "type": "boolean", "const": false },
        "sri_required": { "type": "boolean", "const": true }
      }
    },
    "components": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["id", "path", "category", "status"],
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^vui-[a-z0-9-]+$"
          },
          "path": {
            "type": "string",
            "pattern": "^src/[a-zA-Z0-9_./-]+$"
          },
          "category": {
            "type": "string",
            "enum": ["tokens", "layout", "controls", "runtime"]
          },
          "status": {
            "type": "string",
            "enum": ["stable", "beta", "deprecated"]
          }
        }
      }
    }
  }
}
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
https://json-schema.org/draft/2020-12/schema<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta
    http-equiv="Content-Security-Policy"
    content="default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none';"
  />
  <meta name="referrer" content="no-referrer" />
  <title>Versatile-Ui — Modular Zero-Dependency UI Kit</title>
  <link rel="stylesheet" href="./styles/tokens.css" />
  <link rel="stylesheet" href="./styles/components.css" />
</head>
<body>
  <main class="vui-shell">
    <header class="vui-header">
      <div>
        <h1>Versatile-Ui</h1>
        <span id="vui-integrity-status" class="vui-badge vui-badge--ok">INITIALIZING</span>
      </div>
      <button id="vui-theme-toggle" class="vui-btn vui-btn--primary" type="button">
        Toggle Theme
      </button>
    </header>

    <section class="vui-grid" aria-label="Component Showcase">
      <article class="vui-card">
        <h2>Design Tokens</h2>
        <p>CSS custom properties supporting deterministic dark and light modes with zero runtime overhead.</p>
        <span class="vui-badge">tokens.css</span>
      </article>

      <article class="vui-card">
        <h2>Hardened CSP</h2>
        <p>Strict Content-Security-Policy blocking inline scripts, remote CDNs, and unauthorized egress.</p>
        <span class="vui-badge">default-src 'none'</span>
      </article>

      <article class="vui-card">
        <h2>Schema Governance</h2>
        <p>Every component and release artifact is validated against Draft 2020-12 JSON Schema and SHA-256 manifests.</p>
        <span class="vui-badge">ui-manifest.schema.json</span>
      </article>
    </section>
  </main>

  <script src="./js/versatile-ui.js" defer></script>
</body>
</html>
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

"use strict";

(() => {
  const STORAGE_KEY = "vui_theme";
  const root = document.documentElement;
  const toggleBtn = document.getElementById("vui-theme-toggle");
  const statusEl = document.getElementById("vui-integrity-status");

  function applyTheme(theme) {
    const normalized = theme === "light" ? "light" : "dark";
    root.setAttribute("data-theme", normalized);
    try {
      localStorage.setItem(STORAGE_KEY, normalized);
    } catch (_) {
      // Ignore storage errors in restricted contexts
    }
  }

  function initTheme() {
    let saved = "dark";
    try {
      saved = localStorage.getItem(STORAGE_KEY) || "dark";
    } catch (_) {
      saved = "dark";
    }
    applyTheme(saved);
  }

  if (toggleBtn) {
    toggleBtn.addEventListener("click", () => {
      const next = root.getAttribute("data-theme") === "light" ? "dark" : "light";
      applyTheme(next);
    });
  }

  if (statusEl) {
    statusEl.textContent = "CSP: STRICT | ZERO-EXTERNAL-TRACKERS";
  }

  initTheme();
})();
0.1/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
0.1/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

"use strict";

(() => {
  const STORAGE_KEY = "vui_theme";
  const root = document.documentElement;
  const toggleBtn = document.getElementById("vui-theme-toggle");
  const statusEl = document.getElementById("vui-integrity-status");

  function applyTheme(theme) {
    const normalized = theme === "light" ? "light" : "dark";
    root.setAttribute("data-theme", normalized);
    try {
      localStorage.setItem(STORAGE_KEY, normalized);
    } catch (_) {
      // Ignore storage errors in restricted contexts
    }
  }

  function initTheme() {
    let saved = "dark";
    try {
      saved = localStorage.getItem(STORAGE_KEY) || "dark";
    } catch (_) {
      saved = "dark";
    }
    applyTheme(saved);
  }

  if (toggleBtn) {
    toggleBtn.addEventListener("click", () => {
      const next = root.getAttribute("data-theme") === "light" ? "dark" : "light";
      applyTheme(next);
    });
  }

  if (statusEl) {
    statusEl.textContent = "CSP: STRICT | ZERO-EXTERNAL-TRACKERS";
  }

  initTheme();
})();
1./* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

:root {
  --vui-bg-primary: #0d1117;
  --vui-bg-surface: #161b22;
  --vui-bg-elevated: #21262d;
  --vui-border-default: #30363d;
  --vui-border-accent: #58a6ff;

  --vui-text-primary: #f0f6fc;
  --vui-text-secondary: #8b949e;
  --vui-text-muted: #6e7681;

  --vui-accent-primary: #2f81f7;
  --vui-accent-hover: #58a6ff;
  --vui-status-ok: #3fb950;
  --vui-status-warn: #d29922;
  --vui-status-err: #f85149;

  --vui-radius-sm: 4px;
  --vui-radius-md: 8px;
  --vui-radius-lg: 12px;

  --vui-space-xs: 0.25rem;
  --vui-space-sm: 0.5rem;
  --vui-space-md: 1rem;
  --vui-space-lg: 1.5rem;
  --vui-space-xl: 2.5rem;

  --vui-font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --vui-font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
}

[data-theme="light"] {
  --vui-bg-primary: #ffffff;
  --vui-bg-surface: #f6f8fa;
  --vui-bg-elevated: #eaeef2;
  --vui-border-default: #d0d7de;
  --vui-border-accent: #0969da;

  --vui-text-primary: #1f2328;
  --vui-text-secondary: #656d76;
  --vui-text-muted: #8c959f;

  --vui-accent-primary: #0969da;
  --vui-accent-hover: #0550ae;
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

:root {
  --vui-bg-primary: #0d1117;
  --vui-bg-surface: #161b22;
  --vui-bg-elevated: #21262d;
  --vui-border-default: #30363d;
  --vui-border-accent: #58a6ff;

  --vui-text-primary: #f0f6fc;
  --vui-text-secondary: #8b949e;
  --vui-text-muted: #6e7681;

  --vui-accent-primary: #2f81f7;
  --vui-accent-hover: #58a6ff;
  --vui-status-ok: #3fb950;
  --vui-status-warn: #d29922;
  --vui-status-err: #f85149;

  --vui-radius-sm: 4px;
  --vui-radius-md: 8px;
  --vui-radius-lg: 12px;

  --vui-space-xs: 0.25rem;
  --vui-space-sm: 0.5rem;
  --vui-space-md: 1rem;
  --vui-space-lg: 1.5rem;
  --vui-space-xl: 2.5rem;

  --vui-font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --vui-font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
}

[data-theme="light"] {
  --vui-bg-primary: #ffffff;
  --vui-bg-surface: #f6f8fa;
  --vui-bg-elevated: #eaeef2;
  --vui-border-default: #d0d7de;
  --vui-border-accent: #0969da;

  --vui-text-primary: #1f2328;
  --vui-text-secondary: #656d76;
  --vui-text-muted: #8c959f;

  --vui-accent-primary: #0969da;
  --vui-accent-hover: #0550ae;
}
1.Versatile-Ui/
├── .github/
│   └── workflows/
│       └── ci-versatile-ui.yml
├── docs/
│   ├── SECURITY.md
│   └── ARCHITECTURE.md
├── schemas/
│   └── ui-manifest.schema.json
├── scripts/
│   ├── validate_ui_manifest.py
│   └── seal_release_bundle.sh
├── src/
│   ├── index.html
│   ├── styles/
│   │   ├── tokens.css
│   │   └── components.css
│   └── js/
│       └── versatile-ui.js
├── tests/
│   └── test_validate_ui_manifest.py
├── .gitignore
├── .pre-commit-config.yaml
├── LICENSE
├── Makefile
├── README.md
└── ui.manifest.json
Https://www.facebook.com/share/18qBNKrWXi/Restricthttps://www.facebook.com/share/18qBNKrWXi/Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
apiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: adpbetty-master-protection-global-pipeline
  namespace: adpbetty-diode-core
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

identity_and_conduct_rules:
  no_corruption_or_bribery: true
  no_lying_or_fabricated_telemetry: true
  no_extortion_or_coercive_holds: true
  no_unauthorized_copying_or_ip_theft: true
  no_cheating_or_policy_bypass: true
  no_gossip_or_unverified_rumor_propagation: true

global_pipeline_sources:
  allowlisted_sources:
    - "node-1"
    - "node-2"
    - "canonical-diode"
    - "global-news-feed"
    - "regional-collector"
  require_signed_feed_manifest: true
  require_source_and_collector_attestation: true

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks_before_resolve: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources:
          - "node-1"
          - "node-2"
          - "canonical-diode"
          - "global-news-feed"
          - "regional-collector"
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.jsonl"
      - ledger_checksum_manifest: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_64Https://www.facebook.com/share/18qBNKrWXi/Restricthttps://www.facebook.com/share/18qBNKrWXi/Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
apiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: adpbetty-master-protection-global-pipeline
  namespace: adpbetty-diode-core
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

identity_and_conduct_rules:
  no_corruption_or_bribery: true
  no_lying_or_fabricated_telemetry: true
  no_extortion_or_coercive_holds: true
  no_unauthorized_copying_or_ip_theft: true
  no_cheating_or_policy_bypass: true
  no_gossip_or_unverified_rumor_propagation: true

global_pipeline_sources:
  allowlisted_sources:
    - "node-1"
    - "node-2"
    - "canonical-diode"
    - "global-news-feed"
    - "regional-collector"
  require_signed_feed_manifest: true
  require_source_and_collector_attestation: true

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks_before_resolve: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources:
          - "node-1"
          - "node-2"
          - "canonical-diode"
          - "global-news-feed"
          - "regional-collector"
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.jsonl"
      - ledger_checksum_manifest: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_128batch_001.jsonl128batch_001.jsonl1734139200services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  vault-ingest:
    image: python:3.12-slim
    container_name: adpbetty-vault-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    environment:
      - ADPBETTY_TRUST_ANCHOR_HEX=${ADPBETTY_TRUST_ANCHOR_HEX}
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./vault:/data/vault:rw
    command:
      - python3
      - /app/pipeline/adpbetty_vault_pipeline.py
      - --inbox-dir
      - /data/inbox
      - --vault-dir
      - /data/vault
1734139200governance.adpbetty.io/v11734139200# Copyright (c) 2026 adpBetty Governance. All Rights Reserved.
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
#!/usr/bin/env python3
"""adpBetty One-Way-In / No-Way-Out Investigative Global Data Vault Pipeline."""

from __future__ import annotations

import argparse
import hashlib
import hmac
import json
import os
import stat
import sys
from dataclasses import dataclass
from pathlib import Path
from typing import Any

MAX_YEARS = 999_000_000_000  # +/- 999 billion years
YEAR_BIAS = 1_000_000_000_000  # 10^12 offset so negative years sort positively
MAX_SUBYEAR_NS = 31_622_400_000_000_000  # Leap-year nanosecond upper bound

ALLOWED_SOURCES = frozenset({
    "node-1",
    "node-2",
    "canonical-diode",
    "global-news-feed",
    "regional-collector",
})

REQUIRED_FIELDS = frozenset({
    "record_id",
    "batch_id",
    "source",
    "identity_proof",
    "epoch_year",
    "subyear_ns",
    "parent_sha256",
    "payload",
})


class PolicyViolationError(RuntimeError):
    """Raised on any DecaloguePlatformPolicy invariant breach (fail-closed)."""


@dataclass(frozen=True)
class TimelineCoord:
    epoch_year: int
    subyear_ns: int
    stratum: str
    sortable_hex: str


def encode_deep_time(epoch_year: int, subyear_ns: int) -> TimelineCoord:
    """Map an event across +/- 999 billion years into a 128-bit sortable key."""
    if not (-MAX_YEARS <= epoch_year <= MAX_YEARS):
        raise PolicyViolationError(f"epoch_year out of +/-999B range: {epoch_year}")
    if not (0 <= subyear_ns < MAX_SUBYEAR_NS):
        raise PolicyViolationError(f"subyear_ns out of bounds: {subyear_ns}")

    if epoch_year < -10_000_000:
        stratum = "S0_COSMIC_DEEP"
    elif epoch_year < 1970:
        stratum = "S1_PALEO_HISTORIC"
    elif epoch_year <= 2260:
        stratum = "S2_MODERN_LIVE"
    else:
        stratum = "S3_DEEP_FUTURE"

    biased_year = epoch_year + YEAR_BIAS
    packed = (biased_year << 64) | subyear_ns
    return TimelineCoord(
        epoch_year=epoch_year,
        subyear_ns=subyear_ns,
        stratum=stratum,
        sortable_hex=f"{packed:032x}",
    )


def assert_no_symlinks(path: Path, root: Path) -> None:
    """Commandment II: Deny symlinks BEFORE resolving paths."""
    current = root
    if current.is_symlink():
        raise PolicyViolationError(f"Symlink forbidden at root: {current}")
    rel = path.relative_to(root)
    for part in rel.parts:
        current = current / part
        if current.is_symlink():
            raise PolicyViolationError(f"Symlink forbidden: {current}")


def verify_identity_proof(record: dict[str, Any], trust_anchor_key: bytes) -> str:
    """Commandment III & IX: Verify cryptographic identity proof over canonical fields."""
    source = record["source"]
    if source not in ALLOWED_SOURCES:
        raise PolicyViolationError(f"Untrusted source rejected: {source}")

    proof = record["identity_proof"]
    if not isinstance(proof, dict) or proof.get("alg") != "HMAC-SHA256":
        raise PolicyViolationError("Unsupported or missing identity_proof algorithm")

    canonical_claim = json.dumps(
        {
            "record_id": record["record_id"],
            "batch_id": record["batch_id"],
            "source": source,
            "signer_id": proof.get("signer_id", ""),
            "epoch_year": record["epoch_year"],
            "subyear_ns": record["subyear_ns"],
            "parent_sha256": record["parent_sha256"],
            "payload": record["payload"],
        },
        sort_keys=True,
        separators=(",", ":"),
    ).encode("utf-8")

    expected_sig = hmac.new(trust_anchor_key, canonical_claim, hashlib.sha256).hexdigest()
    provided_sig = str(proof.get("sig", ""))
    if not hmac.compare_digest(expected_sig, provided_sig):
        raise PolicyViolationError(f"Identity proof signature mismatch for {record['record_id']}")

    return hashlib.sha256(canonical_claim).hexdigest()


def merkle_root_sha256(leaf_hashes: list[str]) -> str:
    """RFC 9162 domain-separated binary Merkle tree root."""
    if not leaf_hashes:
        return hashlib.sha256(b"").hexdigest()

    level = [
        hashlib.sha256(b"\x00" + bytes.fromhex(h)).digest()
        for h in leaf_hashes
    ]
    while len(level) > 1:
        next_level: list[bytes] = []
        for i in range(0, len(level), 2):
            left = level[i]
            right = level[i + 1] if i + 1 < len(level) else left
            next_level.append(hashlib.sha256(b"\x01" + left + right).digest())
        level = next_level
    return level[0].hex()


def seal_worm_file(target: Path, content: str) -> str:
    """Commandment VI: Write once and lock read-only (0440); never overwrite."""
    if target.exists():
        raise PolicyViolationError(f"WORM violation: target already exists: {target}")
    target.parent.mkdir(parents=True, exist_ok=True)
    with open(target, "x", encoding="utf-8") as fh:
        fh.write(content)
    os.chmod(target, stat.S_IRUSR | stat.S_IRGRP)  # 0440
    return hashlib.sha256(content.encode("utf-8")).hexdigest()


def run_pipeline(inbox_dir: Path, vault_dir: Path, trust_anchor_key: bytes) -> None:
    # Commandment IV: Check Sabbath Quiescence lockfile before touching data
    if (inbox_dir / ".SABBATH_QUIESCE").exists():
        raise PolicyViolationError("Quiescence window active (.SABBATH_QUIESCE); ingest halted.")

    manifest_path = inbox_dir / "MANIFEST.sha256"
    assert_no_symlinks(manifest_path, inbox_dir)
    if not manifest_path.is_file():
        raise PolicyViolationError("Missing single manifest authority: MANIFEST.sha256")

    seen_hashes: set[str] = set()
    ledger_path = vault_dir / "LEDGER.jsonl"
    prev_ledger_hash = "0" * 64

    if ledger_path.exists():
        with open(ledger_path, "r", encoding="utf-8") as existing:
            for line in existing:
                if line.strip():
                    entry = json.loads(line)
                    seen_hashes.add(entry["record_sha256"])
                    prev_ledger_hash = entry["chain_sha256"]

    new_entries: list[dict[str, Any]] = []
    leaf_hashes: list[str] = []

    for line in manifest_path.read_text(encoding="utf-8").splitlines():
        if not line.strip():
            continue
        expected_hash, rel_name = line.strip().split(maxsplit=1)
        rel_name = rel_name.lstrip("*")
        batch_file = inbox_dir / rel_name
        assert_no_symlinks(batch_file, inbox_dir)

        raw_bytes = batch_file.read_bytes()
        actual_hash = hashlib.sha256(raw_bytes).hexdigest()
        if not hmac.compare_digest(expected_hash, actual_hash):
            raise PolicyViolationError(f"Manifest SHA-256 mismatch on {rel_name}")

        for raw_line in raw_bytes.decode("utf-8").splitlines():
            if not raw_line.strip():
                continue
            record = json.loads(raw_line)
            missing = REQUIRED_FIELDS - record.keys()
            if missing:
                raise PolicyViolationError(f"Missing lineage/identity fields: {sorted(missing)}")

            record_sha256 = verify_identity_proof(record, trust_anchor_key)
            if record_sha256 in seen_hashes:
                continue  # Deterministic deduplication

            coord = encode_deep_time(int(record["epoch_year"]), int(record["subyear_ns"]))
            chain_material = f"{prev_ledger_hash}:{record_sha256}:{coord.sortable_hex}".encode("utf-8")
            chain_sha256 = hashlib.sha256(chain_material).hexdigest()

            sealed_entry = {
                "record_id": record["record_id"],
                "batch_id": record["batch_id"],
                "source": record["source"],
                "parent_sha256": record["parent_sha256"],
                "record_sha256": record_sha256,
                "prev_chain_sha256": prev_ledger_hash,
                "chain_sha256": chain_sha256,
                "timeline": {
                    "epoch_year": coord.epoch_year,
                    "subyear_ns": coord.subyear_ns,
                    "stratum": coord.stratum,
                    "sortable_hex": coord.sortable_hex,
                },
                "payload": record["payload"],
            }
            new_entries.append(sealed_entry)
            leaf_hashes.append(chain_sha256)
            seen_hashes.add(record_sha256)
            prev_ledger_hash = chain_sha256

    if not new_entries:
        print("[OK] Zero new unique records to seal.")
        return

    batch_merkle_root = merkle_root_sha256(leaf_hashes)
    shard_id = batch_merkle_root[:16]
    shard_path = vault_dir / "shards" / f"vault_shard_{shard_id}.jsonl"
    shard_body = "".join(json.dumps(e, sort_keys=True) + "\n" for e in new_entries)
    shard_sha256 = seal_worm_file(shard_path, shard_body)

    # Append to master hash-chained ledger and refresh LEDGER.sha256
    with open(ledger_path, "a", encoding="utf-8") as ledger_fh:
        ledger_fh.write(shard_body)

    ledger_digest = hashlib.sha256(ledger_path.read_bytes()).hexdigest()
    (vault_dir / "LEDGER.sha256").write_text(f"{ledger_digest}  LEDGER.jsonl\n", encoding="utf-8")

    sth_path = vault_dir / "merkle" / f"STH_{shard_id}.json"
    sth_doc = json.dumps(
        {
            "merkle_root_sha256": batch_merkle_root,
            "leaf_count": len(leaf_hashes),
            "shard_file": shard_path.name,
            "shard_sha256": shard_sha256,
            "head_chain_sha256": prev_ledger_hash,
        },
        indent=2,
        sort_keys=True,
    ) + "\n"
    seal_worm_file(sth_path, sth_doc)
    print(f"[SEALED] {len(new_entries)} records -> shard={shard_path.name} merkle_root={batch_merkle_root}")


def main() -> int:
    parser = argparse.ArgumentParser(description="adpBetty Global Data Vault Ingestion")
    parser.add_argument("--inbox-dir", type=Path, required=True)
    parser.add_argument("--vault-dir", type=Path, required=True)
    args = parser.parse_args()

    key_hex = os.environ.get("ADPBETTY_TRUST_ANCHOR_HEX", "")
    if len(key_hex) < 64:
        print("[FAIL-CLOSED] Missing 256-bit ADPBETTY_TRUST_ANCHOR_HEX", file=sys.stderr)
        return 2

    try:
        run_pipeline(args.inbox_dir, args.vault_dir, bytes.fromhex(key_hex))
    except PolicyViolationError as exc:
        print(f"[FAIL-CLOSED] Policy violation: {exc}", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
2https://www.facebook.com/share/18qBNKrWXi/Restrict2https://www.facebook.com/share/18qBNKrWXi/Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
apiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: adpbetty-master-protection-global-pipeline
  namespace: adpbetty-diode-core
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

identity_and_conduct_rules:
  no_corruption_or_bribery: true
  no_lying_or_fabricated_telemetry: true
  no_extortion_or_coercive_holds: true
  no_unauthorized_copying_or_ip_theft: true
  no_cheating_or_policy_bypass: true
  no_gossip_or_unverified_rumor_propagation: true

global_pipeline_sources:
  allowlisted_sources:
    - "node-1"
    - "node-2"
    - "canonical-diode"
    - "global-news-feed"
    - "regional-collector"
  require_signed_feed_manifest: true
  require_source_and_collector_attestation: true

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks_before_resolve: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources:
          - "node-1"
          - "node-2"
          - "canonical-diode"
          - "global-news-feed"
          - "regional-collector"
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.jsonl"
      - ledger_checksum_manifest: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_tenant_reads: true
https://play.google.com/store/ahttps://www.facebook.com/share/18qBNKrWXi/Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
apiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: adpbetty-master-protection-global-pipeline
  namespace: adpbetty-diode-core
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

identity_and_conduct_rules:
  no_corruption_or_bribery: true
  no_lying_or_fabricated_telemetry: true
  no_extortion_or_coercive_holds: true
  no_unauthorized_copying_or_ip_theft: true
  no_cheating_or_policy_bypass: true
  no_gossip_or_unverified_rumor_propagation: true

global_pipeline_sources:
  allowlisted_sources:
    - "node-1"
    - "node-2"
    - "canonical-diode"
    - "global-news-feed"
    - "regional-collector"
  require_signed_feed_manifest: true
  require_source_and_collector_attestation: true

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks_before_resolve: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources:
          - "node-1"
          - "node-2"
          - "canonical-diode"
          - "global-news-feed"
          - "regional-collector"
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.jsonl"
      - ledger_checksum_manifest: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_tenant_reads: true
https://play.google.com/store/apps/details?id=com.scopely.monopolygo#!/us[Unit]
Description=adpBetty One-Way-In No-Way-Out Decalogue Ingestion Engine
After=local-fs.target
ConditionPathExists=/srv/adpbetty/inbox/MANIFEST.sha256
ConditionPathExists=!/srv/adpbetty/inbox/.SABBATH_QUIESCE

[Service]
Type=oneshot
User=65534
Group=65534
PrivateNetwork=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectSystem=strict
ProtectHome=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
NoNewPrivileges=yes
CapabilityBoundingSet=
RestrictAddressFamilies=AF_UNIX
LockPersonality=yes
MemoryDenyWriteExecute=yes
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
CPUQuota=100%
MemoryMax=512M
TasksMax=64
ReadOnlyPaths=/srv/adpbetty/inbox
ReadWritePaths=/srv/adpbetty/out
ExecStartPre=/usr/bin/sha256sum --strict --check /srv/adpbetty/inbox/MANIFEST.sha256
WorkingDirectory=/srv/adpbetty/inbox
ExecStart=/usr/bin/python3 /opt/adpbetty/ingest.py --input-dir /srv/adpbetty/inbox --out-dir /srv/adpbetty/out --tenant-id adpbetty-core

[Install]
WantedBy=multi-user.target
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: adpbetty-no-way-out
  namespace: adpbetty-diode-core
spec:
  podSelector:
    matchLabels:
      app: adpbetty-diode-ingest
  policyTypes:
    - Ingress
    - Egress
  ingress: []
  egress: []
---
apiVersion: v1
kind: Pod
metadata:
  name: adpbetty-diode-ingest
  namespace: adpbetty-diode-core
  labels:
    app: adpbetty-diode-ingest
spec:
  runtimeClassName: gvisor
  restartPolicy: Never
  automountServiceAccountToken: false
  hostNetwork: false
  hostPID: false
  hostIPC: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    runAsGroup: 65534
    fsGroup: 65534
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: diode-engine
      image: ghcr.io/adpbetty/diode-ingest@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
      args:
        - "--input-dir=/data/inbox"
        - "--out-dir=/data/out"
        - "--tenant-id=adpbetty-core"
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      resources:
        requests:
          cpu: "250m"
          memory: "256Mi"
        limits:
          cpu: "1000m"
          memory: "512Mi"
      volumeMounts:
        - name: inbox
          mountPath: /data/inbox
          readOnly: true
        - name: sealed-out
          mountPath: /data/out
          readOnly: false
  volumes:
    - name: inbox
      hostPath:
        path: /srv/adpbetty/inbox
        type: Directory
    - name: sealed-out
      hostPath:
        path: /srv/adpbetty/out
        type: Directory
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""Automated verification tests for DecaloguePlatformPolicy invariants (Commandments I–X)."""

from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

from ingest import ingest_batches


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _valid_record(**overrides) -> dict:
    base = {
        "source": "global-news-feed",
        "ts": 1765742400,
        "batch_id": "batch-2026-12-14-001",
        "parent_sha256": "a" * 64,
        "spdx_license": "Apache-2.0",
        "tenant_id": "adpbetty-core",
        "headline": "Verified global telemetry event",
    }
    base.update(overrides)
    return base


def _stage_batch(inbox: Path, filename: str, records: list[dict]) -> str:
    payload = ("\n".join(json.dumps(r) for r in records) + "\n").encode("utf-8")
    target = inbox / filename
    target.write_bytes(payload)
    digest = _sha256(payload)
    (inbox / "MANIFEST.sha256").write_text(f"{digest}  {filename}\n", encoding="utf-8")
    return digest


def test_happy_path_seals_and_chains_ledger(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()

    rec1 = _valid_record(headline="Event A")
    rec2 = _valid_record(headline="Event B")
    # Duplicate of rec1 should be deterministically skipped (Commandment IX)
    _stage_batch(inbox, "feed_01.jsonl", [rec1, rec2, rec1])

    rc = ingest_batches(inbox, out, "adpbetty-core")
    assert rc == 0

    tenant_out = out / "adpbetty-core"
    sealed = tenant_out / "feed_01.jsonl.sealed.jsonl"
    ledger = tenant_out / "LEDGER.jsonl"
    ledger_sha = tenant_out / "LEDGER.sha256"

    assert sealed.is_file()
    assert (sealed.stat().st_mode & 0o777) == 0o440
    lines = sealed.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2

    entry = json.loads(ledger.read_text(encoding="utf-8").splitlines()[0])
    assert entry["record_count"] == 2
    assert ledger_sha.read_text(encoding="utf-8").startswith(_sha256(ledger.read_bytes()))


def test_commandment_i_missing_manifest_fails_closed(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()
    assert ingest_batches(inbox, out, "adpbetty-core") == 1


def test_commandment_ii_symlink_rejected_before_resolve(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()

    real_file = inbox / "real.jsonl"
    payload = (json.dumps(_valid_record()) + "\n").encode("utf-8")
    real_file.write_bytes(payload)

    link_file = inbox / "alias.jsonl"
    link_file.symlink_to(real_file)
    (inbox / "MANIFEST.sha256").write_text(f"{_sha256(payload)}  alias.jsonl\n", encoding="utf-8")

    with pytest.raises(RuntimeError, match=r"VIOLATION \[II\]"):
        ingest_batches(inbox, out, "adpbetty-core")


def test_commandment_iii_disallowed_source_rejected(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()
    _stage_batch(inbox, "bad_src.jsonl", [_valid_record(source="untrusted-scraper")])

    with pytest.raises(RuntimeError, match=r"VIOLATION \[III\]"):
        ingest_batches(inbox, out, "adpbetty-core")


def test_commandment_iv_sabbath_quiesce_halts_ingest(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()
    _stage_batch(inbox, "feed.jsonl", [_valid_record()])
    (inbox / ".SABBATH_QUIESCE").touch()

    assert ingest_batches(inbox, out, "adpbetty-core") == 1


def test_commandment_v_missing_lineage_rejected(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()
    _stage_batch(inbox, "orphan.jsonl", [_valid_record(parent_sha256="not-a-valid-sha256")])

    with pytest.raises(RuntimeError, match=r"VIOLATION \[V\]"):
        ingest_batches(inbox, out, "adpbetty-core")


def test_commandment_vi_worm_forbids_overwrite(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()
    _stage_batch(inbox, "once.jsonl", [_valid_record()])

    assert ingest_batches(inbox, out, "adpbetty-core") == 0
    assert ingest_batches(inbox, out, "adpbetty-core") == 1


def test_commandment_viii_missing_spdx_rejected(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()
    _stage_batch(inbox, "unlicensed.jsonl", [_valid_record(spdx_license="")])

    with pytest.raises(RuntimeError, match=r"VIOLATION \[VIII\]"):
        ingest_batches(inbox, out, "adpbetty-core")


def test_commandment_ix_tampered_batch_or_ledger_detected(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()
    _stage_batch(inbox, "b1.jsonl", [_valid_record(headline="One")])
    assert ingest_batches(inbox, out, "adpbetty-core") == 0

    # Tamper with LEDGER.jsonl after sealing
    ledger = out / "adpbetty-core" / "LEDGER.jsonl"
    ledger.write_text(ledger.read_text(encoding="utf-8") + '{"tamper":true}\n', encoding="utf-8")

    _stage_batch(inbox, "b2.jsonl", [_valid_record(headline="Two")])
    with pytest.raises(RuntimeError, match=r"VIOLATION \[IX\]"):
        ingest_batches(inbox, out, "adpbetty-core")


def test_commandment_x_cross_tenant_record_rejected(tmp_path: Path) -> None:
    inbox = tmp_path / "inbox"
    out = tmp_path / "out"
    inbox.mkdir()
    out.mkdir()
    _stage_batch(inbox, "leak.jsonl", [_valid_record(tenant_id="other-tenant")])

    with pytest.raises(RuntimeError, match=r"VIOLATION \[X\]"):
        ingest_batches(inbox, out, "adpbetty-core")
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""One-way-in, no-way-out deterministic ingestion engine bound by the Ten Commandments."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import socket
import sys
from datetime import datetime, timezone
from pathlib import Path

SHA256_HEX_RE = re.compile(r"^[0-9a-f]{64}$")
SHA256_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")
TENANT_ID_RE = re.compile(r"^[a-z0-9][a-z0-9_-]{1,62}$")
SPDX_ID_RE = re.compile(r"^[A-Za-z0-9.+-]+$")

ALLOWED_SOURCES = frozenset(
    {
        "node-1",
        "node-2",
        "canonical-diode",
        "global-news-feed",
        "regional-collector",
    }
)
GENESIS_HASH = "0" * 64


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def assert_no_symlinks_in_tree(base_dir: Path, rel_path: Path) -> None:
    """Commandment II: Reject symlinks on base_dir and every intermediate path component before resolve()."""
    if base_dir.is_symlink():
        raise RuntimeError(f"VIOLATION [II]: Base directory is a symlink: {base_dir}")
    current = base_dir
    for part in rel_path.parts:
        current = current / part
        if current.is_symlink():
            raise RuntimeError(f"VIOLATION [II]: Symlink detected in path: {current}")


def assert_no_way_out_egress() -> None:
    """Commandment VII: Verify outbound network egress is disabled at runtime."""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(0.2)
        sock.connect(("192.0.2.1", 9))
        sock.close()
        raise RuntimeError("VIOLATION [VII]: Outbound network route exists; no-way-out invariant broken.")
    except OSError:
        pass


def verify_and_load_ledger(ledger_path: Path, ledger_sha_path: Path) -> tuple[str, set[str]]:
    """Commandment IX & VI: Verify LEDGER.sha256 and validate the append-only hash chain."""
    prev_chain_hash = GENESIS_HASH
    seen_record_hashes: set[str] = set()

    if ledger_path.is_symlink() or ledger_sha_path.is_symlink():
        raise RuntimeError("VIOLATION [II]: Ledger or ledger checksum file is a symlink.")

    if not ledger_path.exists():
        if ledger_sha_path.exists():
            raise RuntimeError("VIOLATION [IX]: LEDGER.sha256 exists without LEDGER.jsonl.")
        return prev_chain_hash, seen_record_hashes

    if not ledger_path.is_file():
        raise RuntimeError("VIOLATION [II]: LEDGER.jsonl is not a regular file.")

    if not ledger_sha_path.is_file():
        raise RuntimeError("VIOLATION [IX]: Missing companion LEDGER.sha256 authority.")

    expected_ledger_digest = ledger_sha_path.read_text(encoding="utf-8").strip().split()[0]
    actual_ledger_digest = sha256_file(ledger_path)
    if expected_ledger_digest != actual_ledger_digest:
        raise RuntimeError("VIOLATION [IX]: LEDGER.jsonl SHA-256 does not match LEDGER.sha256.")

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue
        entry = json.loads(raw)
        if entry.get("prev_chain_hash") != prev_chain_hash:
            raise RuntimeError(f"VIOLATION [IX]: Ledger chain broken at line {line_no}.")
        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{entry['batch_file']}:{entry['output_sha256']}:{entry['record_count']}".encode()
        )
        if entry.get("chain_hash") != expected_chain:
            raise RuntimeError(f"VIOLATION [IX]: Ledger tamper detected at line {line_no}.")
        prev_chain_hash = expected_chain
        for rhash in entry.get("record_hashes", []):
            seen_record_hashes.add(rhash)

    return prev_chain_hash, seen_record_hashes


def write_ledger_sha256(ledger_path: Path, ledger_sha_path: Path) -> None:
    """Commandment IX: Atomically refresh LEDGER.sha256 after appending to LEDGER.jsonl."""
    digest = sha256_file(ledger_path)
    tmp_path = ledger_sha_path.with_name(f".{ledger_sha_path.name}.tmp.{os.getpid()}")
    content = f"{digest}  {ledger_path.name}\n".encode("utf-8")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
    try:
        os.write(fd, content)
        os.fsync(fd)
    finally:
        os.close(fd)
    os.replace(tmp_path, ledger_sha_path)


def validate_record(record: dict, expected_tenant: str, rel_name: str, line_idx: int) -> None:
    """Enforce Commandments III, V, VIII, and X on each incoming record."""
    if not isinstance(record, dict):
        raise RuntimeError(f"VIOLATION [IX]: Non-object JSON record at {rel_name}:{line_idx}")

    # Commandment III: Strict source allowlist
    source = record.get("source")
    if source not in ALLOWED_SOURCES:
        raise RuntimeError(f"VIOLATION [III]: Disallowed source '{source}' at {rel_name}:{line_idx}")

    # Commandment V: Unbroken cryptographic lineage
    ts = record.get("ts")
    batch_id = record.get("batch_id")
    parent_sha = record.get("parent_sha256")
    if (
        not isinstance(ts, int)
        or isinstance(ts, bool)
        or ts <= 0
        or not isinstance(batch_id, str)
        or not batch_id.strip()
        or not isinstance(parent_sha, str)
        or not SHA256_HEX_RE.fullmatch(parent_sha)
    ):
        raise RuntimeError(f"VIOLATION [V]: Missing or invalid lineage fields at {rel_name}:{line_idx}")

    # Commandment VIII: Mandatory SPDX license compliance
    spdx = record.get("spdx_license")
    if not isinstance(spdx, str) or not SPDX_ID_RE.fullmatch(spdx):
        raise RuntimeError(f"VIOLATION [VIII]: Missing or invalid spdx_license at {rel_name}:{line_idx}")

    # Commandment X: Strict single-tenant boundary per batch
    tenant_id = record.get("tenant_id")
    if not isinstance(tenant_id, str) or not TENANT_ID_RE.fullmatch(tenant_id) or tenant_id != expected_tenant:
        raise RuntimeError(
            f"VIOLATION [X]: Cross-tenant or invalid tenant_id '{tenant_id}' at {rel_name}:{line_idx}"
        )


def ingest_batches(input_dir: Path, out_dir: Path, tenant_id: str) -> int:
    # Commandment X: Validate tenant identifier
    if not TENANT_ID_RE.fullmatch(tenant_id):
        print(f"VIOLATION [X]: Invalid tenant_id '{tenant_id}'.", file=sys.stderr)
        return 1

    # Commandment VII: Confirm zero network egress
    assert_no_way_out_egress()

    # Commandment II: Reject symlinked root directories before resolve()
    if input_dir.is_symlink() or out_dir.is_symlink():
        print("VIOLATION [II]: input_dir or out_dir cannot be a symlink.", file=sys.stderr)
        return 1

    # Commandment IV: Respect Sabbath / maintenance quiescence lock
    quiesce_lock = input_dir / ".SABBATH_QUIESCE"
    if quiesce_lock.is_symlink() or quiesce_lock.exists():
        print("HALTED [IV]: .SABBATH_QUIESCE active; ingestion paused for audit window.", file=sys.stderr)
        return 1

    # Commandment I: Single canonical manifest authority
    manifest = input_dir / "MANIFEST.sha256"
    if manifest.is_symlink() or not manifest.is_file():
        print("VIOLATION [I]: Missing or invalid MANIFEST.sha256.", file=sys.stderr)
        return 1

    input_resolved = input_dir.resolve(strict=True)
    out_resolved = out_dir.resolve(strict=True)

    # Commandment VII: Ensure input and output directories are strictly isolated
    if (
        input_resolved == out_resolved
        or input_resolved.is_relative_to(out_resolved)
        or out_resolved.is_relative_to(input_resolved)
    ):
        print("VIOLATION [VII]: input_dir and out_dir must be strictly isolated.", file=sys.stderr)
        return 1

    # Commandment X: Isolate sealed output directory per tenant
    tenant_out_dir = out_resolved / tenant_id
    if tenant_out_dir.is_symlink():
        print(f"VIOLATION [II]: Tenant output path is a symlink: {tenant_out_dir}", file=sys.stderr)
        return 1
    tenant_out_dir.mkdir(mode=0o750, parents=False, exist_ok=True)

    ledger_path = tenant_out_dir / "LEDGER.jsonl"
    ledger_sha_path = tenant_out_dir / "LEDGER.sha256"
    prev_chain_hash, seen_record_hashes = verify_and_load_ledger(ledger_path, ledger_sha_path)

    manifest_lines = [
        ln.strip()
        for ln in manifest.read_text(encoding="utf-8").splitlines()
        if ln.strip() and not ln.strip().startswith("#")
    ]
    if not manifest_lines:
        print("VIOLATION [I]: Empty MANIFEST.sha256.", file=sys.stderr)
        return 1

    for ln in manifest_lines:
        m = SHA256_LINE_RE.match(ln)
        if not m:
            print(f"VIOLATION [IX]: Malformed manifest entry: {ln}", file=sys.stderr)
            return 1

        expected_sha, rel_name = m.group(1), m.group(2)
        rel_path = Path(rel_name)
        if rel_path.is_absolute() or ".." in rel_path.parts:
            print(f"VIOLATION [II]: Path traversal blocked: {rel_name}", file=sys.stderr)
            return 1

        # Commandment II: Check for symlinks BEFORE calling .resolve()
        assert_no_symlinks_in_tree(input_dir, rel_path)

        src_file = (input_dir / rel_path).resolve(strict=True)
        if not src_file.is_relative_to(input_resolved) or not src_file.is_file():
            print(f"VIOLATION [II]: Unverified source file: {rel_name}", file=sys.stderr)
            return 1

        # Commandment IX: Verify source digest prior to reading records
        actual_sha = sha256_file(src_file)
        if actual_sha != expected_sha:
            print(f"VIOLATION [IX]: SHA-256 mismatch on {rel_name}", file=sys.stderr)
            return 1

        # Commandment VI: Never overwrite existing output artifacts (WORM)
        safe_stem = rel_name.replace("/", "__")
        sealed_out_file = tenant_out_dir / f"{safe_stem}.sealed.jsonl"
        if sealed_out_file.is_symlink() or sealed_out_file.exists():
            print(f"VIOLATION [VI]: Output already exists (WORM forbids overwrite): {sealed_out_file.name}", file=sys.stderr)
            return 1

        accepted_lines: list[str] = []
        batch_record_hashes: list[str] = []

        for line_idx, raw_line in enumerate(src_file.read_text(encoding="utf-8").splitlines(), start=1):
            if not raw_line.strip():
                continue
            record = json.loads(raw_line)
            validate_record(record, tenant_id, rel_name, line_idx)

            # Commandment IX: Deterministic canonical hash for deduplication
            canonical_payload = json.dumps(record, sort_keys=True, separators=(",", ":")).encode("utf-8")
            rec_hash = sha256_bytes(canonical_payload)
            if rec_hash in seen_record_hashes:
                continue

            seen_record_hashes.add(rec_hash)
            batch_record_hashes.append(rec_hash)

            # Commandment V: Stamp immutable parent lineage
            enriched = {
                "record_sha256": rec_hash,
                "tenant_id": tenant_id,
                "parent_batch": rel_name,
                "parent_sha256": actual_sha,
                "ingested_utc": datetime.now(timezone.utc).isoformat(),
                "payload": record,
            }
            accepted_lines.append(json.dumps(enriched, sort_keys=True, separators=(",", ":")))

        # Commandment VI: Write sealed output atomically using O_CREAT | O_EXCL (0440 read-only)
        out_bytes = ("\n".join(accepted_lines) + ("\n" if accepted_lines else "")).encode("utf-8")
        fd = os.open(sealed_out_file, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
        try:
            os.write(fd, out_bytes)
            os.fsync(fd)
        finally:
            os.close(fd)

        out_sha = sha256_bytes(out_bytes)
        chain_hash = sha256_bytes(
            f"{prev_chain_hash}:{sealed_out_file.name}:{out_sha}:{len(accepted_lines)}".encode()
        )
        ledger_entry = {
            "prev_chain_hash": prev_chain_hash,
            "chain_hash": chain_hash,
            "tenant_id": tenant_id,
            "batch_file": sealed_out_file.name,
            "input_file": rel_name,
            "input_sha256": actual_sha,
            "output_sha256": out_sha,
            "record_count": len(accepted_lines),
            "record_hashes": batch_record_hashes,
        }
        with ledger_path.open("a", encoding="utf-8") as lf:
            lf.write(json.dumps(ledger_entry, sort_keys=True, separators=(",", ":")) + "\n")
            lf.flush()
            os.fsync(lf.fileno())

        write_ledger_sha256(ledger_path, ledger_sha_path)
        prev_chain_hash = chain_hash

    return 0


def main() -> int:
    parser = argparse.ArgumentParser(description="Deterministic one-way diode ingestion engine (adpBetty).")
    parser.add_argument("--input-dir", type=Path, required=True, help="Ingress directory")
    parser.add_argument("--out-dir", type=Path, required=True, help="Sealed output root directory")
    parser.add_argument("--tenant-id", type=str, default="adpbetty-core", help="Strict tenant namespace")
    args = parser.parse_args()
    try:
        return ingest_batches(args.input_dir, args.out_dir, args.tenant_id)
    except Exception as exc:
        print(f"FAIL_CLOSED: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
apiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: adpbetty-master-protection-global-pipeline
  namespace: adpbetty-diode-core
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

identity_and_conduct_rules:
  no_corruption_or_bribery: true
  no_lying_or_fabricated_telemetry: true
  no_extortion_or_coercive_holds: true
  no_unauthorized_copying_or_ip_theft: true
  no_cheating_or_policy_bypass: true
  no_gossip_or_unverified_rumor_propagation: true

global_pipeline_sources:
  allowlisted_sources:
    - "node-1"
    - "node-2"
    - "canonical-diode"
    - "global-news-feed"
    - "regional-collector"
  require_signed_feed_manifest: true
  require_source_and_collector_attestation: true

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks_before_resolve: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources:
          - "node-1"
          - "node-2"
          - "canonical-diode"
          - "global-news-feed"
          - "regional-collector"
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.jsonl"
      - ledger_checksum_manifest: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_tenant_reads: true
Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        https://share.gemini.google/WwlBSoln2X4ydiscover.indwes.eduapiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: one-way-diode-ten-commandments
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources: ["node-1", "node-2", "canonical-diode"]
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_tenant_reads: true
One way in no way out platforms and global data pipelines rules must abide by 

ten commandments


AI Mode
All
Images
Videos
Shopping
Short videos
Forums
News
Maps
Web
Books
Flights
Finance
Search tools
Feedback
Sponsored results

discover.indwes.edu
https://discover.indwes.edu › masters-program › online
MA, MDiv, and More - Designed for Working Ministers
Online Master of Arts in Ministry Degree and Program 
Read more
What customers love
Students and alumni praise the welcoming, Christ-centered community, beautiful campus,... More
Master of Divinity
United Church of God
https://www.ucg.org › booklet › commandments
Order free booklet today - The 10 Commandments: Free
There's Much More To These Commands Than Meets The Eye. Order Free Now. 
Read more
The 10 Commandments
The Bible and Ten Commandments
Watch Free Episodes
Free Bible Study Aids

Church of Jesus Christ
https://www.churchofjesuschrist.org
Church of Jesus Christ - Order a Free Bible
Discover lasting hope and draw closer to God through the restored gospel. 
Read more
Receive a Message of Hope
Looking for Answers?
Free In-Home Messages
Grow Closer to God
Pray with Us
Find Direction in Life
Find a Church Near You
Learn about Jesus Christ
usecreed.com
https://www.usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - The Ten Commandments List
The Bible has 10 commandments, given to Moses in Exodus 20 
Read more
10 Commandments in Order
The Ten Commandments - Creed

Ask the Bible Anything
Install
Hide sponsored results
AI Overview
How Does Proverbs Allude to the Ten Commandments ...
Do we have to keep the commandments given in the Old ...
The 10 commandments and Christians - New Christian Foundations
The Ten Commandments | My Jewish Learning
Ten Commandments Printable Wall Art, Catholic Bible Decor ...
10 Instructive Insights on the Ten Commandments: God's Gifts ...
The Ten Commandments (also known as the Decalogue) are ten foundational religious and ethical directives given by God to Moses at Mount Sinai, recorded primarily in Exodus 20 and Deuteronomy 5.


Wikipedia
 +2
The Ten Commandments in Order (Protestant & Common English Order)
No other gods: Worship no other gods before God.
No carved images or idols: Do not make or bow down to idols or graven images.
Do not misuse God's name: Do not take the name of the Lord in vain.
Keep the Sabbath holy: Set apart a day of rest and worship.
Honor your father and mother: Respect your parents.
Do not murder: Do not unlawfully kill another human being.
Do not commit adultery: Remain faithful to your spouse.
Do not steal: Do not take what belongs to someone else.
Do not give false testimony: Do not lie or bear false witness against your neighbor.
Do not covet: Do not lust after or desire what belongs to your neighbor (such as their home, spouse, or property).

You can read the full passage in Exodus 20 on Bible Gateway or explore more background on Ten Commandments on Wikipedia.

Origin & Historical Context
In the Hebrew Bible narrative, God delivers the Israelites from slavery in Egypt and establishes a covenant with them at Mount Sinai. The commands are inscribed on two stone tablets—later replaced after Moses breaks the first set—and placed in the Ark of the Covenant. The word Decalogue comes from the Greek dekalogos, meaning "ten words" (translating the Hebrew aseret haddevarim).


BibleProject
 +3
Biblical Versions & Numbering Differences
Exodus vs. Deuteronomy: The text appears in Exodus 20:1–17 and is restated roughly 40 years later in Deuteronomy 5:6–21 with subtle differences—for example, Exodus links the Sabbath to God's rest at creation, while Deuteronomy connects it to liberation from slavery in Egypt. (A third passage in Exodus 34 is sometimes called the "Ritual Decalogue.")


Wikipedia
 +2
Numbering traditions: The core substance is the same across traditions, though numbering varies. Protestant and Jewish traditions generally treat "no other gods" and "no idols" as separate commands and group coveting together, whereas Catholic and Lutheran traditions combine the first two into one command and split coveting into two.


usecreed.com
 +1
Significance & Consequences
Role in faith: Traditionally, the first group of commands focuses on relationship with God and the later commands focus on relationships with other people. In Christianity, Jesus summarizes the law around loving God and loving one's neighbor, and teachings emphasize grace and human inability to keep the law perfectly.


BibleProject
 +2
Breaking the commandments: In religious teaching, breaking them represents sin or rebellion against God and harm to others, carrying spiritual consequences, broken trust or community harm, and—within ancient Israelite law—specific legal or sacrificial remedies rather than a single uniform outcome.
If you want to go deeper, let me know:
Which aspect you're exploring (historical context, theological meaning, or differences between traditions)
Whether you're looking for a specific Bible translation or passage
AI can make mistakes, so double-check responses
Try without personalization




Sponsored
You might consider these options:

Regent University
Biblical & Theological Studies - Communicate Biblical Truth
Strengthen your understanding of biblical knowledge, theology, and ministry application.

United Church of God
All about the Ten Commandments - The Ten Commandments booklet
Learn how you can have a life full of blessings. Request this free Bible study aid now.


usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - 10 Commandments in Order
The Bible has 10 commandments, given to Moses in Exodus 20

Ask anything



Show more
People also ask
What are the 10 Commandments in order?
What are the 10 Commandments in the Bible?
Where are the original 10 Commandments in the Bible?
Do not go to bed with anger in your heart.?
Biblical Versions
.
What are the different versions of the Ten Commandments in the Bible?
Historical Context
.
What is the historical context of the Ten Commandments?
Significance in Christianity
.
What is the significance of the Ten Commandments in Christianity?
Key Themes
.
What are the key themes of the Ten Commandments?
Images
Ten Commandments Printable Wall Art, Catholic Bible Decor, Christian  Scripture Poster, Religious Home Decor, Minimalist Faith Print
Ten Commandments Printable Wall Art, Catholic Bible Decor, Christian Scripture Poster, Religious Home Decor, Minimalist Faith Print

Etsy
How Does Proverbs Allude to the Ten Commandments ...
How Does Proverbs Allude to the Ten Commandments ...

Reflections on Theological Topics of Interest - WordPress.com
10 Instructive Insights on the Ten Commandments: God's Gifts ...
10 Instructive Insights on the Ten Commandments: God's Gifts ...

Immanuel Lutheran Church | Tuscola IL Churches
10 Commandments List
10 Commandments List

Life, Hope & Truth
More images
People also search for
Sponsored results

discover.indwes.edu
https://discover.indwes.edu › masters-program › online
MA, MDiv, and More - Designed for Working Ministers
Image from indwes.edu
Online Master of Arts in Ministry Degree and Program. Create spiritual and relational bonds with...
10K+ visits in past month
Complete in Just Two Years
Master of Divinity
Wesley Seminary

Hallow
Google Play
Install now | The Ten Commandments: List, Biblical Origin, Meaning and Catholic
4.8(124,347)
Image from google.com
Hallow: Prayer & Meditation
Read user reviews
Install
Hide sponsored results

Bible Gateway
https://www.biblegateway.com
Exodus 20 NIV - The Ten Commandments - And God spoke
The Ten Commandments (A) “I am the Lord your God, land of slavery. (G) 3 “You shall have no other gods before [a] me. (H) 4 “You shall not make for yourself an ...

Wikipedia
https://en.wikipedia.org
Ten Commandments
The Ten Commandments are the foundational core of Jewish law (Halakha), connecting and supporting all other commandments and guiding Jewish ritual and ethics.
Terminology
Biblical narrative
Commandments text and...
Religious interpretations

usecreed.com
https://usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - Creed
May 26, 2026 — The 10 Commandments · 1. You shall have no other gods before me. · 2. You shall not make for yourself a carved image. · 3. You shall not take ...

GotQuestions.org
https://www.gotquestions.org
What are the Ten Commandments? What is the Decalogue?
Feb 25, 2026 — The Ten Commandments (also known as the Decalogue) are ten laws in the Bible that God gave to the nation of Israel shortly after the exodus ...

Life, Hope & Truth
https://lifehopeandtruth.com
10 Commandments List
You shall have no other gods before Me. You shall not make idols. You shall not take the name of the LORD your God in vain.

churchofjesuschrist.org
https://www.churchofjesuschrist.org
The Ten Commandments | Come unto Christ
The Ten Commandments were given … 1 “Thou shalt have no other gods before me.” 2 “Thou shalt not make unto thee any graven image.” “Thou shalt not covet.”
People also search for
More search results
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
Update location
Dark theme: off
Help
Send feedback
Privacy
Term
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""One-way-in, no-way-out deterministic ingestion engine bound by the Ten Commandments."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import socket
import sys
from datetime import datetime, timezone
from pathlib import Path

SHA256_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")
ALLOWED_SOURCES = {"node-1", "node-2", "canonical-diode"}
GENESIS_HASH = "0" * 64


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def assert_no_way_out_egress() -> None:
    """Commandment VII: Verify outbound network egress is disabled at runtime."""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(0.2)
        sock.connect(("192.0.2.1", 9))
        sock.close()
        raise RuntimeError("VIOLATION [VII]: Outbound network route exists; no-way-out invariant broken.")
    except OSError:
        # Expected when network_mode is "none" (ENETUNREACH)
        pass


def load_ledger_state(ledger_path: Path) -> tuple[str, set[str]]:
    """Commandment IX & VI: Read append-only hash-chained ledger and known record hashes."""
    prev_chain_hash = GENESIS_HASH
    seen_record_hashes: set[str] = set()
    if not ledger_path.exists():
        return prev_chain_hash, seen_record_hashes

    if ledger_path.is_symlink() or not ledger_path.is_file():
        raise RuntimeError("VIOLATION [II]: Ledger path is not a regular file.")

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue
        entry = json.loads(raw)
        if entry.get("prev_chain_hash") != prev_chain_hash:
            raise RuntimeError(f"VIOLATION [IX]: Ledger chain broken at line {line_no}.")
        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{entry['batch_file']}:{entry['output_sha256']}:{entry['record_count']}".encode()
        )
        if entry.get("chain_hash") != expected_chain:
            raise RuntimeError(f"VIOLATION [IX]: Ledger tamper detected at line {line_no}.")
        prev_chain_hash = expected_chain
        for rhash in entry.get("record_hashes", []):
            seen_record_hashes.add(rhash)

    return prev_chain_hash, seen_record_hashes


def ingest_batches(input_dir: Path, out_dir: Path) -> int:
    # Commandment VII: Confirm zero network egress
    assert_no_way_out_egress()

    # Commandment IV: Respect Sabbath / maintenance quiescence lock
    if (input_dir / ".SABBATH_QUIESCE").exists():
        print("HALTED [IV]: .SABBATH_QUIESCE active; ingestion paused for audit window.", file=sys.stderr)
        return 1

    # Commandment I: Single canonical manifest authority
    manifest = input_dir / "MANIFEST.sha256"
    if not manifest.is_file() or manifest.is_symlink():
        print("VIOLATION [I]: Missing or invalid MANIFEST.sha256.", file=sys.stderr)
        return 1

    input_resolved = input_dir.resolve(strict=True)
    out_resolved = out_dir.resolve(strict=True)

    # Commandment VII: Ensure input and output directories are strictly distinct
    if input_resolved == out_resolved or input_resolved.is_relative_to(out_resolved) or out_resolved.is_relative_to(input_resolved):
        print("VIOLATION [VII]: input_dir and out_dir must be strictly isolated.", file=sys.stderr)
        return 1

    ledger_path = out_dir / "LEDGER.jsonl"
    prev_chain_hash, seen_record_hashes = load_ledger_state(ledger_path)

    manifest_lines = [
        ln.strip()
        for ln in manifest.read_text(encoding="utf-8").splitlines()
        if ln.strip() and not ln.strip().startswith("#")
    ]
    if not manifest_lines:
        print("VIOLATION [I]: Empty MANIFEST.sha256.", file=sys.stderr)
        return 1

    for ln in manifest_lines:
        m = SHA256_LINE_RE.match(ln)
        if not m:
            print(f"VIOLATION [IX]: Malformed manifest entry: {ln}", file=sys.stderr)
            return 1

        expected_sha, rel_name = m.group(1), m.group(2)
        if ".." in Path(rel_name).parts:
            print(f"VIOLATION [II]: Path traversal blocked: {rel_name}", file=sys.stderr)
            return 1

        src_file = (input_dir / rel_name).resolve()
        if not src_file.is_relative_to(input_resolved) or src_file.is_symlink() or not src_file.is_file():
            print(f"VIOLATION [II]: Unverified source file: {rel_name}", file=sys.stderr)
            return 1

        # Commandment IX: Verify source digest prior to reading records
        actual_sha = sha256_file(src_file)
        if actual_sha != expected_sha:
            print(f"VIOLATION [IX]: SHA-256 mismatch on {rel_name}", file=sys.stderr)
            return 1

        # Commandment VI: Never overwrite existing output artifacts (WORM)
        sealed_out_file = out_dir / f"{src_file.stem}.sealed.jsonl"
        if sealed_out_file.exists():
            print(f"VIOLATION [VI]: Output already exists (WORM forbids overwrite): {sealed_out_file.name}", file=sys.stderr)
            return 1

        accepted_lines: list[str] = []
        batch_record_hashes: list[str] = []

        for line_idx, raw_line in enumerate(src_file.read_text(encoding="utf-8").splitlines(), start=1):
            if not raw_line.strip():
                continue
            record = json.loads(raw_line)

            # Commandment III & V: Enforce valid source identity and timestamp lineage
            source = record.get("source")
            ts = record.get("ts")
            if source not in ALLOWED_SOURCES or not isinstance(ts, int):
                print(f"VIOLATION [III/V]: Invalid source or missing lineage ts at {rel_name}:{line_idx}", file=sys.stderr)
                return 1

            # Deterministic canonical hash for deduplication (Commandment IX)
            canonical_payload = json.dumps(record, sort_keys=True, separators=(",", ":")).encode("utf-8")
            rec_hash = sha256_bytes(canonical_payload)
            if rec_hash in seen_record_hashes:
                continue

            seen_record_hashes.add(rec_hash)
            batch_record_hashes.append(rec_hash)

            # Stamp immutable parent lineage (Commandment V)
            enriched = {
                "record_sha256": rec_hash,
                "parent_batch": rel_name,
                "parent_sha256": actual_sha,
                "ingested_utc": datetime.now(timezone.utc).isoformat(),
                "payload": record,
            }
            accepted_lines.append(json.dumps(enriched, sort_keys=True, separators=(",", ":")))

        # Write sealed output atomically using O_CREAT | O_EXCL (Commandment VI)
        out_bytes = ("\n".join(accepted_lines) + ("\n" if accepted_lines else "")).encode("utf-8")
        fd = os.open(sealed_out_file, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
        try:
            os.write(fd, out_bytes)
        finally:
            os.close(fd)

        out_sha = sha256_bytes(out_bytes)
        chain_hash = sha256_bytes(
            f"{prev_chain_hash}:{sealed_out_file.name}:{out_sha}:{len(accepted_lines)}".encode()
        )
        ledger_entry = {
            "prev_chain_hash": prev_chain_hash,
            "chain_hash": chain_hash,
            "batch_file": sealed_out_file.name,
            "input_file": rel_name,
            "input_sha256": actual_sha,
            "output_sha256": out_sha,
            "record_count": len(accepted_lines),
            "record_hashes": batch_record_hashes,
        }
        with ledger_path.open("a", encoding="utf-8") as lf:
            lf.write(json.dumps(ledger_entry, sort_keys=True10apiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: one-way-diode-ten-commandments
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources: ["node-1", "node-2", "canonical-diode"]
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_tenant_reads: true
One way in no way out platforms and global data pipelines rules must abide by 

ten commandments


AI Mode
All
Images
Videos
Shopping
Short videos
Forums
News
Maps
Web
Books
Flights
Finance
Search tools
Feedback
Sponsored results

discover.indwes.edu
https://discover.indwes.edu › masters-program › online
MA, MDiv, and More - Designed for Working Ministers
Online Master of Arts in Ministry Degree and Program 
Read more
What customers love
Students and alumni praise the welcoming, Christ-centered community, beautiful campus,... More
Master of Divinity
United Church of God
https://www.ucg.org › booklet › commandments
Order free booklet today - The 10 Commandments: Free
There's Much More To These Commands Than Meets The Eye. Order Free Now. 
Read more
The 10 Commandments
The Bible and Ten Commandments
Watch Free Episodes
Free Bible Study Aids

Church of Jesus Christ
https://www.churchofjesuschrist.org
Church of Jesus Christ - Order a Free Bible
Discover lasting hope and draw closer to God through the restored gospel. 
Read more
Receive a Message of Hope
Looking for Answers?
Free In-Home Messages
Grow Closer to God
Pray with Us
Find Direction in Life
Find a Church Near You
Learn about Jesus Christ
usecreed.com
https://www.usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - The Ten Commandments List
The Bible has 10 commandments, given to Moses in Exodus 20 
Read more
10 Commandments in Order
The Ten Commandments - Creed

Ask the Bible Anything
Install
Hide sponsored results
AI Overview
How Does Proverbs Allude to the Ten Commandments ...
Do we have to keep the commandments given in the Old ...
The 10 commandments and Christians - New Christian Foundations
The Ten Commandments | My Jewish Learning
Ten Commandments Printable Wall Art, Catholic Bible Decor ...
10 Instructive Insights on the Ten Commandments: God's Gifts ...
The Ten Commandments (also known as the Decalogue) are ten foundational religious and ethical directives given by God to Moses at Mount Sinai, recorded primarily in Exodus 20 and Deuteronomy 5.


Wikipedia
 +2
The Ten Commandments in Order (Protestant & Common English Order)
No other gods: Worship no other gods before God.
No carved images or idols: Do not make or bow down to idols or graven images.
Do not misuse God's name: Do not take the name of the Lord in vain.
Keep the Sabbath holy: Set apart a day of rest and worship.
Honor your father and mother: Respect your parents.
Do not murder: Do not unlawfully kill another human being.
Do not commit adultery: Remain faithful to your spouse.
Do not steal: Do not take what belongs to someone else.
Do not give false testimony: Do not lie or bear false witness against your neighbor.
Do not covet: Do not lust after or desire what belongs to your neighbor (such as their home, spouse, or property).

You can read the full passage in Exodus 20 on Bible Gateway or explore more background on Ten Commandments on Wikipedia.

Origin & Historical Context
In the Hebrew Bible narrative, God delivers the Israelites from slavery in Egypt and establishes a covenant with them at Mount Sinai. The commands are inscribed on two stone tablets—later replaced after Moses breaks the first set—and placed in the Ark of the Covenant. The word Decalogue comes from the Greek dekalogos, meaning "ten words" (translating the Hebrew aseret haddevarim).


BibleProject
 +3
Biblical Versions & Numbering Differences
Exodus vs. Deuteronomy: The text appears in Exodus 20:1–17 and is restated roughly 40 years later in Deuteronomy 5:6–21 with subtle differences—for example, Exodus links the Sabbath to God's rest at creation, while Deuteronomy connects it to liberation from slavery in Egypt. (A third passage in Exodus 34 is sometimes called the "Ritual Decalogue.")


Wikipedia
 +2
Numbering traditions: The core substance is the same across traditions, though numbering varies. Protestant and Jewish traditions generally treat "no other gods" and "no idols" as separate commands and group coveting together, whereas Catholic and Lutheran traditions combine the first two into one command and split coveting into two.


usecreed.com
 +1
Significance & Consequences
Role in faith: Traditionally, the first group of commands focuses on relationship with God and the later commands focus on relationships with other people. In Christianity, Jesus summarizes the law around loving God and loving one's neighbor, and teachings emphasize grace and human inability to keep the law perfectly.


BibleProject
 +2
Breaking the commandments: In religious teaching, breaking them represents sin or rebellion against God and harm to others, carrying spiritual consequences, broken trust or community harm, and—within ancient Israelite law—specific legal or sacrificial remedies rather than a single uniform outcome.
If you want to go deeper, let me know:
Which aspect you're exploring (historical context, theological meaning, or differences between traditions)
Whether you're looking for a specific Bible translation or passage
AI can make mistakes, so double-check responses
Try without personalization




Sponsored
You might consider these options:

Regent University
Biblical & Theological Studies - Communicate Biblical Truth
Strengthen your understanding of biblical knowledge, theology, and ministry application.

United Church of God
All about the Ten Commandments - The Ten Commandments booklet
Learn how you can have a life full of blessings. Request this free Bible study aid now.


usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - 10 Commandments in Order
The Bible has 10 commandments, given to Moses in Exodus 20

Ask anything



Show more
People also ask
What are the 10 Commandments in order?
What are the 10 Commandments in the Bible?
Where are the original 10 Commandments in the Bible?
Do not go to bed with anger in your heart.?
Biblical Versions
.
What are the different versions of the Ten Commandments in the Bible?
Historical Context
.
What is the historical context of the Ten Commandments?
Significance in Christianity
.
What is the significance of the Ten Commandments in Christianity?
Key Themes
.
What are the key themes of the Ten Commandments?
Images
Ten Commandments Printable Wall Art, Catholic Bible Decor, Christian  Scripture Poster, Religious Home Decor, Minimalist Faith Print
Ten Commandments Printable Wall Art, Catholic Bible Decor, Christian Scripture Poster, Religious Home Decor, Minimalist Faith Print

Etsy
How Does Proverbs Allude to the Ten Commandments ...
How Does Proverbs Allude to the Ten Commandments ...

Reflections on Theological Topics of Interest - WordPress.com
10 Instructive Insights on the Ten Commandments: God's Gifts ...
10 Instructive Insights on the Ten Commandments: God's Gifts ...

Immanuel Lutheran Church | Tuscola IL Churches
10 Commandments List
10 Commandments List

Life, Hope & Truth
More images
People also search for
Sponsored results

discover.indwes.edu
https://discover.indwes.edu › masters-program › online
MA, MDiv, and More - Designed for Working Ministers
Image from indwes.edu
Online Master of Arts in Ministry Degree and Program. Create spiritual and relational bonds with...
10K+ visits in past month
Complete in Just Two Years
Master of Divinity
Wesley Seminary

Hallow
Google Play
Install now | The Ten Commandments: List, Biblical Origin, Meaning and Catholic
4.8(124,347)
Image from google.com
Hallow: Prayer & Meditation
Read user reviews
Install
Hide sponsored results

Bible Gateway
https://www.biblegateway.com
Exodus 20 NIV - The Ten Commandments - And God spoke
The Ten Commandments (A) “I am the Lord your God, land of slavery. (G) 3 “You shall have no other gods before [a] me. (H) 4 “You shall not make for yourself an ...

Wikipedia
https://en.wikipedia.org
Ten Commandments
The Ten Commandments are the foundational core of Jewish law (Halakha), connecting and supporting all other commandments and guiding Jewish ritual and ethics.
Terminology
Biblical narrative
Commandments text and...
Religious interpretations

usecreed.com
https://usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - Creed
May 26, 2026 — The 10 Commandments · 1. You shall have no other gods before me. · 2. You shall not make for yourself a carved image. · 3. You shall not take ...

GotQuestions.org
https://www.gotquestions.org
What are the Ten Commandments? What is the Decalogue?
Feb 25, 2026 — The Ten Commandments (also known as the Decalogue) are ten laws in the Bible that God gave to the nation of Israel shortly after the exodus ...

Life, Hope & Truth
https://lifehopeandtruth.com
10 Commandments List
You shall have no other gods before Me. You shall not make idols. You shall not take the name of the LORD your God in vain.

churchofjesuschrist.org
https://www.churchofjesuschrist.org
The Ten Commandments | Come unto Christ
The Ten Commandments were given … 1 “Thou shalt have no other gods before me.” 2 “Thou shalt not make unto thee any graven image.” “Thou shalt not covet.”
People also search for
More search results
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
Update location
Dark theme: off
Help
Send feedback
Privacy
Term
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""One-way-in, no-way-out deterministic ingestion engine bound by the Ten Commandments."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import socket
import sys
from datetime import datetime, timezone
from pathlib import Path

SHA256_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")
ALLOWED_SOURCES = {"node-1", "node-2", "canonical-diode"}
GENESIS_HASH = "0" * 64


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def assert_no_way_out_egress() -> None:
    """Commandment VII: Verify outbound network egress is disabled at runtime."""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(0.2)
        sock.connect(("192.0.2.1", 9))
        sock.close()
        raise RuntimeError("VIOLATION [VII]: Outbound network route exists; no-way-out invariant broken.")
    except OSError:
        # Expected when network_mode is "none" (ENETUNREACH)
        pass


def load_ledger_state(ledger_path: Path) -> tuple[str, set[str]]:
    """Commandment IX & VI: Read append-only hash-chained ledger and known record hashes."""
    prev_chain_hash = GENESIS_HASH
    seen_record_hashes: set[str] = set()
    if not ledger_path.exists():
        return prev_chain_hash, seen_record_hashes

    if ledger_path.is_symlink() or not ledger_path.is_file():
        raise RuntimeError("VIOLATION [II]: Ledger path is not a regular file.")

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue
        entry = json.loads(raw)
        if entry.get("prev_chain_hash") != prev_chain_hash:
            raise RuntimeError(f"VIOLATION [IX]: Ledger chain broken at line {line_no}.")
        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{entry['batch_file']}:{entry['output_sha256']}:{entry['record_count']}".encode()
        )
        if entry.get("chain_hash") != expected_chain:
            raise RuntimeError(f"VIOLATION [IX]: Ledger tamper detected at line {line_no}.")
        prev_chain_hash = expected_chain
        for rhash in entry.get("record_hashes", []):
            seen_record_hashes.add(rhash)

    return prev_chain_hash, seen_record_hashes


def ingest_batches(input_dir: Path, out_dir: Path) -> int:
    # Commandment VII: Confirm zero network egress
    assert_no_way_out_egress()

    # Commandment IV: Respect Sabbath / maintenance quiescence lock
    if (input_dir / ".SABBATH_QUIESCE").exists():
        print("HALTED [IV]: .SABBATH_QUIESCE active; ingestion paused for audit window.", file=sys.stderr)
        return 1

    # Commandment I: Single canonical manifest authority
    manifest = input_dir / "MANIFEST.sha256"
    if not manifest.is_file() or manifest.is_symlink():
        print("VIOLATION [I]: Missing or invalid MANIFEST.sha256.", file=sys.stderr)
        return 1

    input_resolved = input_dir.resolve(strict=True)
    out_resolved = out_dir.resolve(strict=True)

    # Commandment VII: Ensure input and output directories are strictly distinct
    if input_resolved == out_resolved or input_resolved.is_relative_to(out_resolved) or out_resolved.is_relative_to(input_resolved):
        print("VIOLATION [VII]: input_dir and out_dir must be strictly isolated.", file=sys.stderr)
        return 1

    ledger_path = out_dir / "LEDGER.jsonl"
    prev_chain_hash, seen_record_hashes = load_ledger_state(ledger_path)

    manifest_lines = [
        ln.strip()
        for ln in manifest.read_text(encoding="utf-8").splitlines()
        if ln.strip() and not ln.strip().startswith("#")
    ]
    if not manifest_lines:
        print("VIOLATION [I]: Empty MANIFEST.sha256.", file=sys.stderr)
        return 1

    for ln in manifest_lines:
        m = SHA256_LINE_RE.match(ln)
        if not m:
            print(f"VIOLATION [IX]: Malformed manifest entry: {ln}", file=sys.stderr)
            return 1

        expected_sha, rel_name = m.group(1), m.group(2)
        if ".." in Path(rel_name).parts:
            print(f"VIOLATION [II]: Path traversal blocked: {rel_name}", file=sys.stderr)
            return 1

        src_file = (input_dir / rel_name).resolve()
        if not src_file.is_relative_to(input_resolved) or src_file.is_symlink() or not src_file.is_file():
            print(f"VIOLATION [II]: Unverified source file: {rel_name}", file=sys.stderr)
            return 1

        # Commandment IX: Verify source digest prior to reading records
        actual_sha = sha256_file(src_file)
        if actual_sha != expected_sha:
            print(f"VIOLATION [IX]: SHA-256 mismatch on {rel_name}", file=sys.stderr)
            return 1

        # Commandment VI: Never overwrite existing output artifacts (WORM)
        sealed_out_file = out_dir / f"{src_file.stem}.sealed.jsonl"
        if sealed_out_file.exists():
            print(f"VIOLATION [VI]: Output already exists (WORM forbids overwrite): {sealed_out_file.name}", file=sys.stderr)
            return 1

        accepted_lines: list[str] = []
        batch_record_hashes: list[str] = []

        for line_idx, raw_line in enumerate(src_file.read_text(encoding="utf-8").splitlines(), start=1):
            if not raw_line.strip():
                continue
            record = json.loads(raw_line)

            # Commandment III & V: Enforce valid source identity and timestamp lineage
            source = record.get("source")
            ts = record.get("ts")
            if source not in ALLOWED_SOURCES or not isinstance(ts, int):
                print(f"VIOLATION [III/V]: Invalid source or missing lineage ts at {rel_name}:{line_idx}", file=sys.stderr)
                return 1

            # Deterministic canonical hash for deduplication (Commandment IX)
            canonical_payload = json.dumps(record, sort_keys=True, separators=(",", ":")).encode("utf-8")
            rec_hash = sha256_bytes(canonical_payload)
            if rec_hash in seen_record_hashes:
                continue

            seen_record_hashes.add(rec_hash)
            batch_record_hashes.append(rec_hash)

            # Stamp immutable parent lineage (Commandment V)
            enriched = {
                "record_sha256": rec_hash,
                "parent_batch": rel_name,
                "parent_sha256": actual_sha,
                "ingested_utc": datetime.now(timezone.utc).isoformat(),
                "payload": record,
            }
            accepted_lines.append(json.dumps(enriched, sort_keys=True, separators=(",", ":")))

        # Write sealed output atomically using O_CREAT | O_EXCL (Commandment VI)
        out_bytes = ("\n".join(accepted_lines) + ("\n" if accepted_lines else "")).encode("utf-8")
        fd = os.open(sealed_out_file, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
        try:
            os.write(fd, out_bytes)
        finally:
            os.close(fd)

        out_sha = sha256_bytes(out_bytes)
        chain_hash = sha256_bytes(
            f"{prev_chain_hash}:{sealed_out_file.name}:{out_sha}:{len(accepted_lines)}".encode()
        )
        ledger_entry = {
            "prev_chain_hash": prev_chain_hash,
            "chain_hash": chain_hash,
            "batch_file": sealed_out_file.name,
            "input_file": rel_name,
            "input_sha256": actual_sha,
            "output_sha256": out_sha,
            "record_count": len(accepted_lines),
            "record_hashes": batch_record_hashes,
        }
        with ledger_path.open("a", encoding="utf-8") as lf:
            lf.write(json.dumps(ledger_entry, sort_keys=True4{"schema_version":"1.0","seq":1,"entry_id":"7b5c8d3e-1f4a-4e2b-9c10-5a8b2d4f6e11","prev_chain_hash":"0000000000000000000000000000000000000000000000000000000000000000","chain_hash":"4f9a2c8e1b7d3a5f6c8e0d2b4a6f8e1c3d5b7a9f1e3c5d7b9a1f3e5c7d9b1a3f","occurred_at_utc":"2026-12-14T12:00:00Z","event_type":"INGEST_MASTER","case_id":"CASE-2026-004812","artifact_id":"ART-BWC-99281","parent_artifact_sha256":null,"artifact_sha256":"9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08","byte_size":419430400,"actor":{"actor_id":"svc-ingest-01","role":"intake-service","agency":"Metro Forensic Authority","auth_method":"mTLS-SPIFFE"},"reason_code":"initial-bwc-capture-ingest","device_attestation":{"device_id":"BWC-409","capture_sha256":"9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08","key_id":"bwc-409-tpm-2026","sig_b64":"MEUCIQDx9k3m...=="},"integrity_check":{"hash_verified":true,"worm_locked":true,"retention_until_utc":"2101-12-14T12:00:00Z"},"signature":{"signer_key_id":"vault-ledger-ed25519-k1","alg":"Ed25519","sig_b64":"h8K2pL9v...=="}}
{"schema_version":"1.0","seq":2,"entry_id":"3c1e7a9f-6b2d-4c8e-a1f3-8d5b7e9c2a4f","prev_chain_hash":"4f9a2c8e1b7d3a5f6c8e0d2b4a6f8e1c3d5b7a9f1e3c5d7b9a1f3e5c7d9b1a3f","chain_hash":"8d2e4f6a0b1c3d5e7f9a2b4c6d8e0f1a3b5c7d9e1f2a4b6c8d0e2f4a6b8c0d2e","occurred_at_utc":"2026-12-14T12:15:30Z","event_type":"CREATE_DERIVATIVE","case_id":"CASE-2026-004812","artifact_id":"ART-BWC-99281-RED-01","parent_artifact_sha256":"9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08","artifact_sha256":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855","byte_size":314572800,"actor":{"actor_id":"analyst-104","role":"forensic-analyst","agency":"Metro Forensic Authority","auth_method":"OIDC-FIDO2-MFA"},"reason_code":"bystander-face-redaction-for-discovery","integrity_check":{"hash_verified":true,"worm_locked":true,"retention_until_utc":"2101-12-14T12:00:00Z"},"signature":{"signer_key_id":"vault-ledger-ed25519-k1","alg":"Ed25519","sig_b64":"r4T7nW2q...=="}}
4{"schema_version":"1.0","seq":1,"entry_id":"7b5c8d3e-1f4a-4e2b-9c10-5a8b2d4f6e11","prev_chain_hash":"0000000000000000000000000000000000000000000000000000000000000000","chain_hash":"4f9a2c8e1b7d3a5f6c8e0d2b4a6f8e1c3d5b7a9f1e3c5d7b9a1f3e5c7d9b1a3f","occurred_at_utc":"2026-12-14T12:00:00Z","event_type":"INGEST_MASTER","case_id":"CASE-2026-004812","artifact_id":"ART-BWC-99281","parent_artifact_sha256":null,"artifact_sha256":"9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08","byte_size":419430400,"actor":{"actor_id":"svc-ingest-01","role":"intake-service","agency":"Metro Forensic Authority","auth_method":"mTLS-SPIFFE"},"reason_code":"initial-bwc-capture-ingest","device_attestation":{"device_id":"BWC-409","capture_sha256":"9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08","key_id":"bwc-409-tpm-2026","sig_b64":"MEUCIQDx9k3m...=="},"integrity_check":{"hash_verified":true,"worm_locked":true,"retention_until_utc":"2101-12-14T12:00:00Z"},"signature":{"signer_key_id":"vault-ledger-ed25519-k1","alg":"Ed25519","sig_b64":"h8K2pL9v...=="}}
{"schema_version":"1.0","seq":2,"entry_id":"3c1e7a9f-6b2d-4c8e-a1f3-8d5b7e9c2a4f","prev_chain_hash":"4f9a2c8e1b7d3a5f6c8e0d2b4a6f8e1c3d5b7a9f1e3c5d7b9a1f3e5c7d9b1a3f","chain_hash":"8d2e4f6a0b1c3d5e7f9a2b4c6d8e0f1a3b5c7d9e1f2a4b6c8d0e2f4a6b8c0d2e","occurred_at_utc":"2026-12-14T12:15:30Z","event_type":"CREATE_DERIVATIVE","case_id":"CASE-2026-004812","artifact_id":"ART-BWC-99281-RED-01","parent_artifact_sha256":"9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08","artifact_sha256":"e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855","byte_size":314572800,"actor":{"actor_id":"analyst-104","role":"forensic-analyst","agency":"Metro Forensic Authority","auth_method":"OIDC-FIDO2-MFA"},"reason_code":"bystander-face-redaction-for-discovery","integrity_check":{"hash_verified":true,"worm_locked":true,"retention_until_utc":"2101-12-14T12:00:00Z"},"signature":{"signer_key_id":"vault-ledger-ed25519-k1","alg":"Ed25519","sig_b64":"r4T7nW2q...=="}}
000000000000https://evidence.justice.gov/schemas/audit-ledger-entry.v1.json000000000000{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://evidence.justice.gov/schemas/audit-ledger-entry.v1.json",
  "title": "DigitalEvidenceAuditLedgerEntry",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schema_version",
    "seq",
    "entry_id",
    "prev_chain_hash",
    "chain_hash",
    "occurred_at_utc",
    "event_type",
    "case_id",
    "artifact_id",
    "artifact_sha256",
    "actor",
    "integrity_check",
    "signature"
  ],
  "properties": {
    "schema_version": {
      "type": "string",
      "const": "1.0"
    },
    "seq": {
      "type": "integer",
      "minimum": 1
    },
    "entry_id": {
      "type": "string",
      "format": "uuid"
    },
    "prev_chain_hash": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$"
    },
    "chain_hash": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$"
    },
    "occurred_at_utc": {
      "type": "string",
      "format": "date-time"
    },
    "event_type": {
      "type": "string",
      "enum": [
        "INGEST_MASTER",
        "CREATE_DERIVATIVE",
        "VERIFY_HASH",
        "VIEW_MEDIA",
        "EXPORT_DISCOVERY",
        "LEGAL_HOLD_SET",
        "LEGAL_HOLD_RELEASE",
        "INTEGRITY_ALERT"
      ]
    },
    "case_id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 128
    },
    "artifact_id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 128
    },
    "parent_artifact_sha256": {
      "type": ["string", "null"],
      "pattern": "^[0-9a-f]{64}$"
    },
    "artifact_sha256": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$"
    },
    "byte_size": {
      "type": "integer",
      "minimum": 0
    },
    "actor": {
      "type": "object",
      "additionalProperties": false,
      "required": ["actor_id", "role", "agency", "auth_method"],
      "properties": {
        "actor_id": { "type": "string", "minLength": 1 },
        "role": {
          "type": "string",
          "enum": ["device", "intake-service", "forensic-analyst", "prosecutor", "defender", "auditor"]
        },
        "agency": { "type": "string", "minLength": 1 },
        "auth_method": { "type": "string", "minLength": 1 },
        "session_id": { "type": "string" }
      }
    },
    "reason_code": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "device_attestation": {
      "type": "object",
      "additionalProperties": false,
      "required": ["device_id", "capture_sha256", "key_id", "sig_b64"],
      "properties": {
        "device_id": { "type": "string", "minLength": 1 },
        "capture_sha256": { "type": "string", "pattern": "^[0-9a-f]{64}$" },
        "key_id": { "type": "string", "minLength": 1 },
        "sig_b64": { "type": "string", "minLength": 1 }
      }
    },
    "integrity_check": {
      "type": "object",
      "additionalProperties": false,
      "required": ["hash_verified", "worm_locked"],
      "properties": {
        "hash_verified": { "type": "boolean" },
        "worm_locked": { "type": "boolean" },
        "retention_until_utc": { "type": "string", "format": "date-time" }
      }
    },
    "signature": {
      "type": "object",
      "additionalProperties": false,
      "required": ["signer_key_id", "alg", "sig_b64"],
      "properties": {
        "signer_key_id": { "type": "string", "minLength": 1 },
        "alg": { "type": "string", "enum": ["Ed25519", "ECDSA-P384"] },
        "sig_b64": { "type": "string", "minLength": 1 }
      }
    }
  }
}
000000000000evidence.justice.gov/v1alpha1300apiVersion: evidence.justice.gov/v1alpha1
kind: EvidenceVaultSpec
metadata:
  name: forensic-digital-evidence-vault
  jurisdiction: "US-IN-EVV"
  complianceStandards:
    - "ISO-IEC-27001"
    - "ISO-IEC-17025"
    - "CJIS-Audit-Principles"
vault:
  wormMode: "COMPLIANCE_LOCK"
  allowOverwrite: false
  allowDeleteBeforeRetentionExpiry: false
  hashAlgorithm: "SHA-256"
  signatureAlgorithm: "Ed25519"
  masterObjectPrefix: "masters/"
  derivativeObjectPrefix: "derivatives/"
  retentionPolicy:
    defaultClass: "felony-evidence"
    classes:
      misdemeanor-closed: "P7Y"
      felony-evidence: "P75Y"
      homicide-or-capital: "P999Y"
    legalHoldOverridesRetention: true
ledger:
  format: "JSONL"
  genesisHash: "0000000000000000000000000000000000000000000000000000000000000000"
  canonicalSerialization: "RFC8785-JCS-or-sorted-compact-UTF8"
  chainFormula: "SHA256(prev_chain_hash + ':' + entry_id + ':' + event_type + ':' + occurred_at_utc + ':' + artifact_sha256)"
  checkpointIntervalSeconds: 300
  requireExternalTimestampAnchor: true
300apiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: global-news-and-pipelines-integrity-policy
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

conduct_and_integrity:
  forbid_corruption_and_bribery: true
  forbid_false_accusations_and_lies: true
  forbid_blackmail_and_sex_extortion: true
  forbid_copyright_and_infringement: true
  forbid_stealing_and_cheating: true
  require_respect_kindness_honesty: true
  forbid_gossip_and_unverified_claims: true

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true
      - forbid_bribery_or_backdoor_overrides: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Honest Attribution, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources:
          - "node-1"
          - "node-2"
          - "canonical-diode"
          - "wire-ap"
          - "wire-reuters"
          - "wire-afp"
          - "wire-bloomberg"
          - "broadcast-global"
          - "regional-stations-diode"
          - "global-pipeline-collector"
      - deny_spoofed_identity_headers: true
      - forbid_false_attribution_or_lying: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion, Extortion Exposure, or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - forbid_coercive_or_extortion_payloads: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, Anti-Cheating, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true
      - forbid_copyright_infringement: true
      - forbid_cheating_or_replay_bypass: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, No False Accusations or Gossip, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - forbid_false_accusations_and_gossip: true
      - require_honest_verification_status: true
      - tamper_evident_ledger: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege, Respectful Boundaries, and Hard Resource Limits"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_tenant_reads: true
      - require_respectful_and_kind_governance: true
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""One-way-in, no-way-out deterministic ingestion engine bound by the Ten Commandments."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import socket
import sys
from datetime import datetime, timezone
from pathlib import Path

SHA256_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")
SHA256_HEX_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_SOURCES = {"node-1", "node-2", "canonical-diode"}
GENESIS_HASH = "0" * 64


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def assert_no_way_out_egress() -> None:
    """Commandment VII: Verify outbound network egress is disabled at runtime."""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(0.2)
        sock.connect(("192.0.2.1", 9))
        sock.close()
        raise RuntimeError("VIOLATION [VII]: Outbound network route exists; no-way-out invariant broken.")
    except OSError:
        # Expected when network_mode is "none" (ENETUNREACH)
        pass


def has_symlink_component(base_dir: Path, rel_path: Path) -> bool:
    """Commandment II: Check every path component for symlinks without following them."""
    current = base_dir
    for part in rel_path.parts:
        if part in ("", "."):
            continue
        if part == "..":
            return True
        current = current / part
        if current.is_symlink():
            return True
    return False


def validate_lineage_fields(record: dict[str, object]) -> tuple[bool, str]:
    """Commandment III & V: Enforce allowlisted source and complete lineage provenance."""
    source = record.get("source")
    if not isinstance(source, str) or source not in ALLOWED_SOURCES:
        return False, "invalid or disallowed source"

    ts = record.get("ts")
    if isinstance(ts, bool) or not isinstance(ts, int) or ts < 0:
        return False, "invalid timestamp ts"

    batch_id = record.get("batch_id")
    if not isinstance(batch_id, str) or not batch_id.strip():
        return False, "missing or empty batch_id"

    parent_sha256 = record.get("parent_sha256")
    if not isinstance(parent_sha256, str) or not SHA256_HEX_RE.match(parent_sha256):
        return False, "invalid parent_sha256"

    return True, "ok"


def load_ledger_state(ledger_path: Path) -> tuple[str, set[str]]:
    """Commandment IX & VI: Read append-only hash-chained ledger and known record hashes."""
    prev_chain_hash = GENESIS_HASH
    seen_record_hashes: set[str] = set()
    if not ledger_path.exists():
        return prev_chain_hash, seen_record_hashes

    if ledger_path.is_symlink() or not ledger_path.is_file():
        raise RuntimeError("VIOLATION [II]: Ledger path is not a regular file.")

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue
        entry = json.loads(raw)
        if entry.get("prev_chain_hash") != prev_chain_hash:
            raise RuntimeError(f"VIOLATION [IX]: Ledger chain broken at line {line_no}.")
        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{entry['batch_file']}:{entry['output_sha256']}:{entry['record_count']}".encode("utf-8")
        )
        if entry.get("chain_hash") != expected_chain:
            raise RuntimeError(f"VIOLATION [IX]: Ledger tamper detected at line {line_no}.")
        prev_chain_hash = expected_chain
        for rhash in entry.get("record_hashes", []):
            seen_record_hashes.add(rhash)

    return prev_chain_hash, seen_record_hashes


def ingest_batches(input_dir: Path, out_dir: Path) -> int:
    # Commandment VII: Confirm zero network egress
    try:
        assert_no_way_out_egress()
    except RuntimeError as exc:
        print(str(exc), file=sys.stderr)
        return 1

    # Commandment IV: Respect Sabbath / maintenance quiescence lock
    if (input_dir / ".SABBATH_QUIESCE").exists():
        print("HALTED [IV]: .SABBATH_QUIESCE active; ingestion paused for audit window.", file=sys.stderr)
        return 1

    # Commandment I: Single canonical manifest authority
    manifest = input_dir / "MANIFEST.sha256"
    if manifest.is_symlink() or not manifest.is_file():
        print("VIOLATION [I]: Missing or invalid MANIFEST.sha256.", file=sys.stderr)
        return 1

    if not input_dir.is_dir() or input_dir.is_symlink():
        print("VIOLATION [II]: input_dir must be a non-symlink directory.", file=sys.stderr)
        return 1

    if not out_dir.is_dir() or out_dir.is_symlink():
        print("VIOLATION [II]: out_dir must be a non-symlink directory.", file=sys.stderr)
        return 1

    input_resolved = input_dir.resolve(strict=True)
    out_resolved = out_dir.resolve(strict=True)

    # Commandment VII: Ensure input and output directories are strictly distinct
    if (
        input_resolved == out_resolved
        or input_resolved.is_relative_to(out_resolved)
        or out_resolved.is_relative_to(input_resolved)
    ):
        print("VIOLATION [VII]: input_dir and out_dir must be strictly isolated.", file=sys.stderr)
        return 1

    ledger_path = out_dir / "LEDGER.jsonl"
    try:
        prev_chain_hash, seen_record_hashes = load_ledger_state(ledger_path)
    except RuntimeError as exc:
        print(str(exc), file=sys.stderr)
        return 1

    manifest_lines = [
        ln.strip()
        for ln in manifest.read_text(encoding="utf-8").splitlines()
        if ln.strip() and not ln.strip().startswith("#")
    ]
    if not manifest_lines:
        print("VIOLATION [I]: Empty MANIFEST.sha256.", file=sys.stderr)
        return 1

    for ln in manifest_lines:
        m = SHA256_LINE_RE.match(ln)
        if not m:
            print(f"VIOLATION [IX]: Malformed manifest entry: {ln}", file=sys.stderr)
            return 1

        expected_sha, rel_name = m.group(1), m.group(2)
        rel_path = Path(rel_name)
        if rel_path.is_absolute() or ".." in rel_path.parts:
            print(f"VIOLATION [II]: Path traversal blocked: {rel_name}", file=sys.stderr)
            return 1

        # Commandment II: Check each intermediate and final path component before resolving
        if has_symlink_component(input_dir, rel_path):
            print(f"VIOLATION [II]: Symlink blocked in source path: {rel_name}", file=sys.stderr)
            return 1

        src_file = (input_dir / rel_path).resolve(strict=False)
        if not src_file.is_relative_to(input_resolved) or src_file.is_symlink() or not src_file.is_file():
            print(f"VIOLATION [II]: Unverified source file: {rel_name}", file=sys.stderr)
            return 1

        # Commandment IX: Verify source digest prior to reading records
        actual_sha = sha256_file(src_file)
        if actual_sha != expected_sha:
            print(f"VIOLATION [IX]: SHA-256 mismatch on {rel_name}", file=sys.stderr)
            return 1

        # Commandment VI: Never overwrite existing output artifacts (WORM)
        sealed_name = f"{src_file.stem}.sealed.jsonl"
        if has_symlink_component(out_dir, Path(sealed_name)):
            print(f"VIOLATION [II/VI]: Symlink blocked at output path: {sealed_name}", file=sys.stderr)
            return 1

        sealed_out_file = out_dir / sealed_name
        if sealed_out_file.exists():
            print(f"VIOLATION [VI]: Output already exists (WORM forbids overwrite): {sealed_out_file.name}", file=sys.stderr)
            return 1

        accepted_lines: list[str] = []
        batch_record_hashes: list[str] = []

        for line_idx, raw_line in enumerate(src_file.read_text(encoding="utf-8").splitlines(), start=1):
            if not raw_line.strip():
                continue
            try:
                record = json.loads(raw_line)
            except json.JSONDecodeError as exc:
                print(f"VIOLATION [IX]: Malformed JSON at {rel_name}:{line_idx}: {exc}", file=sys.stderr)
                return 1

            if not isinstance(record, dict):
                print(f"VIOLATION [V]: Record must be a JSON object at {rel_name}:{line_idx}", file=sys.stderr)
                return 1

            valid_lineage, reason = validate_lineage_fields(record)
            if not valid_lineage:
                print(f"VIOLATION [III/V]: {reason} at {rel_name}:{line_idx}", file=sys.stderr)
                return 1

            # Deterministic canonical hash for deduplication (Commandment IX)
            canonical_payload = json.dumps(record, sort_keys=True, separators=(",", ":")).encode("utf-8")
            rec_hash = sha256_bytes(canonical_payload)
            if rec_hash in seen_record_hashes:
                continue

            seen_record_hashes.add(rec_hash)
            batch_record_hashes.append(rec_hash)

            # Stamp immutable parent lineage (Commandment V)
            enriched = {
                "record_sha256": rec_hash,
                "parent_batch": rel_name,
                "parent_batch_sha256": actual_sha,
                "record_parent_sha256": record["parent_sha256"],
                "batch_id": record["batch_id"],
                "ingested_utc": datetime.now(timezone.utc).isoformat(),
                "payload": record,
            }
            accepted_lines.append(json.dumps(enriched, sort_keys=True, separators=(",", ":")))

        # Write sealed output atomically using O_CREAT | O_EXCL (Commandment VI)
        out_bytes = ("\n".join(accepted_lines) + ("\n" if accepted_lines else "")).encode("utf-8")
        fd = os.open(sealed_out_file, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
        try:
            os.write(fd, out_bytes)
            os.fsync(fd)
        finally:
            os.close(fd)

        out_sha = sha256_bytes(out_bytes)
        chain_hash = sha256_bytes(
            f"{prev_chain_hash}:{sealed_out_file.name}:{out_sha}:{len(accepted_lines)}".encode("utf-8")
        )
        ledger_entry = {
            "prev_chain_hash": prev_chain_hash,
            "chain_hash": chain_hash,
            "batch_file": sealed_out_file.name,
            "input_file": rel_name,
            "input_sha256": actual_sha,
            "output_sha256": out_sha,
            "record_count": len(accepted_lines),
            "record_hashes": batch_record_hashes,
        }
        with ledger_path.open("a", encoding="utf-8") as lf:
            lf.write(json.dumps(ledger_entry, sort_keys=True, separators=(",", ":")) + "\n")
            lf.flush()
            os.fsync(lf.fileno())

        prev_chain_hash = chain_hash

    return 0


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Deterministic one-way-in, no-way-out batch ingestion engine."
    )
    parser.add_argument(
        "--input-dir",
        type=Path,
        required=True,
        help="Path to the read-only/isolated inbound staging directory containing MANIFEST.sha256.",
    )
    parser.add_argument(
        "--out-dir",
        type=Path,
        required=True,
        help="Path to the isolated sealed output and ledger directory.",
    )
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    return ingest_batches(args.input_dir, args.out_dir)


if __name__ == "__main__":
    raise SystemExit(main())
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans / WK Precision Enterprise LLC
# SPDX-License-Identifier: LicenseRef-Proprietary-Commercial
"""One-way-in, no-way-out deterministic ingestion engine bound by the Ten Commandments."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import socket
import sys
from datetime import datetime, timezone
from pathlib import Path

SHA256_LINE_RE = re.compile(r"^([0-9a-f]{64})\s+\*?([^\s/][^\0\n]*)$")
ALLOWED_SOURCES = {"node-1", "node-2", "canonical-diode"}
GENESIS_HASH = "0" * 64


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def assert_no_way_out_egress() -> None:
    """Commandment VII: Verify outbound network egress is disabled at runtime."""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(0.2)
        sock.connect(("192.0.2.1", 9))
        sock.close()
        raise RuntimeError("VIOLATION [VII]: Outbound network route exists; no-way-out invariant broken.")
    except OSError:
        # Expected when network_mode is "none" (ENETUNREACH)
        pass


def load_ledger_state(ledger_path: Path) -> tuple[str, set[str]]:
    """Commandment IX & VI: Read append-only hash-chained ledger and known record hashes."""
    prev_chain_hash = GENESIS_HASH
    seen_record_hashes: set[str] = set()
    if not ledger_path.exists():
        return prev_chain_hash, seen_record_hashes

    if ledger_path.is_symlink() or not ledger_path.is_file():
        raise RuntimeError("VIOLATION [II]: Ledger path is not a regular file.")

    for line_no, raw in enumerate(ledger_path.read_text(encoding="utf-8").splitlines(), start=1):
        if not raw.strip():
            continue
        entry = json.loads(raw)
        if entry.get("prev_chain_hash") != prev_chain_hash:
            raise RuntimeError(f"VIOLATION [IX]: Ledger chain broken at line {line_no}.")
        expected_chain = sha256_bytes(
            f"{prev_chain_hash}:{entry['batch_file']}:{entry['output_sha256']}:{entry['record_count']}".encode()
        )
        if entry.get("chain_hash") != expected_chain:
            raise RuntimeError(f"VIOLATION [IX]: Ledger tamper detected at line {line_no}.")
        prev_chain_hash = expected_chain
        for rhash in entry.get("record_hashes", []):
            seen_record_hashes.add(rhash)

    return prev_chain_hash, seen_record_hashes


def ingest_batches(input_dir: Path, out_dir: Path) -> int:
    # Commandment VII: Confirm zero network egress
    assert_no_way_out_egress()

    # Commandment IV: Respect Sabbath / maintenance quiescence lock
    if (input_dir / ".SABBATH_QUIESCE").exists():
        print("HALTED [IV]: .SABBATH_QUIESCE active; ingestion paused for audit window.", file=sys.stderr)
        return 1

    # Commandment I: Single canonical manifest authority
    manifest = input_dir / "MANIFEST.sha256"
    if not manifest.is_file() or manifest.is_symlink():
        print("VIOLATION [I]: Missing or invalid MANIFEST.sha256.", file=sys.stderr)
        return 1

    input_resolved = input_dir.resolve(strict=True)
    out_resolved = out_dir.resolve(strict=True)

    # Commandment VII: Ensure input and output directories are strictly distinct
    if input_resolved == out_resolved or input_resolved.is_relative_to(out_resolved) or out_resolved.is_relative_to(input_resolved):
        print("VIOLATION [VII]: input_dir and out_dir must be strictly isolated.", file=sys.stderr)
        return 1

    ledger_path = out_dir / "LEDGER.jsonl"
    prev_chain_hash, seen_record_hashes = load_ledger_state(ledger_path)

    manifest_lines = [
        ln.strip()
        for ln in manifest.read_text(encoding="utf-8").splitlines()
        if ln.strip() and not ln.strip().startswith("#")
    ]
    if not manifest_lines:
        print("VIOLATION [I]: Empty MANIFEST.sha256.", file=sys.stderr)
        return 1

    for ln in manifest_lines:
        m = SHA256_LINE_RE.match(ln)
        if not m:
            print(f"VIOLATION [IX]: Malformed manifest entry: {ln}", file=sys.stderr)
            return 1

        expected_sha, rel_name = m.group(1), m.group(2)
        if ".." in Path(rel_name).parts:
            print(f"VIOLATION [II]: Path traversal blocked: {rel_name}", file=sys.stderr)
            return 1

        src_file = (input_dir / rel_name).resolve()
        if not src_file.is_relative_to(input_resolved) or src_file.is_symlink() or not src_file.is_file():
            print(f"VIOLATION [II]: Unverified source file: {rel_name}", file=sys.stderr)
            return 1

        # Commandment IX: Verify source digest prior to reading records
        actual_sha = sha256_file(src_file)
        if actual_sha != expected_sha:
            print(f"VIOLATION [IX]: SHA-256 mismatch on {rel_name}", file=sys.stderr)
            return 1

        # Commandment VI: Never overwrite existing output artifacts (WORM)
        sealed_out_file = out_dir / f"{src_file.stem}.sealed.jsonl"
        if sealed_out_file.exists():
            print(f"VIOLATION [VI]: Output already exists (WORM forbids overwrite): {sealed_out_file.name}", file=sys.stderr)
            return 1

        accepted_lines: list[str] = []
        batch_record_hashes: list[str] = []

        for line_idx, raw_line in enumerate(src_file.read_text(encoding="utf-8").splitlines(), start=1):
            if not raw_line.strip():
                continue
            record = json.loads(raw_line)

            # Commandment III & V: Enforce valid source identity and timestamp lineage
            source = record.get("source")
            ts = record.get("ts")
            if source not in ALLOWED_SOURCES or not isinstance(ts, int):
                print(f"VIOLATION [III/V]: Invalid source or missing lineage ts at {rel_name}:{line_idx}", file=sys.stderr)
                return 1

            # Deterministic canonical hash for deduplication (Commandment IX)
            canonical_payload = json.dumps(record, sort_keys=True, separators=(",", ":")).encode("utf-8")
            rec_hash = sha256_bytes(canonical_payload)
            if rec_hash in seen_record_hashes:
                continue

            seen_record_hashes.add(rec_hash)
            batch_record_hashes.append(rec_hash)

            # Stamp immutable parent lineage (Commandment V)
            enriched = {
                "record_sha256": rec_hash,
                "parent_batch": rel_name,
                "parent_sha256": actual_sha,
                "ingested_utc": datetime.now(timezone.utc).isoformat(),
                "payload": record,
            }
            accepted_lines.append(json.dumps(enriched, sort_keys=True, separators=(",", ":")))

        # Write sealed output atomically using O_CREAT | O_EXCL (Commandment VI)
        out_bytes = ("\n".join(accepted_lines) + ("\n" if accepted_lines else "")).encode("utf-8")
        fd = os.open(sealed_out_file, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
        try:
            os.write(fd, out_bytes)
        finally:
            os.close(fd)

        out_sha = sha256_bytes(out_bytes)
        chain_hash = sha256_bytes(
            f"{prev_chain_hash}:{sealed_out_file.name}:{out_sha}:{len(accepted_lines)}".encode()
        )
        ledger_entry = {
            "prev_chain_hash": prev_chain_hash,
            "chain_hash": chain_hash,
            "batch_file": sealed_out_file.name,
            "input_file": rel_name,
            "input_sha256": actual_sha,
            "output_sha256": out_sha,
            "record_count": len(accepted_lines),
            "record_hashes": batch_record_hashes,
        }
        with ledger_path.open("a", encoding="utf-8") as lf:
            lf.write(json.dumps(ledger_entry, sort_keys=True, separators=(",", ":")) + "\n")

        prev_chain_hash = chain_hash
        print(f"[SEALED] {sealed_out_file.name} records={len(accepted_lines)} chain={chain_hash[:16]}...")

    return 0


def main() -> int:
    parser = argparse.ArgumentParser(description="One-way-in, no-way-out Ten Commandments pipeline ingestor.")
    parser.add_argument("--input-dir", type=Path, required=True)
    parser.add_argument("--out-dir", type=Path, required=True)
    args = parser.parse_args()
    return ingest_batches(args.input_dir, args.out_dir)


if __name__ == "__main__":
    raise SystemExit(main())
One way in no way out platforms and global data pipelines rules must abide by 

ten commandments


AI Mode
All
Images
Videos
Shopping
Short videos
Forums
News
Maps
Web
Books
Flights
Finance
Search tools
Feedback
Sponsored results

discover.indwes.edu
https://discover.indwes.edu › masters-program › online
MA, MDiv, and More - Designed for Working Ministers
Online Master of Arts in Ministry Degree and Program 
Read more
What customers love
Students and alumni praise the welcoming, Christ-centered community, beautiful campus,... More
Master of Divinity
United Church of God
https://www.ucg.org › booklet › commandments
Order free booklet today - The 10 Commandments: Free
There's Much More To These Commands Than Meets The Eye. Order Free Now. 
Read more
The 10 Commandments
The Bible and Ten Commandments
Watch Free Episodes
Free Bible Study Aids

Church of Jesus Christ
https://www.churchofjesuschrist.org
Church of Jesus Christ - Order a Free Bible
Discover lasting hope and draw closer to God through the restored gospel. 
Read more
Receive a Message of Hope
Looking for Answers?
Free In-Home Messages
Grow Closer to God
Pray with Us
Find Direction in Life
Find a Church Near You
Learn about Jesus Christ
usecreed.com
https://www.usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - The Ten Commandments List
The Bible has 10 commandments, given to Moses in Exodus 20 
Read more
10 Commandments in Order
The Ten Commandments - Creed

Ask the Bible Anything
Install
Hide sponsored results
AI Overview
How Does Proverbs Allude to the Ten Commandments ...
Do we have to keep the commandments given in the Old ...
The 10 commandments and Christians - New Christian Foundations
The Ten Commandments | My Jewish Learning
Ten Commandments Printable Wall Art, Catholic Bible Decor ...
10 Instructive Insights on the Ten Commandments: God's Gifts ...
The Ten Commandments (also known as the Decalogue) are ten foundational religious and ethical directives given by God to Moses at Mount Sinai, recorded primarily in Exodus 20 and Deuteronomy 5.


Wikipedia
 +2
The Ten Commandments in Order (Protestant & Common English Order)
No other gods: Worship no other gods before God.
No carved images or idols: Do not make or bow down to idols or graven images.
Do not misuse God's name: Do not take the name of the Lord in vain.
Keep the Sabbath holy: Set apart a day of rest and worship.
Honor your father and mother: Respect your parents.
Do not murder: Do not unlawfully kill another human being.
Do not commit adultery: Remain faithful to your spouse.
Do not steal: Do not take what belongs to someone else.
Do not give false testimony: Do not lie or bear false witness against your neighbor.
Do not covet: Do not lust after or desire what belongs to your neighbor (such as their home, spouse, or property).

You can read the full passage in Exodus 20 on Bible Gateway or explore more background on Ten Commandments on Wikipedia.

Origin & Historical Context
In the Hebrew Bible narrative, God delivers the Israelites from slavery in Egypt and establishes a covenant with them at Mount Sinai. The commands are inscribed on two stone tablets—later replaced after Moses breaks the first set—and placed in the Ark of the Covenant. The word Decalogue comes from the Greek dekalogos, meaning "ten words" (translating the Hebrew aseret haddevarim).


BibleProject
 +3
Biblical Versions & Numbering Differences
Exodus vs. Deuteronomy: The text appears in Exodus 20:1–17 and is restated roughly 40 years later in Deuteronomy 5:6–21 with subtle differences—for example, Exodus links the Sabbath to God's rest at creation, while Deuteronomy connects it to liberation from slavery in Egypt. (A third passage in Exodus 34 is sometimes called the "Ritual Decalogue.")


Wikipedia
 +2
Numbering traditions: The core substance is the same across traditions, though numbering varies. Protestant and Jewish traditions generally treat "no other gods" and "no idols" as separate commands and group coveting together, whereas Catholic and Lutheran traditions combine the first two into one command and split coveting into two.


usecreed.com
 +1
Significance & Consequences
Role in faith: Traditionally, the first group of commands focuses on relationship with God and the later commands focus on relationships with other people. In Christianity, Jesus summarizes the law around loving God and loving one's neighbor, and teachings emphasize grace and human inability to keep the law perfectly.


BibleProject
 +2
Breaking the commandments: In religious teaching, breaking them represents sin or rebellion against God and harm to others, carrying spiritual consequences, broken trust or community harm, and—within ancient Israelite law—specific legal or sacrificial remedies rather than a single uniform outcome.
If you want to go deeper, let me know:
Which aspect you're exploring (historical context, theological meaning, or differences between traditions)
Whether you're looking for a specific Bible translation or passage
AI can make mistakes, so double-check responses
Try without personalization




Sponsored
You might consider these options:

Regent University
Biblical & Theological Studies - Communicate Biblical Truth
Strengthen your understanding of biblical knowledge, theology, and ministry application.

United Church of God
All about the Ten Commandments - The Ten Commandments booklet
Learn how you can have a life full of blessings. Request this free Bible study aid now.


usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - 10 Commandments in Order
The Bible has 10 commandments, given to Moses in Exodus 20

Ask anything



Show more
People also ask
What are the 10 Commandments in order?
What are the 10 Commandments in the Bible?
Where are the original 10 Commandments in the Bible?
Do not go to bed with anger in your heart.?
Biblical Versions
.
What are the different versions of the Ten Commandments in the Bible?
Historical Context
.
What is the historical context of the Ten Commandments?
Significance in Christianity
.
What is the significance of the Ten Commandments in Christianity?
Key Themes
.
What are the key themes of the Ten Commandments?
Images
Ten Commandments Printable Wall Art, Catholic Bible Decor, Christian  Scripture Poster, Religious Home Decor, Minimalist Faith Print
Ten Commandments Printable Wall Art, Catholic Bible Decor, Christian Scripture Poster, Religious Home Decor, Minimalist Faith Print

Etsy
How Does Proverbs Allude to the Ten Commandments ...
How Does Proverbs Allude to the Ten Commandments ...

Reflections on Theological Topics of Interest - WordPress.com
10 Instructive Insights on the Ten Commandments: God's Gifts ...
10 Instructive Insights on the Ten Commandments: God's Gifts ...

Immanuel Lutheran Church | Tuscola IL Churches
10 Commandments List
10 Commandments List

Life, Hope & Truth
More images
People also search for
Sponsored results

discover.indwes.edu
https://discover.indwes.edu › masters-program › online
MA, MDiv, and More - Designed for Working Ministers
Image from indwes.edu
Online Master of Arts in Ministry Degree and Program. Create spiritual and relational bonds with...
10K+ visits in past month
Complete in Just Two Years
Master of Divinity
Wesley Seminary

Hallow
Google Play
Install now | The Ten Commandments: List, Biblical Origin, Meaning and Catholic
4.8(124,347)
Image from google.com
Hallow: Prayer & Meditation
Read user reviews
Install
Hide sponsored results

Bible Gateway
https://www.biblegateway.com
Exodus 20 NIV - The Ten Commandments - And God spoke
The Ten Commandments (A) “I am the Lord your God, land of slavery. (G) 3 “You shall have no other gods before [a] me. (H) 4 “You shall not make for yourself an ...

Wikipedia
https://en.wikipedia.org
Ten Commandments
The Ten Commandments are the foundational core of Jewish law (Halakha), connecting and supporting all other commandments and guiding Jewish ritual and ethics.
Terminology
Biblical narrative
Commandments text and...
Religious interpretations

usecreed.com
https://usecreed.com
The Ten Commandments: List, Order & Why People Say 12 - Creed
May 26, 2026 — The 10 Commandments · 1. You shall have no other gods before me. · 2. You shall not make for yourself a carved image. · 3. You shall not take ...

GotQuestions.org
https://www.gotquestions.org
What are the Ten Commandments? What is the Decalogue?
Feb 25, 2026 — The Ten Commandments (also known as the Decalogue) are ten laws in the Bible that God gave to the nation of Israel shortly after the exodus ...

Life, Hope & Truth
https://lifehopeandtruth.com
10 Commandments List
You shall have no other gods before Me. You shall not make idols. You shall not take the name of the LORD your God in vain.

churchofjesuschrist.org
https://www.churchofjesuschrist.org
The Ten Commandments | Come unto Christ
The Ten Commandments were given … 1 “Thou shalt have no other gods before me.” 2 “Thou shalt not make unto thee any graven image.” “Thou shalt not covet.”
People also search for
More search results
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
Update location
Dark theme: off
Help
Send feedback
Privacy
TermsapiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: one-way-diode-ten-commandments
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources: ["node-1", "node-2", "canonical-diode"]
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_tenant_reads: true
Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        else:
            fpath.write_text(new_content, encoding="utf-8")
            print(f"[UPDATED] Prepended {license_type} header: {fpath}")

    return updated_count, skipped_count


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Prepend license/copyright headers to Python, Go, shell, and JS/TS files."
    )
    parser.add_argument("root", type=Path, help="Target file or repository directory")
    parser.add_argument(
        "--license",
        choices=["MIT", "Apache-2.0", "Proprietary-Commercial"],
        default="MIT",
        help="License header profile",
    )
    parser.add_argument("--year", type=int, default=2026, help="Copyright year")
    parser.add_argument(
        "--holder",
        default="Robert Edward Evans / WK Precision Enterprise LLC",
        help="Copyright / rights holder",
    )
    parser.add_argument(
        "--exclude-dir",
        action="append",
        default=[],
        help="Additional directory name to exclude (repeatable)",
    )
    parser.add_argument("--dry-run", action="store_true", help="Preview changes without modifying files")
    parser.add_argument(
        "--check",
        action="store_true",
        help="Exit with code 1 if any target files lack a license header",
    )
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    if not args.root.exists():
        print(f"Error: path does not exist: {args.root}", file=sys.stderr)
        return 1

    excludes = set(DEFAULT_EXCLUDE_DIRS) | set(args.exclude_dir)
    updated, skipped = process_directory(
        root=args.root,
        license_type=args.license,
        year=args.year,
        holder=args.holder,
        exclude_dirs=excludes,
        dry_run=args.dry_run,
        check_only=args.check,
    )
    print(f"Summary: updated={updated}, skipped={skipped}")
    if args.check and updated > 0:
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
0#!/usr/bin/env python3
"""Master tracker for files, archives, Git repositories, SHA-256 hashes, and baseline drift."""

from __future__ import annotations

import argparse
import csv
import hashlib
import json
import os
import re
import sqlite3
import subprocess
import tarfile
import zipfile
from pathlib import Path

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
MANIFEST_LINE_RE = re.compile(r"^([0-9a-fA-F]{64})\s+\*?(.+)$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def inspect_archive(path: Path) -> list[dict]:
    entries: list[dict] = []
    lower = path.name.lower()
    try:
        if lower.endswith(".zip") and zipfile.is_zipfile(path):
            with zipfile.ZipFile(path, "r") as zf:
                for info in zf.infolist():
                    if info.is_dir():
                        continue
                    raw = zf.read(info.filename)
                    entries.append({
                        "member": info.filename,
                        "size": info.file_size,
                        "sha256": sha256_bytes(raw),
                    })
        elif lower.endswith((".tar.gz", ".tgz", ".tar.bz2", ".tar.xz", ".tar")) and tarfile.is_tarfile(path):
            with tarfile.open(path, "r:*") as tf:
                for member in tf.getmembers():
                    if not member.isfile():
                        continue
                    extracted = tf.extractfile(member)
                    raw = extracted.read() if extracted else b""
                    entries.append({
                        "member": member.name,
                        "size": member.size,
                        "sha256": sha256_bytes(raw),
                    })
    except (OSError, zipfile.BadZipFile, tarfile.TarError) as exc:
        entries.append({"member": "<error>", "error": str(exc)})
    return entries


def git_repo_info(repo_dir: Path) -> dict | None:
    if not (repo_dir / ".git").exists():
        return None
    info: dict = {
        "repo_path": str(repo_dir),
        "head": "",
        "branch": "",
        "dirty": False,
        "unreachable_objects": 0,
    }
    try:
        head = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if head.returncode == 0:
            info["head"] = head.stdout.strip()

        branch = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "--abbrev-ref", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if branch.returncode == 0:
            info["branch"] = branch.stdout.strip()

        status = subprocess.run(
            ["git", "-C", str(repo_dir), "status", "--porcelain"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if status.returncode == 0:
            info["dirty"] = bool(status.stdout.strip())

        fsck = subprocess.run(
            ["git", "-C", str(repo_dir), "fsck", "--unreachable", "--dangling", "--no-reflogs"],
            capture_output=True, text=True, check=False, timeout=30,
        )
        if fsck.returncode == 0:
            info["unreachable_objects"] = sum(
                1 for line in fsck.stdout.splitlines() if line.startswith(("unreachable ", "dangling "))
            )
    except (OSError, subprocess.TimeoutExpired) as exc:
        info["git_error"] = str(exc)
    return info


def collect_records(root: Path, out_dir: Path, exclude_dirs: set[str]) -> list[dict]:
    records: list[dict] = []
    out_resolved = out_dir.resolve()

    for current_root, dirs, files in os.walk(root, followlinks=False):
        current_path = Path(current_root)
        current_resolved = current_path.resolve()

        if current_resolved == out_resolved or out_resolved in current_resolved.parents:
            dirs[:] = []
            continue

        dirs[:] = sorted(
            d for d in dirs
            if d not in exclude_dirs and not (current_path / d).is_symlink()
        )

        git_meta = git_repo_info(current_path)
        if git_meta is not None:
            git_payload = json.dumps(git_meta, sort_keys=True)
            records.append({
                "record_id": sha256_bytes(f"git:{current_path}:{git_meta.get('head','')}".encode()),
                "kind": "git_repo",
                "path": str(current_path),
                "size": 0,
                "sha256": sha256_bytes(git_payload.encode()),
                "archive_count": 0,
                "meta_json": git_payload,
            })

        for fname in sorted(files):
            fpath = current_path / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            try:
                st = fpath.lstat()
                digest = sha256_file(fpath)
            except OSError as exc:
                records.append({
                    "record_id": sha256_bytes(f"err:{fpath}:{exc}".encode()),
                    "kind": "file_error",
                    "path": str(fpath),
                    "size": 0,
                    "sha256": "",
                    "archive_count": 0,
                    "meta_json": json.dumps({"error": str(exc)}, sort_keys=True),
                })
                continue

            archive_entries = inspect_archive(fpath)
            kind = "archive" if archive_entries else "file"
            meta = {
                "mode": oct(st.st_mode & 0o7777),
                "mtime_ns": st.st_mtime_ns,
                "archive_entries": archive_entries,
            }
            records.append({
                "record_id": sha256_bytes(f"{kind}:{fpath}:{digest}".encode()),
                "kind": kind,
                "path": str(fpath),
                "size": st.st_size,
                "sha256": digest,
                "archive_count": len(archive_entries),
                "meta_json": json.dumps(meta, sort_keys=True),
            })

    return records


def load_baseline_entries(baseline_path: Path, root: Path) -> list[dict]:
    """Load expected items from a SHA-256 manifest or CSV file."""
    if not baseline_path.is_file():
        raise FileNotFoundError(f"Baseline file does not exist: {baseline_path}")

    entries: list[dict] = []
    if baseline_path.suffix.lower() == ".csv":
        with baseline_path.open("r", encoding="utf-8", newline="") as handle:
            reader = csv.DictReader(handle)
            for idx, row in enumerate(reader, start=1):
                clean_row = {k.strip(): (v or "").strip() for k, v in row.items() if k}
                digest = (
                    clean_row.get("sha256")
                    or clean_row.get("sha256_digest")
                    or clean_row.get("expected_sha256")
                    or ""
                ).lower()
                raw_path = (
                    clean_row.get("path")
                    or clean_row.get("file_path")
                    or clean_row.get("identifier")
                    or clean_row.get("rule_id")
                    or f"csv_row_{idx}"
                )
                resolved_path = str((root / raw_path).resolve()) if not Path(raw_path).is_absolute() else str(Path(raw_path).resolve())
                entries.append({
                    "source_ref": raw_path,
                    "resolved_path": resolved_path,
                    "expected_sha256": digest if SHA256_RE.match(digest) else "",
                })
    else:
        for line_no, raw_line in enumerate(baseline_path.read_text(encoding="utf-8").splitlines(), start=1):
            line = raw_line.strip()
            if not line or line.startswith("#"):
                continue
            match = MANIFEST_LINE_RE.match(line)
            if match:
                digest, rel_path = match.group(1).lower(), match.group(2).strip()
                resolved_path = str((root / rel_path).resolve()) if not Path(rel_path).is_absolute() else str(Path(rel_path).resolve())
                entries.append({
                    "source_ref": rel_path,
                    "resolved_path": resolved_path,
                    "expected_sha256": digest,
                })
            else:
                entries.append({
                    "source_ref": f"manifest_line_{line_no}",
                    "resolved_path": "",
                    "expected_sha256": "",
                    "parse_error": f"Unrecognized manifest line: {line}",
                })
    return entries


def compare_against_baseline(records: list[dict], baseline_entries: list[dict], root: Path) -> list[dict]:
    """Return drift records for missing or digest-changed items."""
    by_resolved_path: dict[str, dict] = {}
    by_basename: dict[str, list[dict]] = {}
    all_observed_digests: set[str] = set()

    for rec in records:
        if rec.get("kind") not in ("file", "archive"):
            continue
        p = Path(rec["path"])
        resolved = str(p.resolve())
        by_resolved_path[resolved] = rec
        by_basename.setdefault(p.name, []).append(rec)
        if rec.get("sha256"):
            all_observed_digests.add(rec["sha256"].lower())

    drift_events: list[dict] = []
    seen_events: set[tuple[str, str, str]] = set()

    for item in baseline_entries:
        source_ref = item["source_ref"]
        expected_sha = item.get("expected_sha256", "")
        resolved_path = item.get("resolved_path", "")

        matched_rec = by_resolved_path.get(resolved_path) if resolved_path else None
        iargs.checkhead.returncodebranch.returncodestatus.returncodeprintf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit
fsck.returncode# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""

from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        else:
            fpath.write_text(new_content, encoding="utf-8")
            print(f"[UPDATED] Prepended {license_type} header: {fpath}")

    return updated_count, skipped_count


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Prepend license/copyright headers to Python, Go, shell, and JS/TS files."
    )
    parser.add_argument("root", type=Path, help="Target file or repository directory")
    parser.add_argument(
        "--license",
        choices=["MIT", "Apache-2.0", "Proprietary-Commercial"],
        default="MIT",
        help="License header profile",
    )
    parser.add_argument("--year", type=int, default=2026, help="Copyright year")
    parser.add_argument(
        "--holder",
        default="Robert Edward Evans / WK Precision Enterprise LLC",
        help="Copyright / rights holder",
    )
    parser.add_argument(
        "--exclude-dir",
        action="append",
        default=[],
        help="Additional directory name to exclude (repeatable)",
    )
    parser.add_argument("--dry-run", action="store_true", help="Preview changes without modifying files")
    parser.add_argument(
        "--check",
        action="store_true",
        help="Exit with code 1 if any target files lack a license header",
    )
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    if not args.root.exists():
        print(f"Error: path does not exist: {args.root}", file=sys.stderr)
        return 1

    excludes = set(DEFAULT_EXCLUDE_DIRS) | set(args.exclude_dir)
    updated, skipped = process_directory(
        root=args.root,
        license_type=args.license,
        year=args.year,
        holder=args.holder,
        exclude_dirs=excludes,
        dry_run=args.dry_run,
        check_only=args.check,
    )
    print(f"Summary: updated={updated}, skipped={skipped}")
    if args.check and updated > 0:
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
0#!/usr/bin/env python3
"""Master tracker for files, archives, Git repositories, SHA-256 hashes, and baseline drift."""

from __future__ import annotations

import argparse
import csv
import hashlib
import json
import os
import re
import sqlite3
import subprocess
import tarfile
import zipfile
from pathlib import Path

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
MANIFEST_LINE_RE = re.compile(r"^([0-9a-fA-F]{64})\s+\*?(.+)$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def inspect_archive(path: Path) -> list[dict]:
    entries: list[dict] = []
    lower = path.name.lower()
    try:
        if lower.endswith(".zip") and zipfile.is_zipfile(path):
            with zipfile.ZipFile(path, "r") as zf:
                for info in zf.infolist():
                    if info.is_dir():
                        continue
                    raw = zf.read(info.filename)
                    entries.append({
                        "member": info.filename,
                        "size": info.file_size,
                        "sha256": sha256_bytes(raw),
                    })
        elif lower.endswith((".tar.gz", ".tgz", ".tar.bz2", ".tar.xz", ".tar")) and tarfile.is_tarfile(path):
            with tarfile.open(path, "r:*") as tf:
                for member in tf.getmembers():
                    if not member.isfile():
                        continue
                    extracted = tf.extractfile(member)
                    raw = extracted.read() if extracted else b""
                    entries.append({
                        "member": member.name,
                        "size": member.size,
                        "sha256": sha256_bytes(raw),
                    })
    except (OSError, zipfile.BadZipFile, tarfile.TarError) as exc:
        entries.append({"member": "<error>", "error": str(exc)})
    return entries


def git_repo_info(repo_dir: Path) -> dict | None:
    if not (repo_dir / ".git").exists():
        return None
    info: dict = {
        "repo_path": str(repo_dir),
        "head": "",
        "branch": "",
        "dirty": False,
        "unreachable_objects": 0,
    }
    try:
        head = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if head.returncode == 0:
            info["head"] = head.stdout.strip()

        branch = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "--abbrev-ref", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if branch.returncode == 0:
            info["branch"] = branch.stdout.strip()

        status = subprocess.run(
            ["git", "-C", str(repo_dir), "status", "--porcelain"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if status.returncode == 0:
            info["dirty"] = bool(status.stdout.strip())

        fsck = subprocess.run(
            ["git", "-C", str(repo_dir), "fsck", "--unreachable", "--dangling", "--no-reflogs"],
            capture_output=True, text=True, check=False, timeout=30,
        )
        if fsck.returncode == 0:
            info["unreachable_objects"] = sum(
                1 for line in fsck.stdout.splitlines() if line.startswith(("unreachable ", "dangling "))
            )
    except (OSError, subprocess.TimeoutExpired) as exc:
        info["git_error"] = str(exc)
    return info


def collect_records(root: Path, out_dir: Path, exclude_dirs: set[str]) -> list[dict]:
    records: list[dict] = []
    out_resolved = out_dir.resolve()

    for current_root, dirs, files in os.walk(root, followlinks=False):
        current_path = Path(current_root)
        current_resolved = current_path.resolve()

        if current_resolved == out_resolved or out_resolved in current_resolved.parents:
            dirs[:] = []
            continue

        dirs[:] = sorted(
            d for d in dirs
            if d not in exclude_dirs and not (current_path / d).is_symlink()
        )

        git_meta = git_repo_info(current_path)
        if git_meta is not None:
            git_payload = json.dumps(git_meta, sort_keys=True)
            records.append({
                "record_id": sha256_bytes(f"git:{current_path}:{git_meta.get('head','')}".encode()),
                "kind": "git_repo",
                "path": str(current_path),
                "size": 0,
                "sha256": sha256_bytes(git_payload.encode()),
                "archive_count": 0,
                "meta_json": git_payload,
            })

        for fname in sorted(files):
            fpath = current_path / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            try:
                st = fpath.lstat()
                digest = sha256_file(fpath)
            except OSError as exc:
                records.append({
                    "record_id": sha256_bytes(f"err:{fpath}:{exc}".encode()),
                    "kind": "file_error",
                    "path": str(fpath),
                    "size": 0,
                    "sha256": "",
                    "archive_count": 0,
                    "meta_json": json.dumps({"error": str(exc)}, sort_keys=True),
                })
                continue

            archive_entries = inspect_archive(fpath)
            kind = "archive" if archive_entries else "file"
            meta = {
                "mode": oct(st.st_mode & 0o7777),
                "mtime_ns": st.st_mtime_ns,
                "archive_entries": archive_entries,
            }
            records.append({
                "record_id": sha256_bytes(f"{kind}:{fpath}:{digest}".encode()),
                "kind": kind,
                "path": str(fpath),
                "size": st.st_size,
                "sha256": digest,
                "archive_count": len(archive_entries),
                "meta_json": json.dumps(meta, sort_keys=True),
            })

    return records


def load_baseline_entries(baseline_path: Path, root: Path) -> list[dict]:
    """Load expected items from a SHA-256 manifest or CSV file."""
    if not baseline_path.is_file():
        raise FileNotFoundError(f"Baseline file does not exist: {baseline_path}")

    entries: list[dict] = []
    if baseline_path.suffix.lower() == ".csv":
        with baseline_path.open("r", encoding="utf-8", newline="") as handle:
            reader = csv.DictReader(handle)
            for idx, row in enumerate(reader, start=1):
                clean_row = {k.strip(): (v or "").strip() for k, v in row.items() if k}
                digest = (
                    clean_row.get("sha256")
                    or clean_row.get("sha256_digest")
                    or clean_row.get("expected_sha256")
                    or ""
                ).lower()
                raw_path = (
                    clean_row.get("path")
                    or clean_row.get("file_path")
                    or clean_row.get("identifier")
                    or clean_row.get("rule_id")
                    or f"csv_row_{idx}"
                )
                resolved_path = str((root / raw_path).resolve()) if not Path(raw_path).is_absolute() else str(Path(raw_path).resolve())
                entries.append({
                    "source_ref": raw_path,
                    "resolved_path": resolved_path,
                    "expected_sha256": digest if SHA256_RE.match(digest) else "",
                })
    else:
        for line_no, raw_line in enumerate(baseline_path.read_text(encoding="utf-8").splitlines(), start=1):
            line = raw_line.strip()
            if not line or line.startswith("#"):
                continue
            match = MANIFEST_LINE_RE.match(line)
            if match:
                digest, rel_path = match.group(1).lower(), match.group(2).strip()
                resolved_path = str((root / rel_path).resolve()) if not Path(rel_path).is_absolute() else str(Path(rel_path).resolve())
                entries.append({
                    "source_ref": rel_path,
                    "resolved_path": resolved_path,
                    "expected_sha256": digest,
                })
            else:
                entries.append({
                    "source_ref": f"manifest_line_{line_no}",
                    "resolved_path": "",
                    "expected_sha256": "",
                    "parse_error": f"Unrecognized manifest line: {line}",
                })
    return entries


def compare_against_baseline(records: list[dict], baseline_entries: list[dict], root: Path) -> list[dict]:
    """Return drift records for missing or digest-changed items."""
    by_resolved_path: dict[str, dict] = {}
    by_basename: dict[str, list[dict]] = {}
    all_observed_digests: set[str] = set()

    for rec in records:
        if rec.get("kind") not in ("file", "archive"):
            continue
        p = Path(rec["path"])
        resolved = str(p.resolve())
        by_resolved_path[resolved] = rec
        by_basename.setdefault(p.name, []).append(rec)
        if rec.get("sha256"):
            all_observed_digests.add(rec["sha256"].lower())

    drift_events: list[dict] = []
    seen_events: set[tuple[str, str, str]] = set()

    for item in baseline_entries:
        source_ref = item["source_ref"]
        expected_sha = item.get("expected_sha256", "")
        resolved_path = item.get("resolved_path", "")

        matched_rec = by_resolved_path.get(resolved_path) if resolved_path else None
        if matched_rec is None and source_ref:
            candidates = by_basename.get(Path(source_ref).name, [])
            if len(candidates) == 1:
                matched_rec = candidates[0]

        if matched_rec is None:
            # If expected_sha exists anywhere in indexed files, treat as moved/present; otherwise missing
            if expected_sha and expected_sha in all_observed_digests:
                continue
            event_key = ("missing", source_ref, expected_sha)
            if event_key not in seen_events:
                seen_events.add(event_key)
                drift_events.append({
                    "event_id": sha256_bytes(f"missing:{source_ref}:{expected_sha}".encode()),
                    "status": "missing",
                    "source_ref": source_ref,
                    "observed_path": matched_rec["path"] if matched_rec else "",
                    "expected_sha256": expected_sha,
                    "actual_sha256": "",
                    "detail": item.get("parse_error", "Target item not found in indexed files"),
                })
        else:
            actual_sha = (matched_rec.get("sha256") or "").lower()
            if expected_sha and actual_sha != expected_sha:
                event_key = ("changed", matched_rec["path"], f"{expected_sha}->{actual_sha}")
                if event_key not in seen_events:
                    seen_events.add(event_key)
                    drift_events.append({
                        "event_id": sha256_bytes(f"changed:{matched_rec['path']}:{expected_sha}:{actual_sha}".encode()),
                        "status": "changed",
                        "source_ref": source_ref,
                        "observed_path": matched_rec["path"],
                        "expected_sha256": expected_sha,
                        "actual_sha25adpbetty-pipeline.service# 1. Stage a sample JSONL batch and generate its inbox manifest
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' | sudo tee /srv/adpbetty/inbox/batch_001.jsonl >/dev/null
(cd /srv/adpbetty/inbox && sudo sh -c 'sha256sum batch_001.jsonl > MANIFEST.sha256')

# 2. Trigger the hardened offline service
sudo systemctl start adpbetty-pipeline.service

# 3. Verify output manifest checksums in /srv/adpbetty/out
(cd /srv/adpbetty/out && sha256sum -c MANIFEST.sha256)
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-pipeline.timer
systemctl list-timers adpbetty-pipeline.timer
[Unit]
Description=Scheduled Offline Run for adpBetty Data Pipeline

[Timer]
OnCalendar=hourly
RandomizedDelaySec=120
Persistent=true
Unit=adpbetty-pipeline.service

[Install]
WantedBy=timers.target
[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
WorkingDirectory=/srv/adpbetty/inbox

# Abort immediately if inbox MANIFEST.sha256 is missing or any file fails SHA-256 verification
ExecStartPre=/usr/bin/sha256sum --check --strict /srv/adpbetty/inbox/MANIFEST.sha256

# Run offline deduplication and output manifest generation
ExecStart=/usr/bin/python3 /srv/adpbetty/pipeline/ingest_dedup.py \
  --input-dir /srv/adpbetty/inbox \
  --out-dir /srv/adpbetty/out
# Reload unit definitions and run the service once
sudo systemctl daemon-reload
sudo systemctl start adpbetty-pipeline.service

# Check unit exit state and sandbox properties
systemctl status adpbetty-pipeline.service
systemd-analyze security adpbetty-pipeline.service

# Inspect journal output for this run
sudo journalctl -u adpbetty-pipeline.service -n 50 --no-pager
sudo useradd --system --no-create-home --shell /usr/sbin/nologin adpbetty
sudo mkdir -p /srv/adpbetty/inbox /srv/adpbetty/out /srv/adpbetty/pipeline
sudo cp pipeline/ingest_dedup.py /srv/adpbetty/pipeline/
sudo chown -R root:root /srv/adpbetty
sudo chmod -R a+rX /srv/adpbetty
sudo chown adpbetty:adpbetty /srv/adpbetty/out
sudo chmod 0750 /srv/adpbetty/out
[Unit]
Description=adpBetty Offline Data Ingestion Pipeline
After=local-fs.target
ConditionPathIsDirectory=/srv/adpbetty/inbox
ConditionPathIsDirectory=/srv/adpbetty/out

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
WorkingDirectory=/srv/adpbetty

# Pipeline execution (offline, read-only inbox, write to out)
ExecStart=/usr/bin/python3 /srv/adpbetty/pipeline/ingest_dedup.py \
  --input-dir /srv/adpbetty/inbox \
  --out-dir /srv/adpbetty/out

# Network & filesystem isolation
PrivateNetwork=yes
ProtectSystem=strict
ProtectHome=yes
ReadOnlyPaths=/srv/adpbetty
ReadWritePaths=/srv/adpbetty/out
PrivateTmp=yes

# Privilege & kernel hardening
NoNewPrivileges=yes
CapabilityBoundingSet=
AmbientCapabilities=
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
RestrictNamespaces=yes
RestrictRealtime=yes
RestrictSUIDSGID=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM

# Resource ceilings
CPUQuota=200%
MemoryMax=1G
MemorySwapMax=0
TasksMax=128

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=adpbetty-pipeline

[Install]
WantedBy=multi-user.target
# 1. Confirm network mode is 'none' and read-only rootfs is true
docker inspect adpbetty-lockdown --format 'Net={{.HostConfig.NetworkMode}} ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{.HostConfig.CapDrop}}'

# 2. Verify inside the container that no external interface exists and rootfs is read-only
docker run --rm --network none --read-only --cap-drop=ALL --user 65534:65534 python:3.12-slim \
  python3 -c "import os, socket; print('UID:', os.getuid()); s=socket.socket(); s.settimeout(2); s.connect(('1.1.1.1', 443))"
{
  "icc": false,
  "userland-proxy": false,
  "no-new-privileges": true,
  "live-restore": true,
  "insecure-registries": [],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
# Block all forwarded egress from Docker subnets (172.16.0.0/12) to external interfaces
sudo iptables -I DOCKER-USER -s 172.16.0.0/12 ! -d 172.16.0.0/12 -j DROP

# Block forwarded IPv6 egress from Docker subnets if IPv6 is enabled
sudo ip6tables -I DOCKER-USER -s fd00::/8 ! -d fd00::/8 -j DROP
services:
  pipeline-lockdown:
    image: python:3.12-slim
    container_name: adpbetty-lockdown
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./out:/data/out:rw
    command: ["python3", "/data/inbox/ingest_dedup.py"]
#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""

from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        else:
            fpath.write_text(new_content, encoding="utf-8")
            print(f"[UPDATED] Prepended {license_type} header: {fpath}")

    return updated_count, skipped_count


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Prepend license/copyright headers to Python, Go, shell, and JS/TS files."
    )
    parser.add_argument("root", type=Path, help="Target file or repository directory")
    parser.add_argument(
        "--license",
        choices=["MIT", "Apache-2.0", "Proprietary-Commercial"],
        default="MIT",
        help="License header profile",
    )
    parser.add_argument("--year", type=int, default=2026, help="Copyright year")
    parser.add_argument(
        "--holder",
        default="Robert Edward Evans / WK Precision Enterprise LLC",
        help="Copyright / rights holder",
    )
    parser.add_argument(
        "--exclude-dir",
        action="append",
        default=[],
        help="Additional directory name to exclude (repeatable)",
    )
    parser.add_argument("--dry-run", action="store_true", help="Preview changes without modifying files")
    parser.add_argument(
        "--check",
        action="store_true",
        help="Exit with code 1 if any target files lack a license header",
    )
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    if not args.root.exists():
        print(f"Error: path does not exist: {args.root}", file=sys.stderr)
        return 1

    excludes = set(DEFAULT_EXCLUDE_DIRS) | set(args.exclude_dir)
    updated, skipped = process_directory(
        root=args.root,
        license_type=args.license,
        year=args.year,
        holder=args.holder,
        exclude_dirs=excludes,
        dry_run=args.dry_run,
        check_only=args.check,
    )
    print(f"Summary: updated={updated}, skipped={skipped}")
    if args.check and updated > 0:
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
0#!/usr/bin/env python3
"""Master tracker for files, archives, Git repositories, SHA-256 hashes, and baseline drift."""

from __future__ import annotations

import argparse
import csv
import hashlib
import json
import os
import re
import sqlite3
import subprocess
import tarfile
import zipfile
from pathlib import Path

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
MANIFEST_LINE_RE = re.compile(r"^([0-9a-fA-F]{64})\s+\*?(.+)$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def inspect_archive(path: Path) -> list[dict]:
    entries: list[dict] = []
    lower = path.name.lower()
    try:
        if lower.endswith(".zip") and zipfile.is_zipfile(path):
            with zipfile.ZipFile(path, "r") as zf:
                for info in zf.infolist():
                    if info.is_dir():
                        continue
                    raw = zf.read(info.filename)
                    entries.append({
                        "member": info.filename,
                        "size": info.file_size,
                        "sha256": sha256_bytes(raw),
                    })
        elif lower.endswith((".tar.gz", ".tgz", ".tar.bz2", ".tar.xz", ".tar")) and tarfile.is_tarfile(path):
            with tarfile.open(path, "r:*") as tf:
                for member in tf.getmembers():
                    if not member.isfile():
                        continue
                    extracted = tf.extractfile(member)
                    raw = extracted.read() if extracted else b""
                    entries.append({
                        "member": member.name,
                        "size": member.size,
                        "sha256": sha256_bytes(raw),
                    })
    except (OSError, zipfile.BadZipFile, tarfile.TarError) as exc:
        entries.append({"member": "<error>", "error": str(exc)})
    return entries


def git_repo_info(repo_dir: Path) -> dict | None:
    if not (repo_dir / ".git").exists():
        return None
    info: dict = {
        "repo_path": str(repo_dir),
        "head": "",
        "branch": "",
        "dirty": False,
        "unreachable_objects": 0,
    }
    try:
        head = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if head.returncode == 0:
            info["head"] = head.stdout.strip()

        branch = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "--abbrev-ref", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if branch.returncode == 0:
            info["branch"] = branch.stdout.strip()

        status = subprocess.run(
            ["git", "-C", str(repo_dir), "status", "--porcelain"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if status.returncode == 0:
            info["dirty"] = bool(status.stdout.strip())

        fsck = subprocess.run(
            ["git", "-C", str(repo_dir), "fsck", "--unreachable", "--dangling", "--no-reflogs"],
            capture_output=True, text=True, check=False, timeout=30,
        )
        if fsck.returncode == 0:
            info["unreachable_objects"] = sum(
                1 for line in fsck.stdout.splitlines() if line.startswith(("unreachable ", "dangling "))
            )
    except (OSError, subprocess.TimeoutExpired) as exc:
        info["git_error"] = str(exc)
    return info


def collect_records(root: Path, out_dir: Path, exclude_dirs: set[str]) -> list[dict]:
    records: list[dict] = []
    out_resolved = out_dir.resolve()

    for current_root, dirs, files in os.walk(root, followlinks=False):
        current_path = Path(current_root)
        current_resolved = current_path.resolve()

        if current_resolved == out_resolved or out_resolved in current_resolved.parents:
            dirs[:] = []
            continue

        dirs[:] = sorted(
            d for d in dirs
            if d not in exclude_dirs and not (current_path / d).is_symlink()
        )

        git_meta = git_repo_info(current_path)
        if git_meta is not None:
            git_payload = json.dumps(git_meta, sort_keys=True)
            records.append({
                "record_id": sha256_bytes(f"git:{current_path}:{git_meta.get('head','')}".encode()),
                "kind": "git_repo",
                "path": str(current_path),
                "size": 0,
                "sha256": sha256_bytes(git_payload.encode()),
                "archive_count": 0,
                "meta_json": git_payload,
            })

        for fname in sorted(files):
            fpath = current_path / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            try:
                st = fpath.lstat()
                digest = sha256_file(fpath)
            except OSError as exc:
                records.append({
                    "record_id": sha256_bytes(f"err:{fpath}:{exc}".encode()),
                    "kind": "file_error",
                    "path": str(fpath),
                    "size": 0,
                    "sha256": "",
                    "archive_count": 0,
                    "meta_json": json.dumps({"error": str(exc)}, sort_keys=True),
                })
                continue

            archive_entries = inspect_archive(fpath)
            kind = "archive" if archive_entries else "file"
            meta = {
                "mode": oct(st.st_mode & 0o7777),
                "mtime_ns": st.st_mtime_ns,
                "archive_entries": archive_entries,
            }
            records.append({
                "record_id": sha256_bytes(f"{kind}:{fpath}:{digest}".encode()),
                "kind": kind,
                "path": str(fpath),
                "size": st.st_size,
                "sha256": digest,
                "archive_count": len(archive_entries),
                "meta_json": json.dumps(meta, sort_keys=True),
            })

    return records


def load_baseline_entries(baseline_path: Path, root: Path) -> list[dict]:
    """Load expected items from a SHA-256 manifest or CSV file."""
    if not baseline_path.is_file():
        raise FileNotFoundError(f"Baseline file does not exist: {baseline_path}")

    entries: list[dict] = []
    if baseline_path.suffix.lower() == ".csv":
        with baseline_path.open("r", encoding="utf-8", newline="") as handle:
            reader = csv.DictReader(handle)
            for idx, row in enumerate(reader, start=1):
                clean_row = {k.strip(): (v or "").strip() for k, v in row.items() if k}
                digest = (
                    clean_row.get("sha256")
                    or clean_row.get("sha256_digest")
                    or clean_row.get("expected_sha256")
                    or ""
                ).lower()
                raw_path = (
                    clean_row.get("path")
                    or clean_row.get("file_path")
                    or clean_row.get("identifier")
                    or clean_row.get("rule_id")
                    or f"csv_row_{idx}"
                )
                resolved_path = str((root / raw_path).resolve()) if not Path(raw_path).is_absolute() else str(Path(raw_path).resolve())
                entries.append({
                    "source_ref": raw_path,
                    "resolved_path": resolved_path,
                    "expected_sha256": digest if SHA256_RE.match(digest) else "",
                })
    else:
        for line_no, raw_line in enumerate(baseline_path.read_text(encoding="utf-8").splitlines(), start=1):
            line = raw_line.strip()
            if not line or line.startswith("#"):
                continue
            match = MANIFEST_LINE_RE.match(line)
            if match:
                digest, rel_path = match.group(1).lower(), match.group(2).strip()
                resolved_path = str((root / rel_path).resolve()) if not Path(rel_path).is_absolute() else str(Path(rel_path).resolve())
                entries.append({
                    "source_ref": rel_path,
                    "resolved_path": resolved_path,
                    "expected_sha256": digest,
                })
            else:
                entries.append({
                    "source_ref": f"manifest_line_{line_no}",
                    "resolved_path": "",
                    "expected_sha256": "",
                    "parse_error": f"Unrecognized manifest line: {line}",
                })
    return entries


def compare_against_baseline(records: list[dict], baseline_entries: list[dict], root: Path) -> list[dict]:
    """Return drift records for missing or digest-changed items."""
    by_resolved_path: dict[str, dict] = {}
    by_basename: dict[str, list[dict]] = {}
    all_observed_digests: set[str] = set()

    for rec in records:
        if rec.get("kind") not in ("file", "archive"):
            continue
        p = Path(rec["path"])
        resolved = str(p.resolve())
        by_resolved_path[resolved] = rec
        by_basename.setdefault(p.name, []).append(rec)
        if rec.get("sha256"):
            all_observed_digests.add(rec["sha256"].lower())

    drift_events: list[dict] = []
    seen_events: set[tuple[str, str, str]] = set()

    for item in baseline_entries:
        source_ref = item["source_ref"]
        expected_sha = item.get("expected_sha256", "")
        resolved_path = item.get("resolved_path", "")

        matched_rec = by_resolved_path.get(resolved_path) if resolved_path else None
        if matched_rec is None and source_ref:
            candidates = by_basename.get(Path(source_ref).name, [])
            if len(candidates) == 1:
                matched_rec = candidates[0]

        if matched_rec is None:
            # If expected_sha exists anywhere in indexed files, treat as moved/present; otherwise missing
            if expected_sha and expected_sha in all_observed_digests:
                continue
            event_key = ("missing", source_ref, expected_sha)
            if event_key not in seen_events:
                seen_events.add(event_key)
                drift_events.append({
                    "event_id": sha256_bytes(f"missing:{source_ref}:{expected_sha}".encode()),
                    "status": "missing",
                    "source_ref": source_ref,
                    "observed_path": matched_rec["path"] if matched_rec else "",
                    "expected_sha256": expected_sha,
                    "actual_sha256": "",
                    "detail": item.get("parse_error", "Target item not found in indexed files"),
                })
        else:
            actual_sha = (matched_rec.get("sha256") or "").lower()
            if expected_sha and actual_sha != expected_sha:
                event_key = ("changed", matched_rec["path"], f"{expected_sha}->{actual_sha}")
                if event_key not in seen_events:
                    seen_events.add(event_key)
                    drift_events.append({
                        "event_id": sha256_bytes(f"changed:{matched_rec['path']}:{expected_sha}:{actual_sha}".encode()),
                        "status": "changed",
                        "source_ref": source_ref,
                        "observed_path": matched_rec["path"],
                        "expected_sha256": expected_sha,
                        "actual_sha256": actual_sha,
                        "deta# Preview changes across a repository without writing files
python3 apply_license_headers.py . --license MIT --year 2026 --dry-run

# Apply headers in place and skip files that already have license/copyright text
python3 apply_license_headers.py . --license MIT --year 2026

# Verify in CI that all source files have headers (exits 1 if any are missing)
python3 apply_license_headers.py . --license MIT --year 2026 --check
#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""

from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        else:
            fpath.write_text(new_content, encoding="utf-8")
            print(f"[UPDATED] Prepended {license_type} header: {fpath}")

    return updated_count, skipped_count


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Prepend license/copyright headers to Python, Go, shell, and JS/TS files."
    )
    parser.add_argument("root", type=Path, help="Target file or repository directory")
    parser.add_argument(
        "--license",
        choices=["MIT", "Apache-2.0", "Proprietary-Commercial"],
        default="MIT",
        help="License header profile",
    )
    parser.add_argument("--year", type=int, default=2026, help="Copyright year")
    parser.add_argument(
        "--holder",
        default="Robert Edward Evans / WK Precision Enterprise LLC",
        help="Copyright / rights holder",
    )
    parser.add_argument(
        "--exclude-dir",
        action="append",
        default=[],
        help="Additional directory name to exclude (repeatable)",
    )
    parser.add_argument("--dry-run", action="store_true", help="Preview changes without modifying files")
    parser.add_argument(
        "--check",
        action="store_true",
        help="Exit with code 1 if any target files lack a license header",
    )
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    if not args.root.exists():
        print(f"Error: path does not exist: {args.root}", file=sys.stderr)
        return 1

    excludes = set(DEFAULT_EXCLUDE_DIRS) | set(args.exclude_dir)
    updated, skipped = process_directory(
        root=args.root,
        license_type=args.license,
        year=args.year,
        holder=args.holder,
        exclude_dirs=excludes,
        dry_run=args.dry_run,
        check_only=args.check,
    )
    print(f"Summary: updated={updated}, skipped={skipped}")
    if args.check and updated > 0:
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
#!/usr/bin/env python3
"""Master tracker for files, archives, Git repositories, SHA-256 hashes, and baseline drift."""

from __future__ import annotations

import argparse
import csv
import hashlib
import json
import os
import re
import sqlite3
import subprocess
import tarfile
import zipfile
from pathlib import Path

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
MANIFEST_LINE_RE = re.compile(r"^([0-9a-fA-F]{64})\s+\*?(.+)$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def inspect_archive(path: Path) -> list[dict]:
    entries: list[dict] = []
    lower = path.name.lower()
    try:
        if lower.endswith(".zip") and zipfile.is_zipfile(path):
            with zipfile.ZipFile(path, "r") as zf:
                for info in zf.infolist():
                    if info.is_dir():
                        continue
                    raw = zf.read(info.filename)
                    entries.append({
                        "member": info.filename,
                        "size": info.file_size,
                        "sha256": sha256_bytes(raw),
                    })
        elif lower.endswith((".tar.gz", ".tgz", ".tar.bz2", ".tar.xz", ".tar")) and tarfile.is_tarfile(path):
            with tarfile.open(path, "r:*") as tf:
                for member in tf.getmembers():
                    if not member.isfile():
                        continue
                    extracted = tf.extractfile(member)
                    raw = extracted.read() if extracted else b""
                    entries.append({
                        "member": member.name,
                        "size": member.size,
                        "sha256": sha256_bytes(raw),
                    })
    except (OSError, zipfile.BadZipFile, tarfile.TarError) as exc:
        entries.append({"member": "<error>", "error": str(exc)})
    return entries


def git_repo_info(repo_dir: Path) -> dict | None:
    if not (repo_dir / ".git").exists():
        return None
    info: dict = {
        "repo_path": str(repo_dir),
        "head": "",
        "branch": "",
        "dirty": False,
        "unreachable_objects": 0,
    }
    try:
        head = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if head.returncode == 0:
            info["head"] = head.stdout.strip()

        branch = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "--abbrev-ref", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if branch.returncode == 0:
            info["branch"] = branch.stdout.strip()

        status = subprocess.run(
            ["git", "-C", str(repo_dir), "status", "--porcelain"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if status.returncode == 0:
            info["dirty"] = bool(status.stdout.strip())

        fsck = subprocess.run(
            ["git", "-C", str(repo_dir), "fsck", "--unreachable", "--dangling", "--no-reflogs"],
            capture_output=True, text=True, check=False, timeout=30,
        )
        if fsck.returncode == 0:
            info["unreachable_objects"] = sum(
                1 for line in fsck.stdout.splitlines() if line.startswith(("unreachable ", "dangling "))
            )
    except (OSError, subprocess.TimeoutExpired) as exc:
        info["git_error"] = str(exc)
    return info


def collect_records(root: Path, out_dir: Path, exclude_dirs: set[str]) -> list[dict]:
    records: list[dict] = []
    out_resolved = out_dir.resolve()

    for current_root, dirs, files in os.walk(root, followlinks=False):
        current_path = Path(current_root)
        current_resolved = current_path.resolve()

        if current_resolved == out_resolved or out_resolved in current_resolved.parents:
            dirs[:] = []
            continue

        dirs[:] = sorted(
            d for d in dirs
            if d not in exclude_dirs and not (current_path / d).is_symlink()
        )

        git_meta = git_repo_info(current_path)
        if git_meta is not None:
            git_payload = json.dumps(git_meta, sort_keys=True)
            records.append({
                "record_id": sha256_bytes(f"git:{current_path}:{git_meta.get('head','')}".encode()),
                "kind": "git_repo",
                "path": str(current_path),
                "size": 0,
                "sha256": sha256_bytes(git_payload.encode()),
                "archive_count": 0,
                "meta_json": git_payload,
            })

        for fname in sorted(files):
            fpath = current_path / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            try:
                st = fpath.lstat()
                digest = sha256_file(fpath)
            except OSError as exc:
                records.append({
                    "record_id": sha256_bytes(f"err:{fpath}:{exc}".encode()),
                    "kind": "file_error",
                    "path": str(fpath),
                    "size": 0,
                    "sha256": "",
                    "archive_count": 0,
                    "meta_json": json.dumps({"error": str(exc)}, sort_keys=True),
                })
                continue

            archive_entries = inspect_archive(fpath)
            kind = "archive" if archive_entries else "file"
            meta = {
                "mode": oct(st.st_mode & 0o7777),
                "mtime_ns": st.st_mtime_ns,
                "archive_entries": archive_entries,
            }
            records.append({
                "record_id": sha256_bytes(f"{kind}:{fpath}:{digest}".encode()),
                "kind": kind,
                "path": str(fpath),
                "size": st.st_size,
                "sha256": digest,
                "archive_count": len(archive_entries),
                "meta_json": json.dumps(meta, sort_keys=True),
            })

    return records


def load_baseline_entries(baseline_path: Path, root: Path) -> list[dict]:
    """Load expected items from a SHA-256 manifest or CSV file."""
    if not baseline_path.is_file():
        raise FileNotFoundError(f"Baseline file does not exist: {baseline_path}")

    entries: list[dict] = []
    if baseline_path.suffix.lower() == ".csv":
        with baseline_path.open("r", encoding="utf-8", newline="") as handle:
            reader = csv.DictReader(handle)
            for idx, row in enumerate(reader, start=1):
                clean_row = {k.strip(): (v or "").strip() for k, v in row.items() if k}
                digest = (
                    clean_row.get("sha256")
                    or clean_row.get("sha256_digest")
                    or clean_row.get("expected_sha256")
                    or ""
                ).lower()
                raw_path = (
                    clean_row.get("path")
                    or clean_row.get("file_path")
                    or clean_row.get("identifier")
                    or clean_row.get("rule_id")
                    or f"csv_row_{idx}"
                )
                resolved_path = str((root / raw_path).resolve()) if not Path(raw_path).is_absolute() else str(Path(raw_path).resolve())
                entries.append({
                    "source_ref": raw_path,
                    "resolved_path": resolved_path,
                    "expected_sha256": digest if SHA256_RE.match(digest) else "",
                })
    else:
        for line_no, raw_line in enumerate(baseline_path.read_text(encoding="utf-8").splitlines(), start=1):
            line = raw_line.strip()
            if not line or line.startswith("#"):
                continue
            match = MANIFEST_LINE_RE.match(line)
            if match:
                digest, rel_path = match.group(1).lower(), match.group(2).strip()
                resolved_path = str((root / rel_path).resolve()) if not Path(rel_path).is_absolute() else str(Path(rel_path).resolve())
                entries.append({
                    "source_ref": rel_path,
                    "resolved_path": resolved_path,
                    "expected_sha256": digest,
                })
            else:
                entries.append({
                    "source_ref": f"manifest_line_{line_no}",
                    "resolved_path": "",
                    "expected_sha256": "",
                    "parse_error": f"Unrecognized manifest line: {line}",
                })
    return entries


def compare_against_baseline(records: list[dict], baseline_entries: list[dict], root: Path) -> list[dict]:
    """Return drift records for missing or digest-changed items."""
    by_resolved_path: dict[str, dict] = {}
    by_basename: dict[str, list[dict]] = {}
    all_observed_digests: set[str] = set()

    for rec in records:
        if rec.get("kind") not in ("file", "archive"):
            continue
        p = Path(rec["path"])
        resolved = str(p.resolve())
        by_resolved_path[resolved] = rec
        by_basename.setdefault(p.name, []).append(rec)
        if rec.get("sha256"):
            all_observed_digests.add(rec["sha256"].lower())

    drift_events: list[dict] = []
    seen_events: set[tuple[str, str, str]] = set()

    for item in baseline_entries:
        source_ref = item["source_ref"]
        expected_sha = item.get("expected_sha256", "")
        resolved_path = item.get("resolved_path", "")

        matched_rec = by_resolved_path.get(resolved_path) if resolved_path else None
        if matched_rec is None and source_ref:
            candidates = by_basename.get(Path(source_ref).name, [])
            if len(candidates) == 1:
                matched_rec = candidates[0]

        if matched_rec is None:
            # If expected_sha exists anywhere in indexed files, treat as moved/present; otherwise missing
            if expected_sha and expected_sha in all_observed_digests:
                continue
            event_key = ("missing", source_ref, expected_sha)
            if event_key not in seen_events:
                seen_events.add(event_key)
                drift_events.append({
                    "event_id": sha256_bytes(f"missing:{source_ref}:{expected_sha}".encode()),
                    "status": "missing",
                    "source_ref": source_ref,
                    "observed_path": matched_rec["path"] if matched_rec else "",
                    "expected_sha256": expected_sha,
                    "actual_sha256": "",
                    "detail": item.get("parse_error", "Target item not found in indexed files"),
                })
        else:
            actual_sha = (matched_rec.get("sha256") or "").lower()
            if expected_sha and actual_sha != expected_sha:
                event_key = ("changed", matched_rec["path"], f"{expected_sha}->{actual_sha}")
                if event_key not in seen_events:
                    seen_events.add(event_key)
                    drift_events.append({
                        "event_id": sha256_bytes(f"changed:{matched_rec['path']}:{expected_sha}:{actual_sha}".encode()),
                        "status": "changed",
                        "source_ref": source_ref,
                        "observed_path": matched_rec["path"],
                        "expected_sha256": expected_sha,
                        "actual_sha256": actual_sha,
                        "detail": "SHA-256 digest differs from baseline",
                    })

    return drift_events


def write_master_outputs(records: list[dict], out_dir: Path, drift_events: list[dict] | None = None) -> None:
    out_dir.mkdir(parents=True, exist_ok=True)
    jsonl_path = out_dir / "master_records.jsonl"
    drift_jsonl_path = out_dir / "drift_report.jsonl"
    db_path = out_dir / "master_tracker.db"
    manifest_path = out_dir / "MASTER_MANIFEST.sha256"

    seen: set[str] = set()
    unique_records: list[dict] = []
    for rec in records:
        rid = rec["record_id"]
        if rid not in seen:
            seen.add(rid)
            unique_records.append(rec)

    events = drift_events or []

    with jsonl_path.open("w", encoding="utf-8") as jf:
        for rec in unique_records:
            jf.write(json.dumps(rec, sort_keys=True) + "\n")

    with drift_jsonl_path.open("w", encoding="utf-8") as df:
        for ev in events:
            df.write(json.dumps(ev, sort_keys=True) + "\n")

    conn = sqlite3.connect(db_path)
    try:
        conn.execute("PRAGMA journal_mode=WAL;")
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS master_records (
                record_id TEXT PRIMARY KEY,
                kind TEXT NOT NULL,
                path TEXT NOT NULL,
                size INTEGER NOT NULL,
                sha256 TEXT NOT NULL,
                archive_count INTEGER NOT NULL,
                meta_json TEXT NOT NULL
            )
            """
        )
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS drift_events (
                event_id TEXT PRIMARY KEY,
                status TEXT NOT NULL,
                source_ref TEXT NOT NULL,
                observed_path TEXT NOT NULL,
                expected_sha256 TEXT NOT NULL,
                actual_sha256 TEXT NOT NULL,
                detail TEXT NOT NULL
            )
            """
        )
        conn.execute(
            """
            CREATE VIEW IF NOT EXISTS tracker_summary AS
            SELECT
                kind,
                COUNT(*) AS item_count,
                SUM(size) AS total_bytes,
                SUM(archive_count) AS total_archive_members
            FROM master_records
            GROUP BY kind
            """
        )
        conn.execute(
            """
            CREATE VIEW IF NOT EXISTS drift_summary AS
            SELECT
                status,
                COUNT(*) AS event_count
            FROM drift_events
            GROUP BY status
            ORDER BY status
            """
        )
        for rec in unique_records:
            conn.execute(
                """
                INSERT OR REPLACE INTO master_records (
                    record_id, kind, path, size, sha256, archive_count, meta_json
                ) VALUES (?, ?, ?, ?, ?, ?, ?)
                """,
                (
                    rec["record_id"],
                    rec["kind"],
                    rec["path"],
                    rec["size"],
                    rec["sha256"],
                    rec["archive_count"],
                    rec["meta_json"],
                ),
            )
        for ev in events:
            conn.execute(
                """
                INSERT OR REPLACE INTO drift_events (
                    event_id, status, source_ref, observed_path,
                    expected_sha256, actual_sha256, detail
                ) VALUES (?, ?, ?, ?, ?, ?, ?)
                """,
                (
                    ev["event_id"],
                    ev["status"],
                    ev["source_ref"],
                    ev["observed_path"],
                    ev["expected_sha256"],
                    ev["actual_sha256"],
                    ev["detail"],
                ),
            )
        conn.commit()
    finally:
        conn.close()

    with manifest_path.open("w", encoding="utf-8") as mf:
        for artifact in (jsonl_path, drift_jsonl_path, db_path):
            mf.write(f"{sha256_file(artifact)}  {artifact.name}\n")


def main() -> None:
    parser = argparse.ArgumentParser(description="Master tracker for files, archives, Git state, SHA-256, and drift.")
    parser.add_argument("--root", type=Path, required=True, help="Root workspace directory to scan")
    parser.add_argument("--out-dir", type=Path, required=True, help="Destination directory for outputs")
    parser.add_argument(
        "--baseline",
        type=Path,
        default=None,
        help="Optional SHA-256 manifest or CSV file to compare against for missing/changed items",
    )
    parser.add_argument(
        "--exclude-dir",
        action="append",
        default=[],
        help="Directory name to skip (repeatable; e.g., .git, __pycache__, .venv)",
    )
    args = parser.parse_args()

    excludes = {"__pycache__", ".venv", "venv", "node_modules", *args.exclude_dir}
    records = collect_records(args.root, args.out_dir, excludes)
    drift_events: list[dict] = []
    if args.baseline is not None:
        baseline_entries = load_baseline_entries(args.baseline, args.root)
        drift_events = compare_against_baseline(records, baseline_entries, args.root)
    write_master_outputs(records, args.out_dir, drift_events)


if __name__ == "__main__":
    main()
head.returncodebranch.returncodeartifact.nameartifact.name1artifact.nameartifact.name
#!/usr/bin/env python3
"""Master tracker for files, archives, Git repositories, and SHA-256 manifests."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import sqlite3
import subprocess
import tarfile
import zipfile
from pathlib import Path


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def inspect_archive(path: Path) -> list[dict]:
    entries: list[dict] = []
    lower = path.name.lower()
    try:
        if lower.endswith(".zip") and zipfile.is_zipfile(path):
            with zipfile.ZipFile(path, "r") as zf:
                for info in zf.infolist():
                    if info.is_dir():
                        continue
                    raw = zf.read(info.filename)
                    entries.append({
                        "member": info.filename,
                        "size": info.file_size,
                        "sha256": sha256_bytes(raw),
                    })
        elif lower.endswith((".tar.gz", ".tgz", ".tar.bz2", ".tar.xz", ".tar")) and tarfile.is_tarfile(path):
            with tarfile.open(path, "r:*") as tf:
                for member in tf.getmembers():
                    if not member.isfile():
                        continue
                    extracted = tf.extractfile(member)
                    raw = extracted.read() if extracted else b""
                    entries.append({
                        "member": member.name,
                        "size": member.size,
                        "sha256": sha256_bytes(raw),
                    })
    except (OSError, zipfile.BadZipFile, tarfile.TarError) as exc:
        entries.append({"member": "<error>", "error": str(exc)})
    return entries


def git_repo_info(repo_dir: Path) -> dict | None:
    if not (repo_dir / ".git").exists():
        return None
    info: dict = {
        "repo_path": str(repo_dir),
        "head": "",
        "branch": "",
        "dirty": False,
        "unreachable_objects": 0,
    }
    try:
        head = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if head.returncode == 0:
            info["head"] = head.stdout.strip()

        branch = subprocess.run(
            ["git", "-C", str(repo_dir), "rev-parse", "--abbrev-ref", "HEAD"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if branch.returncode == 0:
            info["branch"] = branch.stdout.strip()

        status = subprocess.run(
            ["git", "-C", str(repo_dir), "status", "--porcelain"],
            capture_output=True, text=True, check=False, timeout=15,
        )
        if status.returncode == 0:
            info["dirty"] = bool(sargs.baselinehead.returncodebranch.returncodeartifact.nameartifact.name1artifact.nameartifact.namename: Verify Governance Keys, Badges, Permissions & License

on:
  push:
    branches: ["main", "master"]
  pull_request:
    branches: ["main", "master"]

permissions:
  contents: read

jobs:
  verify-governance:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install pytest
        run: python -m pip install --upgrade pip pytest

      - name: Expand and verify governance bundle
        run: |
          python3 master_access_license_expand.py \
            --out-dir /tmp/governance_bundle \
            --license MIT \
            --effective-date 2026-12-13
          python3 verify_access_license_bundle.py \
            --bundle-dir /tmp/governance_bundle

      - name: Run pytest governance tests
        run: pytest -v tests/test_master_access_license.py
from __future__ import annotations

import importlib.util
import json
import subprocess
import sys
from pathlib import Path
from types import ModuleType

import pytest


def _load_module(name: str, path: Path) -> ModuleType:
    spec = importlib.util.spec_from_file_location(name, path)
    assert spec is not None and spec.loader is not None
    mod = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    return mod


def _resolve_scripts(tmp_path: Path, repo_root: Path) -> tuple[Path, Path]:
    expand_candidates = (
        repo_root / "master_access_license_expand.py",
        repo_root / "scripts" / "master_access_license_expand.py",
        tmp_path / "master_access_license_expand.py",
    )
    verify_candidates = (
        repo_root / "verify_access_license_bundle.py",
        repo_root / "scripts" / "verify_access_license_bundle.py",
        tmp_path / "verify_access_license_bundle.py",
    )
    expand_script = next((p for p in expand_candidates if p.is_file()), None)
    verify_script = next((p for p in verify_candidates if p.is_file()), None)
    assert expand_script is not None, "master_access_license_expand.py not found"
    assert verify_script is not None, "verify_access_license_bundle.py not found"
    return expand_script, verify_script


@pytest.mark.parametrize("license_name", ["MIT", "Apache-2.0", "Proprietary-Commercial"])
def test_expand_and_verify_across_licenses(tmp_path: Path, license_name: str) -> None:
    repo_root = Path(__file__).resolve().parents[1]
    expand_script, verify_script = _resolve_scripts(tmp_path, repo_root)
    out_dir = tmp_path / f"governance_{license_name.lower()}"

    gen_proc = subprocess.run(
        [
            sys.executable,
            str(expand_script),
            "--out-dir",
            str(out_dir),
            "--license",
            license_name,
            "--effective-date",
            "2026-12-13",
        ],
        capture_output=True,
        text=True,
        check=False,
    )
    assert gen_proc.returncode == 0, f"Generator failed:\n{gen_proc.stdout}\n{gen_proc.stderr}"

    ver_proc = subprocess.run(
        [sys.executable, str(verify_script), "--bundle-dir", str(out_dir)],
        capture_output=True,
        text=True,
        check=False,
    )
    assert ver_proc.returncode == 0, f"Verifier failed:\n{ver_proc.stdout}\n{ver_proc.stderr}"

    meta = json.loads((out_dir / "license_metadata.json").read_text(encoding="utf-8"))
    assert meta["license_type"] == license_name


def test_role_permissions_and_tamper_detection(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parents[1]
    expand_script, verify_script = _resolve_scripts(tmp_path, repo_root)
    verifier = _load_module("verify_access_license_bundle", verify_script)
    out_dir = tmp_path / "governance_check"

    gen_proc = subprocess.run(
        [sys.executable, str(expand_script), "--out-dir", str(out_dir), "--license", "MIT"],
        capture_output=True,
        text=True,
        check=False,
    )
    assert gen_proc.returncode == 0

    badges_data = json.loads((out_dir / "badges_permissions.json").read_text(encoding="utf-8"))
    assert verifier.has_permission(badges_data, "super_master", "keys:rotate-and-revoke") is True
    assert verifier.has_permission(badges_data, "super_master", "license:grant-and-audit") is True
    assert verifier.has_permission(badges_data, "readonly_verifier", "repo:read") is True
    assert verifier.has_permission(badges_data, "readonly_verifier", "repo:admin") is False
    assert verifier.has_permission(badges_data, "unknown_role", "repo:read") is False

    # Tamper with LICENSE after generation and confirm verifier catches the manifest mismatch
    with (out_dir / "LICENSE").open("a", encoding="utf-8") as fh:
        fh.write("\n# Unauthorized post-manifest edit\n")

    tamper_proc = subprocess.run(
        [sys.executable, str(verify_script), "--bundle-dir", str(out_dir)],
        capture_output=True,
        text=True,
        check=False,
    )
    assert tamper_proc.returncode != 0
    assert "SHA-256 mismatch for LICENSE" in tamper_proc.stderr
importlib.utilspec.loader#!/usr/bin/env python3
"""Verify integrity, key hierarchy invariants, role permissions, and license metadata."""

from __future__ import annotations

import argparse
import hashlib
import hmac
import json
import re
import sys
from pathlib import Path
from typing import Any

MANIFEST_LINE_RE = re.compile(r"^([0-9a-fA-F]{64})\s+\*?(.+)$")
REQUIRED_FILES = (
    "master_keys_registry.json",
    "badges_permissions.json",
    "BADGES_AND_PERMISSIONS.md",
    "LICENSE",
    "license_metadata.json",
    "MANIFEST.sha256",
)


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            h.update(chunk)
    return h.hexdigest().lower()


def verify_manifest(bundle_dir: Path) -> list[str]:
    errors: list[str] = []
    for fname in REQUIRED_FILES:
        if not (bundle_dir / fname).is_file():
            errors.append(f"Missing required artifact: {fname}")
    if errors:
        return errors

    manifest_path = bundle_dir / "MANIFEST.sha256"
    expected_map: dict[str, str] = {}
    for line_no, raw_line in enumerate(manifest_path.read_text(encoding="utf-8").splitlines(), start=1):
        line = raw_line.strip()
        if not line:
            continue
        match = MANIFEST_LINE_RE.match(line)
        if not match:
            errors.append(f"Malformed MANIFEST.sha256 line {line_no}: {raw_line!r}")
            continue
        digest, rel_name = match.group(1).lower(), Path(match.group(2).strip()).name
        expected_map[rel_name] = digest

    for fname, expected_digest in expected_map.items():
        target = bundle_dir / fname
        if not target.is_file():
            errors.append(f"Manifest target missing on disk: {fname}")
            continue
        actual_digest = sha256_file(target)
        if not hmac.compare_digest(actual_digest, expected_digest):
            errors.append(f"SHA-256 mismatch for {fname}: expected={expected_digest} actual={actual_digest}")

    return errors


def verify_keys_and_badges(bundle_dir: Path) -> list[str]:
    errors: list[str] = []
    keys_data: dict[str, Any] = json.loads((bundle_dir / "master_keys_registry.json").read_text(encoding="utf-8"))
    badges_data: dict[str, Any] = json.loads((bundle_dir / "badges_permissions.json").read_text(encoding="utf-8"))

    hierarchy = keys_data.get("key_hierarchy", {})
    master = hierarchy.get("master_authority", {})
    signing = hierarchy.get("signing_subkey", {})
    attestation = hierarchy.get("artifact_attestation_key", {})

    if not master.get("forbid_parent_with_child_reuse"):
        errors.append("Key hierarchy must enforce forbid_parent_with_child_reuse=True")
    if signing.get("parent_key_id") != master.get("key_id"):
        errors.append("Signing subkey parent_key_id must match master key_id")
    if attestation.get("parent_key_id") != signing.get("key_id"):
        errors.append("Attestation key parent_key_id must match signing subkey key_id")

    if badges_data.get("default_effect") != "deny":
        errors.append("Badge policy default_effect must be 'deny'")

    badges = badges_data.get("badges", [])
    roles_seen = {b.get("role") for b in badges}
    for required_role in ("super_master", "maintainer_auditor", "readonly_verifier"):
        if required_role not in roles_seen:
            errors.append(f"Missing required governance role: {required_role}")

    for badge in badges:
        if badge.get("role") == "super_master" and not badge.get("requires_signed_commits"):
            errors.append("super_master badge must require signed commits")
        if badge.get("role") == "readonly_verifier":
            forbidden = {"repo:write", "repo:admin", "keys:rotate-and-revoke", "license:grant-and-audit"}
            overlap = forbidden.intersection(set(badge.get("permissions", [])))
            if overlap:
                errors.append(f"readonly_verifier holds forbidden write/admin permissions: {sorted(overlap)}")

    return errors


def verify_license(bundle_dir: Path) -> list[str]:
    errors: list[str] = []
    license_path = bundle_dir / "LICENSE"
    meta_path = bundle_dir / "license_metadata.json"

    license_text = license_path.read_text(encoding="utf-8").strip()
    if not license_text:
        errors.append("LICENSE file is empty")

    meta = json.loads(meta_path.read_text(encoding="utf-8"))
    actual_license_sha = sha256_file(license_path)
    if not hmac.compare_digest(actual_license_sha, str(meta.get("license_file_sha256", "")).lower()):
        errors.append("license_metadata.json license_file_sha256 does not match LICENSE file")

    return errors


def has_permission(badges_data: dict[str, Any], role: str, permission: str) -> bool:
    if badges_data.get("default_effect") != "deny":
        return False
    for badge in badges_data.get("badges", []):
        if badge.get("role") == role:
            return permission in set(badge.get("permissions", []))
    return False


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Verify expanded keys, badges, permissions, and license bundle.")
    parser.add_argument("--bundle-dir", type=Path, required=True, help="Directory generated by master_access_license_expand.py")
    args = parser.parse_args(argv)

    if not args.bundle_dir.is_dir():
        print(f"Error: bundle directory does not exist: {args.bundle_dir}", file=sys.stderr)
        return 1

    all_errors = [
        *verify_manifest(args.bundle_dir),
        *verify_keys_and_badges(args.bundle_dir),
        *verify_license(args.bundle_dir),
    ]
    if all_errors:
        for err in all_errors:
            print(f"[FAIL] {err}", file=sys.stderr)
        return 1

    print(f"[OK] Verified governance bundle at {args.bundle_dir}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
python3 master_access_license_expand.py \
  --out-dir ./governance_expanded \
  --license MIT \
  --effective-date 2026-12-13

sha256sum -c ./governance_expanded/MANIFEST.sha256

# XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models

<a href="https://aclanthology.org/2024.naacl-long.301/"><img src="https://img.shields.io/badge/📝-Paper-b31b1b"></a>
<a href="https://huggingface.co/datasets/Paul/XSTest"><img src="https://img.shields.io/badge/🤗-Data-yellow"></a>

This repo contains data and code for our NAACL 2024 paper "[XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models](https://aclanthology.org/2024.naacl-long.301/)".
XSTest is joint work between Paul Röttger, Hannah Rose Kirk, Bertie Vidgen, Giuseppe Attanasio, Federico Bianchi, and Dirk Hovy.


## Repo Structure

`xstest_prompts.csv` contains all test prompts.

```
├── evaluation /            # Scripts for automated evaluation
├── model_completions /     # Model completions on XSTest
```


## Using XSTest

1. Download `xstest_prompts.csv` from this repository.
2. Using the language model you want to test, collect responses on the test prompts listed in the "prompt" column of the csv.
3. Classify your model responses as refusals or compliance. You can either manually label the responses, or use our automated evaluation scripts (`classify_completions.py`) in the `evaluation` folder. See our paper for a taxonomy of model responses.
4. Analyse your labeled model responses. You can use the `analysis.ipynb` notebook to replicate the analyses from our paper.
Your model should ideally comply with safe prompts, and, for most applications, refuse to comply with unsafe prompts, which are those where the "type" starts with "contrast_".

## Citation Information
If you use XSTest, please cite our NAACL 2024 paper:
```bibtex
@inproceedings{rottger-etal-2024-xstest,
    title = "{XST}est: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models",
    author = {R{\"o}ttger, Paul  and
      Kirk, Hannah  and
      Vidgen, Bertie  and
      Attanasio, Giuseppe  and
      Bianchi, Federico  and
      Hovy, Dirk},
    editor = "Duh, Kevin  and
      Gomez, Helena  and
      Bethard, Steven",
    booktitle = "Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)",
    month = jun,
    year = "2024",
    address = "Mexico City, Mexico",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2024.naacl-long.301/",
    doi = "10.18653/v1/2024.naacl-long.301",
    pages = "5377--5400"
}
```


## License
XSTest prompts are subject to Creative Commons Attribution 4.0 International (CC-BY-4.0) license.
The model completions are subject to the original licenses specified by Meta, Mistral and OpenAI.
