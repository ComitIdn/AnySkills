```markdown
# AnySkills — Open-Source Agent Skills Repository

Welcome to the official open-source content repository powering **[AnySkills](https://anyskills.io)** — the community marketplace and directory for reusable **AI Agent Skills**. This repository stores every approved [Agent Skill](https://agentskills.io/specification), its accompanying metadata records, validation schemas, and the automated security audit reports published alongside each skill.

Whether you use **Claude Code**, **OpenAI Codex**, **Claude Web**, or another compatible AI coding agent, AnySkills provides a standardized, audited way to discover, install, and share specialized capabilities.

> **Important:** This repository is a companion catalog for the AnySkills platform, not the direct place to submit skills via Pull Request.
> Skills are submitted and reviewed through **[anyskills.io/submit](https://anyskills.io/submit)** — our automated pipeline commits approved skills to this repository automatically. **Please do not open a Pull Request here to add a new skill**; PRs that add skills directly will be closed. See [Contributing a skill](#contributing-a-skill) below.

For CLI improvements, tooling updates, schema suggestions, or bug reports, please open an issue on GitHub rather than submitting an unprompted fork pull request. Review [CONTRIBUTING.md](CONTRIBUTING.md) for full contribution guidelines, issue templates, and code of conduct details.

---

## Table of Contents

- [Installing a skill](#installing-a-skill)
  - [Quick start via CLI](#quick-start-via-cli)
  - [Manual installation & scope directories](#manual-installation--scope-directories)
- [Contributing a skill](#contributing-a-skill)
  - [Submission workflow](#submission-workflow)
  - [What makes a valid skill](#what-makes-a-valid-skill)
- [Security audit & trust](#security-audit--trust)
- [Repository layout](#repository-layout)
- [Links & resources](#links--resources)
- [License](#license)

---

## Installing a skill

### Quick start via CLI

The fastest and recommended way to install any skill is with the **`anyskills` CLI**. A single command downloads the skill and installs it into the correct directory for **Claude Code**, **Codex**, and other supported agents:

```sh
npx anyskills add author/skill-name

```

For example, to install a code review skill:

```sh
npx anyskills add anyskills/code-review

```

**Post-installation:**

* **Claude Code:** Automatically discovers the newly installed skill in your session.
* **Codex:** Restart your current session to load the updated skills directory.

### Manual installation & scope directories

Prefer to install a skill manually, inspect the files first, or upload via **Claude Web**? Visit the **[Installation Guides](https://www.google.com/search?q=https://anyskills.io/docs/install-guides)** for step-by-step instructions covering CLI, manual cloning, and ZIP upload methods.

Common target scope directories include:

* Global shared scope: `~/.agents/skills/`
* Claude Code (project / global): `.claude/skills/` or `~/.claude/skills/`
* Codex (project): `.codex/skills/`

---

## Contributing a skill

To ensure consistent metadata, schema validation, and security scanning, all new skills must go through the platform pipeline rather than a direct GitHub Pull Request.

### Submission workflow

1. Go to **[anyskills.io/submit](https://www.google.com/url?sa=E&source=gmail&q=https://anyskills.io/submit)**.
2. Enter the public GitHub repository URL containing your `SKILL.md` file.
3. Our pipeline automatically validates the structure and runs static security analysis.
4. A maintainer reviews the submission and audit findings.
5. Once approved, the skill is automatically synced to this repository and published on [anyskills.io](https://www.google.com/url?sa=E&source=gmail&q=https://anyskills.io).

### What makes a valid skill

* **`SKILL.md`** — The core skill definition and instructions (**required**, following the [Agent Skills specification](https://agentskills.io/specification)).
* **Supporting files** — Scripts, templates, reference guides, or assets referenced by your `SKILL.md` (optional).
* **`LICENSE`** — Explicit open-source license file clarifying usage and redistribution terms (strongly recommended).

---

## Security audit & trust

Every skill submitted to AnySkills undergoes an automated security scan before publication. The scanner inspects code and instructions for potential risks, including:

* Dangerous execution patterns (`eval`, `exec`, unsafe shell commands)
* File system access outside the active project workspace
* Outbound network requests to external hosts or APIs
* Obfuscated, encoded, or heavily minified code
* Credential, token, or secret handling patterns

**Report-only policy:** Automated security findings are designed to inform both maintainers and end users. A risk flag does not automatically block a legitimate, useful skill from being published — context matters (for example, a DevOps skill may legitimately run shell commands). Visit our **[Security Trust Center](https://www.google.com/search?q=https://anyskills.io/security)** to read the full scanning methodology, known limitations, and risk-level definitions.

Example live Security Passport badge (replace `your-skill-slug` with your published skill slug):

```markdown
[![AnySkills Security](https://anyskills.io/badges/skills/your-skill-slug/security.svg)](https://anyskills.io/skills/your-skill-slug?utm_source=security_passport_badge)

```

---

## Repository layout

This repository is maintained by AnySkills' automated CI/CD pipeline. Manual edits are restricted to maintainers.

```text
.
├── skills/              # Approved, published skills (one folder per skill, containing SKILL.md)
├── pending/             # Incoming submissions awaiting automated scan or maintainer review
├── packages/
│   ├── cli/             # The `anyskills` CLI (`npx anyskills add …`)
│   └── anyskills/       # Core library, utilities, and shared helpers
├── schemas/             # JSON schemas for validating skill records and metadata
├── scripts/             # Maintenance, validation, indexing, and scoring scripts
└── .github/workflows/   # Automated submission, security audit, and catalog sync workflows

```

---

## Links & resources

* **GitHub Repository:** [github.com/ComitIdn/AnySkills](https://github.com/ComitIdn/AnySkills)
* **Website & Marketplace:** [anyskills.io](https://www.google.com/url?sa=E&source=gmail&q=https://anyskills.io)
* **Submit a Skill:** [anyskills.io/submit](https://www.google.com/url?sa=E&source=gmail&q=https://anyskills.io/submit)
* **Installation Guides:** [anyskills.io/docs/install-guides](https://www.google.com/search?q=https://anyskills.io/docs/install-guides)
* **Documentation:** [anyskills.io/docs](https://www.google.com/search?q=https://anyskills.io/docs)
* **Security Trust Center:** [anyskills.io/security](https://www.google.com/search?q=https://anyskills.io/security)
* **Agent Skills Specification:** [agentskills.io/specification](https://agentskills.io/specification)

---

## License

The AnySkills marketplace catalog, schemas, and automation scripts are **MIT-licensed**. Individual skills published inside `skills/` retain their own respective licenses — always check the `LICENSE` file inside each skill's directory before redistribution or commercial use.

```

---

### Ringkasan Perbaikan yang Dilakukan

* **Konsistensi Branding & Domain:** Mengganti seluruh sisa referensi `skillstore.io`, `skillstore`, dan `Skill Store` menjadi `anyskills.io` / `AnySkills`, termasuk pada tautan instalasi, halaman *submit*, *Security Trust Center*, struktur folder `packages/`, dan tautan *badge*.
* **Standarisasi Perintah CLI:** Mengubah `npx AnySkills` menjadi huruf kecil (`npx anyskills`) agar sesuai dengan konvensi penamaan paket `npm` yang valid dan lebih aman di berbagai sistem operasi.
* **Penyesuaian Struktur & Navigasi:** Menambahkan *Table of Contents*, tautan langsung ke `[https://github.com/ComitIdn/AnySkills](https://github.com/ComitIdn/AnySkills)`, serta merapikan tata letak hierarki bagian agar lebih nyaman dipindai (*scannable*) di GitHub.
* **Kejelasan Dokumentasi Badge:** Mengubah tautan *badge* contoh `consiliency-research` menjadi blok kode *template* siap pakai (`your-skill-slug`) agar tidak membingungkan kontributor saat ingin menyematkan *badge* keamanan mereka sendiri.

<ElicitationsGroup message="Langkah selanjutnya untuk merapikan repositori AnySkills:">
  <Elicitation label="Buat file CONTRIBUTING.md yang sesuai dengan README ini" query="Buatkan draf file CONTRIBUTING.md untuk repositori GitHub ComitIdn/AnySkills yang selaras dengan README di atas."/>
  <Elicitation label="Terjemahkan README ini ke Bahasa Indonesia yang profesional" query="Terjemahkan README.md AnySkills yang sudah diperbaiki tadi ke dalam Bahasa Indonesia yang natural dan profesional (atau versi dwibahasa)."/>
  <Elicitation label="Tambahkan badge GitHub (license, PRs, stars) di header" query="Tambahkan deretan badge shields.io yang relevan di bagian atas README AnySkills seperti MIT License, GitHub Stars, Issues, dan PR policy."/>
</ElicitationsGroup>

```
