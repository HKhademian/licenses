# Proprietary & Source-Available License Templates (`HKhademian/licenses`)

This repository provides **two** proprietary license template suites (each with a 4-file companion kit: `LICENSE`, `TERMS_OF_USE.md`, `CONTRIBUTOR_LICENSE_AGREEMENT.md`, and `CONTRIBUTING.md`):

1. **Personal Use License (`templates/`)** — Proprietary, source-available license for software and hosted products that are **free for individual personal use and internal small-business use**, while reserving **source-code reuse, modification, redistribution, client-facing consulting, third-party service provision, and automated data extraction**.
2. **All Rights Reserved License (`templates/all-rights-reserved/`)** — Strictly proprietary **All Rights Reserved (no license granted)** suite prohibiting all use, execution, copying, editing, sharing, redistribution (including compiled outputs/runtime artifacts), and AI/ML/LLM/RAG/scraping/TDM (with configurable `<TDM_LAW_REFERENCE>` opt-out and `<BRAND_MARKS>` trademark reservation), while clarifying that ownership applies strictly to original authored works and not general concepts, public algorithms, or third-party tools.

> **Not Open-Source Software:** Making source code publicly visible under either suite does not grant open-source rights.
> **Scope Across History:** Unless explicitly excluded in writing by the Maintainer, each license covers the current version and all previous revisions, commits, releases, branches, tags, snapshots, and archived copies of the project.
> **Not Legal Advice:** These templates are provided for drafting convenience only and must be reviewed with qualified legal counsel for your product and jurisdiction before use.

---

## Suite Comparison

| Activity | Personal Use License (`templates/`) | All Rights Reserved (`templates/all-rights-reserved/`) |
|---|---|---|
| Individual personal use of hosted product | Permitted free of charge (momentary/revocable) | **Not permitted** without signed agreement |
| Small-business internal use of hosted product | Permitted free of charge (momentary/revocable) | **Not permitted** without signed agreement |
| Source code reuse, copy, edit, mirror, or share | **Prohibited** without signed agreement | **Prohibited** without signed agreement |
| Redistributing source, binaries, or compiled outputs | **Prohibited** without signed agreement | **Prohibited** without signed agreement |
| Commercial / client work / hosting for others | **Prohibited** without signed agreement | **Prohibited** without signed agreement |
| AI/ML/LLM/RAG training, scraping, or TDM | **Prohibited** (TDM opt-out) | **Prohibited** (TDM opt-out) |
| General ideas, public algorithms & 3rd-party deps | Excluded (3rd-party terms apply) | Explicitly excluded (original works only) |

---

## Repository Structure

| Path | Purpose |
|---|---|
| [`templates/`](templates/) | **Suite 1 — Personal Use License (`PUL`)**: `LICENSE`, `TERMS_OF_USE.md`, `CONTRIBUTOR_LICENSE_AGREEMENT.md`, `CONTRIBUTING.md`. |
| [`templates/all-rights-reserved/`](templates/all-rights-reserved/) | **Suite 2 — All Rights Reserved License (`ARR`)**: `LICENSE`, `TERMS_OF_USE.md`, `CONTRIBUTOR_LICENSE_AGREEMENT.md`, `CONTRIBUTING.md`. |
| [`LICENSE`](LICENSE) | Template distribution terms governing copying, placeholder completion, and renamed derivatives of this repository. |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history and Semantic Versioning policy (`MAJOR.MINOR.PATCH`) for the template suites. |

---

## Quick Start (Adopting in a Project)

1. **Copy your chosen suite** (`templates/` for Personal Use License, or `templates/all-rights-reserved/` for All Rights Reserved) into your repository root so relative links between `LICENSE`, `TERMS_OF_USE.md`, `CONTRIBUTOR_LICENSE_AGREEMENT.md`, and `CONTRIBUTING.md` resolve directly.
2. **Replace all placeholders** listed below across every copied file (`<BRAND_MARKS>` applies to `all-rights-reserved/LICENSE`).
3. **Adapt jurisdiction-specific clauses** with legal counsel:
   - In `TERMS_OF_USE.md`, update the mandatory-law example under *No responsibility or liability* to match your governing law.
   - In `CONTRIBUTOR_LICENSE_AGREEMENT.md`, review *Copyright and authorship* (written for civil-law jurisdictions where copyright itself cannot be transferred and exclusive usage rights are granted instead; adapt if using a common-law copyright assignment).
4. **Add a visible link** from your README and hosted product UI/footer to `LICENSE` and `TERMS_OF_USE.md`.
5. **Keep or remove the informational footer:** `templates/LICENSE` and `templates/TERMS_OF_USE.md` include a non-governing provenance footer pinned to a template version (for example, `v1.0.1`). Keeping it helps others discover the canonical license, while your local copy remains the sole governing text; remove both the footer and the "Personal Use License" name if you modify substantive terms.
6. **Verify no `<...>` placeholders remain** before publishing.

### Placeholder Reference

| Placeholder | Meaning | Example |
|---|---|---|
| `<PROJECT_NAME>` | Public name of your software or product | `Acme Planner` |
| `<YEAR>` | Copyright year or year range | `2026` |
| `<COPYRIGHT_HOLDER>` | Legal name of the copyright owner | `Jane Doe` |
| `<MAINTAINER>` | Name of the maintainer or maintaining entity | `Jane Doe` |
| `<HOSTED_PRODUCT>` | Description of the hosted or official product covered by Section 1 | `the hosted Acme Planner web application` |
| `<INTERNAL_USE_SCOPE>` | Allowed internal business activities for freelancers/small businesses | `planning, analysis, and operations` |
| `<TOOL_PURPOSE_DESCRIPTION>` | Plain-language summary of what the tool is for (non-advisory disclaimer) | `general-purpose planning and informational tool` |
| `<CONTACT_TARGET>` | Repository URL, contact page, or email for licensing inquiries | `the project repository` |
| `<BRAND_MARKS>` | Project names, logos, and marks reserved under `all-rights-reserved/LICENSE` | `the names "Acme" and "Acme Planner"` |
| `<TDM_LAW_REFERENCE>` | Applicable statutory text-and-data-mining opt-out law reference in `all-rights-reserved/` | `applicable statutory text and data mining opt-out laws` |
| `<MANDATORY_LAW_REFERENCE>` | Optional reference to mandatory local statutory limits in `TERMS_OF_USE.md` | `applicable mandatory consumer and liability statutes` |
| `<COPYRIGHT_LAW_CLAUSE>` | Applicable copyright-transferability / exclusive-usage-rights clause in the CLA | Statutory reference or common-law assignment clause |

---

## Third-Party Dependencies

The Personal Use License governs your project's own materials, integrations, modifications, and combined product—not standalone third-party libraries:

- Third-party dependencies remain under their own licenses and notice requirements (for example, documented in a `THIRD_PARTY_NOTICES` file when bundled or distributed).
- Prefer permissive dependencies (`MIT`, `BSD`, `ISC`, `Apache-2.0`). Avoid strong copyleft dependencies (`GPL`, `AGPL`) in distributed or combined works unless you hold a separate compatible license, as their reciprocity obligations conflict with proprietary source restrictions.

---

## Versioning

Each release of the Personal Use License template suite is tagged with a Semantic Version (`vMAJOR.MINOR.PATCH`, starting at `v1.0.0`) and recorded in [`CHANGELOG.md`](CHANGELOG.md):

- **MAJOR** (`2.0.0`): Substantive changes to permissions, restrictions, obligations, or disclaimers.
- **MINOR** (`1.1.0`): New templates, non-breaking clarifications, or added placeholders.
- **PATCH** (`1.0.1`): Editorial or documentation fixes without changing legal meaning.

Adopter copies reference a pinned release tag purely as **informational provenance**—future updates to this repository never retroactively alter an adopting project's local `LICENSE` or `TERMS_OF_USE.md`.

---

## Reusing These Templates

You may copy, fill in the placeholders in, and use these templates free of charge for your own projects under [`LICENSE`](LICENSE). If you alter the substantive legal terms beyond completing placeholders and jurisdiction references, you must publish your modified version under a different name rather than "Personal Use License."
