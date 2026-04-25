# DQ-Audit-Website

[![Status](https://img.shields.io/badge/Status-Ideated%20%C2%B7%20Absorbed-94A3B8?style=for-the-badge)]()
[![Now lives in](https://img.shields.io/badge/Now%20lives%20in-MDM%20Lab%20Workbenches-0EA5E9?style=for-the-badge)](https://data-alchemist.raja-cloudmdm.workers.dev)

> **Ideated as a standalone Data Quality audit walkthrough — superseded by, and absorbed into, The MDM Lab's DQ Profiler and Compliance Radar workbenches before any code shipped here.**

---

## What this was meant to be

A focused, single-purpose web tool that walked a user through a Data Quality audit — pick the data, run profile checks across the 6 DQ dimensions (completeness, validity, accuracy, consistency, timeliness, uniqueness), produce a scorecard with quick wins and critical issues, hand back a report.

## Why it never shipped here

While the idea was being scoped, the same surface area was being built inside [**The MDM Lab**](https://data-alchemist.raja-cloudmdm.workers.dev) as two complementary workbenches:

- **DQ Profiler** — generates the 6-dimension scorecard with critical issues and quick wins from a one-line prompt or sample dataset.
- **Compliance Radar** — extends DQ findings into regulatory gap assessment across GDPR, HIPAA, PCI-DSS, SOC2, SOX, Basel III.

A standalone DQ-audit site would have duplicated 90% of that work for a worse user experience (no shared identity, no shared workbench history, no cross-tool linking).

## Status

- **No code in this repo.** Repo name was reserved while the idea was in scoping.
- **No further work planned here.** The functionality lives in The MDM Lab.
- Repo is kept public as a marker of the original idea — and as a redirect signal in case anyone lands here looking for it.

## If you came here looking for a DQ audit tool, go to

→ **The MDM Lab → AI DataStudio → DQ Profiler**
[data-alchemist.raja-cloudmdm.workers.dev](https://data-alchemist.raja-cloudmdm.workers.dev)

---

<sub>© Raja Shahnawaz Soni · [github.com/RajaMDM](https://github.com/RajaMDM)</sub>
