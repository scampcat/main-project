# Main Project

[![Build](https://img.shields.io/badge/build-passing-brightgreen)](#)
[![Security](https://img.shields.io/badge/security-audited-success)](#)
[![License](https://img.shields.io/badge/license-MIT-blue)](#)

Advanced dependency provenance analysis for enterprise CI/CD environments.

<p align="center">
  <a href="https://scampcat.github.io/main-project">
    <img
      src="https://raw.githubusercontent.com/scampcat/main-project/main/docs/dashboard.png"
      width="900"
    />
  </a>
</p>

## Live Interactive Demo

### https://scampcat.github.io/main-project

Analyze repositories directly in-browser with:
- recursive dependency graphing
- SBOM generation
- provenance scoring
- GitHub Actions inspection
- artifact anomaly detection

---

## Quick Example

```bash
npx main-project analyze https://github.com/org/repo
```

---

## Why Main Project?

Most dependency scanners only inspect direct packages.

Main Project expands:
- transitive dependencies
- workflow execution chains
- package provenance
- registry trust relationships
- CI artifact integrity

Designed for DevSecOps teams operating at scale.
