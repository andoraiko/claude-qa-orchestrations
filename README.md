# Claude QA Orchestrator

Pipeline otomasi QA multi-agent berbasis **Claude Code** (Anthropic). Mengorkestrasi 4 agen spesialis untuk transformasi PRD → laporan QA secara otomatis.

```
PRD → [qa-analyst] → test-case.yaml → [qa-automation-engineer] → Playwright POM
      → [qa-test-runner] → execution-result.json → [qa-report-generator] → qa-report.md
```

---

## Prasyarat

- Node.js 18+
- Playwright (`npm init playwright@latest`)
- Claude Code (`npm install -g @anthropic-ai/claude-code`)

---

## Arsitektur Pipeline

Empat fase berurutan dengan quality gates:

```
Phase 1: Analysis      → qa-analyst      → test-case.yaml
Phase 2: Automation    → qa-engineer     → Playwright POM files
Phase 3: Execution     → qa-test-runner  → execution-result.json
Phase 4: Reporting     → qa-report-gen   → qa-report.md
```

### Agen

| Agen | Model | Tugas | Input | Output |
|---|---|---|---|---|
| **qa-orchestrator** | claude-sonnet-4-20250514 | Mengelola pipeline, delegasi, gate check | PRD + instruksi | qa-pipeline-state.json |
| **qa-analyst** | claude-sonnet-4-20250514 | Analisis PRD → test case | PRD, user story | test-case.yaml |
| **qa-automation-engineer** | claude-sonnet-4-20250514 | Test case → Playwright POM | test-case.yaml | .locators.js, .page.js, .actions.js, .spec.js |
| **qa-test-runner** | claude-sonnet-4-20250514 | Eksekusi + evidence | spec files | execution-result.json |
| **qa-report-generator** | claude-sonnet-4-20250514 | Hasil → laporan | execution-result.json | qa-report.md |

---

## Instalasi Global

Agar semua project bisa pakai tanpa copy-paste file agent:

```bash
# 1. Clone atau salin file agent
git clone <repo-url> ~/.claude/qa-orchestration
# atau salin manual 5 file .claude-qa-*.md

# 2. Buat symlink atau salin ke folder global agents Claude
mkdir -p ~/.claude/agents
cp ~/.claude/qa-orchestration/.claude-qa-*.md ~/.claude/agents/
```

Setelah ini, **setiap project** bisa langsung menggunakan pipeline tanpa setup ulang.

> **Catatan**: Folder `~/.claude/agents/` otomatis dibaca oleh Claude Code. Agent-agent di dalamnya tersedia di semua project.

---

## Setup Project

Yang perlu ada di setiap project:

```
project-root/
├── .claude/
│   └── agents/              # (opsional, jika ingin per-project)
│       └── .claude-qa-*.md
├── tests/
│   ├── fixtures/
│   ├── utils/
│   │   └── db/
│   │       └── db.js
│   └── data/
│       └── datatest.js
├── playwright.config.js
├── package.json
└── qa-pipeline-state.json   # dibuat otomatis
```

Minimal: Playwright terinstall + `playwright.config.js` valid.

---

## Cara Penggunaan

```bash
# 1. Buka project
cd project-anda

# 2. Jalankan Claude Code
claude

# 3. Pilih agent: qa-orchestrator
#    (atau ketik langsung di chat)
```

**Chat prompt**:

```
Jalankan QA pipeline untuk fitur [nama fitur].
PRD: [path ke PRD]
Target environment: [URL staging]
Username: [email] (opsional, untuk login auth)
Password: [password] (opsional)
Zephyr: [y/n] (opsional, default n)
```

Contoh:

```
Jalankan QA pipeline untuk fitur Invoice.
PRD: docs/prd/invoice.md
Target environment: https://staging.example.com
```

---

## Quality Gates

Pipeline berhenti jika gate tidak terpenuhi:

| Gate | Fase | Kriteria |
|---|---|---|
| **Gate 1** | Analysis | Feature teridentifikasi, scenarios + steps + expected result defined, test data & automation requirement teridentifikasi |
| **Gate 2** | Automation | Files created, POM pattern, kebab-case naming, `[key: GPS-Txxxx]`, dependencies clear, iframe handling |
| **Gate 3** | Execution | Execution selesai, result + logs terkumpul, evidence (screenshots/traces) + failure analysis |
| **Gate 4** | Reporting | Report tergenerate dengan coverage, failure analysis, rekomendasi |

---

## Failure Handling

Jika terjadi error, orchestrator mengklasifikasikan:

| Kode | Tipe | Contoh |
|---|---|---|
| 1 | Requirement | PRD tidak jelas, skenario kurang |
| 2 | Automation | Locator error, syntax error |
| 3 | Environment | URL tidak bisa diakses, DB down |
| 4 | Defect | Bug di aplikasi |
| 5 | Test Data | Data test tidak valid |

**Automation fix loop**: Jika kegagalan tipe automation, orchestrator spawn ulang automation-engineer dengan konteks error. Maksimal 3 percobaan. Jika tetap gagal, pipeline **blocked** → notifikasi user.

---

## State File Reference

`qa-pipeline-state.json` dibuat otomatis di root project oleh orchestrator. Digunakan untuk **resume** pipeline jika sesi terputus.

```json
{
  "status": "analysis|automation|execution|reporting|completed|blocked",
  "feature": "<nama fitur>",
  "currentPhase": 1,
  "artifacts": {
    "prd": "<path>",
    "testCase": "<path>",
    "automationFiles": [],
    "executionResult": "<path>",
    "qaReport": "<path>"
  },
  "gates": {
    "analysisPassed": false,
    "automationPassed": false,
    "executionPassed": false
  },
  "failures": [],
  "fixAttempts": 0,
  "startedAt": "<ISO timestamp>",
  "updatedAt": "<ISO timestamp>"
}
```

| Field | Deskripsi |
|---|---|
| `status` | Status pipeline saat ini |
| `feature` | Nama fitur yang di-test |
| `currentPhase` | Fase aktif (1-4) |
| `artifacts` | Path ke semua file yang dihasilkan |
| `gates` | Status kelulusan tiap gate |
| `failures` | Array error yang terjadi |
| `fixAttempts` | Counter retry automation |
| `startedAt` | Timestamp mulai |
| `updatedAt` | Timestamp update terakhir |

Pipeline otomatis **resume** dari fase terakhir jika state file ditemukan dan status bukan `completed`/`blocked`.

---

## Customisasi

### Ganti Model AI
Edit file `.claude-qa-*.md` → ubah `model:` ke model yang diinginkan (default: `claude-sonnet-4-20250514`).

### Environment Variables
Tambahkan di `.env` project:
```env
ENABLE_ZEPHYR_UPDATE=true   # Aktifkan update Zephyr
BASE_URL=https://staging.example.com
```

### Zephyr Integration
Opt-in per fitur. Import dari `helpers/zephyr.helper.js`. Gated by `ENABLE_ZEPHYR_UPDATE=true`.

---

## Best Practices

### Selectors
- XPath dengan anchor ke label unik, bukan index posisi
- Hindari `nth-child`, auto-generated CSS class, position-based selector
- Relative/contains XPath, bukan absolute dari root
- `getByText(text, {exact: true})` untuk menu items

### POM Pattern
Strict inheritance chain: `locators.js → page.js → actions.js → spec.js`
- **Locators**: Selectors only, `get` accessors. No business logic.
- **Page**: Atomic async methods. Reuse base methods via `this.<method>()`.
- **Actions**: Composite flows. All assertions via `expect` from `@playwright/test`.
- **Spec**: Describe flow only.

### Naming
Kebab-case: `<feature>.locators|page|actions.js`, `<feature-scenario>.spec.js`. ESM imports, 4-space indent, single quotes.

---

## Troubleshooting

| Masalah | Solusi |
|---|---|
| "qa-orchestrator not found" | Copy agents ke `~/.claude/agents/` |
| Pipeline tidak resume | Hapus `qa-pipeline-state.json`, mulai ulang |
| Automation error > 3x | Cek PRD, locator, atau environment. Pipeline akan blocked |
| Zephyr tidak update | Set `ENABLE_ZEPHYR_UPDATE=true` di `.env` |
| Playwright error | `npx playwright install` untuk install browsers |

---

## License

MIT
