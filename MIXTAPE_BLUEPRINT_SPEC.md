# MixTape (`beta-mixtape`) — Architectural Blueprint, Data Specification & Lessons Learned

> **Document Purpose:** Authoritative technical blueprint of `beta-mixtape` prepared to guide the ground-up rebuild of **mixtape** (Open Science FAIR Workflow Builder, Schema Mapper & Track Library) and downstream domain instances such as **NOAA Fisheries PAM**.

---

## 1. Core Vision & Architectural Principles

**MixTape** is a static-first, open-source web application and reusable **GitHub Template** grounded in **FAIR principles** (*Findable, Accessible, Interoperable, Reproducible*). Just like a classic mixtape, researchers browse standardized scientific building blocks ("tracks"), wire them into visual pipelines, map dataset variables to versioned schemas, run preliminary audits and read-only dry-runs, and export reproducible documentation and code scaffolds.

### Non-Negotiable Architectural Pillars
1. **Strict Separation of Engine vs. Domain Configuration:**
   - Zero domain strings, categories, schemas, or repository URLs are hardcoded in `/src` UI components.
   - Domain identity, categories, branding colors, GitHub issue targets, feature toggles, and reference resources live strictly in declarative JSON files (`mixtape.config.json`, `/profiles/*`, `/catalog/*`, `/schemas/*`, `/workflows/*`, `/review-rules/*`).
2. **100% Static-First & Zero-Secret Deployment:**
   - Built with **React 18 + TypeScript + Vite + Tailwind CSS**, `@xyflow/react` (v12), `dagre`, and `zustand`.
   - Deploys directly to **GitHub Pages** (`base: './'` for repo-rename resilience) with **zero backend database**, **zero embedded third-party LLM/AI API keys**, and **zero hardcoded cloud project IDs or credentials**.
3. **Template Sandbox Protection (`templateSandboxMode`):**
   - Upstream template deployments ship with `"templateSandboxMode": true`, allowing visitors to test-drive 100% of local features, profiles, dry-runs, and file downloads while locking outbound GitHub Issue/Wishlist/Discussion creation until an adopter clicks **"Use this template"** and configures their own repository in `mixtape.config.json`.
4. **Never Block Scientific Exploration:**
   - Schema mismatches, version drift, deferred QAQC modules, and FAIR completeness gaps surface clear visual diagnostics (**Red** dashed wires, hover tooltips, health deductions) while **never** blocking a researcher from wiring components, saving workspaces, or submitting drafts.

---

## 2. Repository & Directory Structure

```text
beta-mixtape/
├── mixtape.config.json                  # Root configuration (defaults to Starter Template + Sandbox Mode)
├── .env.example                         # Documents zero-secret policy (no keys/tokens ever stored)
├── .github/
│   ├── workflows/deploy.yml             # CI: npm ci -> security audit -> build -> deploy-pages@v4
│   └── ISSUE_TEMPLATE/                  # Pre-structured templates for Component, Workflow, & Wishlist
├── profiles/                            # Self-contained selectable domain packs ("Albums")
│   ├── template-starter/                # Default "Ready-to-Build" minimal profile
│   │   ├── catalog/*.json
│   │   ├── workflows/*.json
│   │   └── sample-manifests.json        # Profile-scoped local dry-run test manifests
│   ├── edna-demo/                       # Interactive non-acoustic demo (Marine eDNA & OBIS)
│   │   ├── config.json
│   │   ├── catalog/*.json
│   │   ├── workflows/*.json
│   │   └── sample-manifests.json
│   └── noaa-pam/                        # Full NOAA Fisheries PAM domain pack
│       ├── config.json
│       └── sample-manifests.json
├── catalog/*.json                       # Individual component specs (auto-discovered via import.meta.glob)
├── schemas/*.json                       # Versioned database/dataset schemas (schema_ref + schema_version)
├── workflows/*.json                     # Shared Community Mixes with node coordinates & port edges
├── review-rules/
│   └── default-rules.json               # Declarative browser-executed FAIR & hygiene scoring rules
├── scripts/
│   └── security-audit.mjs               # Pre-build gate scanning for secrets, schema_version, & GET-only cloud guards
└── src/
    ├── types/mixtape.ts                 # Canonical TypeScript interfaces across engine & JSON models
    ├── domain/loader.ts                 # Vite glob discovery, profile resolver (?profile=), CSS theme injector
    ├── store/useMixStore.ts             # Zustand store synchronizing all 3 panes, tabs, & saved workspaces
    ├── engine/
    │   ├── compatibility.ts             # Port-level I/O validation & preliminary auto-wiring engine
    │   ├── layout.ts                    # Dagre LR auto-layout & deterministic topological sort
    │   ├── cloudDryRun.ts               # Local manifest & ephemeral read-only GCP OAuth dry-run guard
    │   ├── exporters.ts                 # JSON, Markdown (Mermaid), Marimo (.py), & Print PDF generators
    │   └── githubSubmits.ts             # Pre-filled GitHub Issue & Discussions URL + JSON bundlers
    ├── review-engine/
    │   ├── types.ts                     # Pluggable ReviewScorerPlugin & report contracts
    │   ├── secretScanner.ts             # Client-side credential/key regex hygiene scanner
    │   ├── componentReviewer.ts         # Evaluates components against default-rules.json + custom plugins
    │   └── workflowReviewer.ts          # Evaluates branch QAQC, red wires, orphans, drift, & recommendations
    └── components/
        ├── common/                      # Status/FAIR pills, fallback SVG category badges, Markdown, ⓘ InfoToggle
        ├── layout/TopHeader.tsx         # Brand home trigger, Schema switcher, Profiles & Config, Review, Export
        ├── catalog/LeftCatalogPanel.tsx # Panel 1: Category tree, Customizer, Mixes, Add New, Wishlist
        ├── studio/                      # Panel 2: Center Studio multi-tab container & 6 specialized views
        │   ├── CenterStudioPanel.tsx
        │   ├── WelcomeHomeView.tsx      # Default calm landing screen, collapsible guides, rotating Tips
        │   ├── CatalogGridView.tsx      # Search/filter bar + Component summary card grid
        │   ├── ComponentDetailView.tsx  # Full spec, formatted README, I/O contracts, optional Ratings
        │   ├── WorkflowCanvasView.tsx   # @xyflow/react interactive node-and-wire patchbay
        │   ├── SchemaMapperView.tsx     # Schema Registry, ⓘ ERD context, visual dataset field mapper
        │   ├── ReviewAndDryRunView.tsx  # Audit scorecard, 1-click QAQC fixes, Local/GCP read-only dry-run
        │   └── SubmissionStudioView.tsx # Guided Component/Mix/Wishlist forms + drag-and-drop JSON import
        ├── mix/RightMixPanel.tsx        # Panel 3: Persistent sequencer, empty-state Recent Mix shortcut, QAQC toast
        └── modals/                      # ConfigWorkspaceModal, QaqcPickerModal, ExportBundleModal, QuickTourModal
```

---

## 3. Exact Standardized JSON Data Structures

Every primary model (`CatalogComponent`, `SchemaDefinition`, `WorkflowDefinition`, `SavedSchemaMap`) **MUST** explicitly record `"schema_ref"` and `"schema_version"` so historical workflows validate accurately against the exact schema version they were authored with.

### 3.1 Domain Configuration (`mixtape.config.json` & `/profiles/*/config.json`)

```json
{
  "templateVersion": "1.1.0",
  "activeProfile": "template-starter",
  "templateSandboxMode": true,
  "branding": {
    "appName": "MixTape",
    "domainTitle": "Open Science Workflow Template",
    "tagline": "Reusable FAIR Workflow Builder, Schema Mapper & Track Library",
    "organization": "Your Research Community",
    "logoIcon": "audio-waveform",
    "panels": {
      "catalog": {
        "title": "Catalog",
        "subtitle": "The Track Library",
        "accentName": "Cool Cerulean",
        "accentRgb": "14 165 233",
        "accentHex": "#0ea5e9"
      },
      "studio": {
        "title": "Canvas",
        "subtitle": "The Studio"
      },
      "mix": {
        "title": "My Mix",
        "subtitle": "Workflow",
        "accentName": "Warm Amber & Teal",
        "accentRgb": "245 158 11",
        "accentHex": "#f59e0b",
        "secondaryHex": "#14b8a6"
      }
    }
  },
  "repository": {
    "owner": "YOUR_GITHUB_ORG_OR_USER",
    "repo": "YOUR_REPO_NAME",
    "branch": "main",
    "issuesUrl": "https://github.com/YOUR_GITHUB_ORG_OR_USER/YOUR_REPO_NAME/issues",
    "discussionsUrl": "https://github.com/YOUR_GITHUB_ORG_OR_USER/YOUR_REPO_NAME/discussions"
  },
  "features": {
    "enableRatingsAndReviews": true,
    "enableCloudDryRun": true,
    "enableWishlist": true,
    "enableLocalCategoryCustomization": true,
    "promptExitReviewOnUnsavedChanges": true
  },
  "defaults": {
    "schemaRef": "open-science-starter",
    "schemaVersion": "1.0.0",
    "reviewRulesPath": "review-rules/default-rules.json"
  },
  "domainResources": [
    {
      "label": "Reference Portal",
      "url": "https://example.org",
      "description": "Optional external documentation or interactive ERD link."
    }
  ],
  "domainNotes": [
    "Optional operational context tucked inside ⓘ info drawers."
  ],
  "categories": [
    {
      "id": "platform-sensor",
      "name": "Platform & Sensor",
      "description": "Hydrophones, calibration curves, HARPs, SoundTraps, gliders, and buoys.",
      "icon": "radio",
      "order": 1,
      "visible": true
    }
  ],
  "wishlistSeedItems": [
    {
      "id": "wish-example-1",
      "title": "Requested community component or workflow",
      "request_type": "component",
      "suggested_category": "Pre-Processing",
      "submitted_by": "Research Group",
      "created_at": "2026-12-01",
      "upvotes": 5,
      "comments": "Open-ended scientific use case and notes.",
      "github_issue_label": "wishlist"
    }
  ]
}
```

### 3.2 Catalog Component (`/catalog/<component-id>.json`)
- **Supported `status` values:** `"tested"` | `"pilot"` | `"draft"` | `"retired"` | `"unknown"`
- **Port Handle Naming Convention:** Inputs wire to `"in:<port.name>"`, outputs wire from `"out:<port.name>"`.

```json
{
  "id": "pam-calibrated-spl-v1",
  "short_name": "Calibrated SPL",
  "long_name": "Calibrated Sound Pressure Level Calculation",
  "version": "1.0.0",
  "category": "Process Raw Audio Data",
  "status": "tested",
  "description": "Computes calibrated broadband, third-octave, and hybrid millidecade sound pressure levels (dB re 1 uPa) from raw or lossless hydrophone audio.",
  "keywords": ["SPL", "calibration", "passive acoustics", "dB re 1 uPa", "MANTA"],
  "citations": ["https://doi.org/10.3389/fmars.2021.750565"],
  "schema_ref": "noaa-pam-schema",
  "schema_version": "1.0.0",
  "inputs": [
    {
      "name": "raw_acoustic_files",
      "schema_path": "deployment.audio.raw_wav",
      "data_type": "audio/wav",
      "required": true,
      "description": "Uncompressed calibrated WAV/XWAV or lossless XFLAC recordings"
    },
    {
      "name": "calibration_curve",
      "schema_path": "instrument.hydrophone.sensitivity_curve",
      "data_type": "application/json",
      "required": true,
      "description": "Frequency-dependent hydrophone sensitivity curve"
    }
  ],
  "outputs": [
    {
      "name": "spl_timeseries",
      "schema_path": "products.acoustic.spl_netcdf",
      "data_type": "application/x-netcdf",
      "required": true,
      "description": "Time-stamped calibrated SPL metrics in NetCDF4"
    }
  ],
  "linked_qaqc": ["qaqc-clipping-check-v1", "qaqc-clock-drift-v1"],
  "metadata": {
    "submitted_by": "NOAA PAM Soundscape Working Group",
    "reviewed_by": "NOAA PAM Moderator",
    "related_issues": ["#12"],
    "readme_markdown": "### Methodology Overview\nMarkdown documentation rendered safely in the Inspector...",
    "settings_files": ["default_spl_config.yaml"],
    "links": [{ "label": "Repository", "url": "https://github.com/..." }],
    "image_url": null
  }
}
```

### 3.3 Database / Dataset Schema (`/schemas/<schema-id>.json`)

```json
{
  "id": "noaa-pam-schema",
  "schema_ref": "noaa-pam-schema",
  "schema_version": "1.0.0",
  "name": "NOAA PAM & NMFS Cloud Annotation Database Schema",
  "organization": "NOAA Fisheries — Passive Acoustic Monitoring National Program",
  "description": "Unified schema connecting deployments, sensor calibration, GCS containers, and NMFS Annotation DB v6.",
  "documentation_url": "https://anndb-frontend-app-948464146942.us-east4.run.app/",
  "namespaces": [
    { "name": "makara", "description": "Authoritative deployment, recording_uri, sound_sources, and call_types." },
    { "name": "core", "description": "Immutable GCS acoustic_files, audio_segments (tstzrange), recording_channels, effort/bins, annotations, sharing_scopes." },
    { "name": "reconcile", "description": "Discovery state, worker_runs, and asynchronous integrity findings." }
  ],
  "fields": [
    {
      "path": "deployment.audio.raw_wav",
      "namespace": "deployment",
      "table": "raw_audio_stream",
      "column": "raw_wav",
      "data_type": "audio/wav",
      "sql_type": "text (gs:// URI or local path)",
      "required": true,
      "description": "Calibrated WAV/XWAV or lossless XFLAC recordings.",
      "compatible_types": ["audio/wav", "audio/x-wav", "audio/flac", "audio/x-flac"],
      "expected_file_extensions": [".wav", ".flac", ".x.wav", ".x.flac"]
    }
  ]
}
```
> **Strict Purity Rule for the Rebuild:** MIME equivalence (`compatible_types`) and dry-run file-extension matching (`expected_file_extensions`) MUST be read strictly from the active Schema JSON—never from domain-specific shortcuts hardcoded inside `/src/engine/`.

### 3.4 Profile-Scoped Dry-Run Sample Manifest (`/profiles/*/sample-manifests.json`)
Keeping sample dry-run datasets inside each profile folder (rather than inside `/src/engine/cloudDryRun.ts`) ensures genomics, oceanography, and acoustics users only see test manifests belonging to their active domain:
```json
[
  {
    "id": "sample-complete-manifest",
    "name": "Sample 1: Complete Calibrated Deployment Manifest",
    "description": "Reference manifest satisfying all required upstream workflow inputs.",
    "schema_ref": "noaa-pam-schema",
    "schema_version": "1.0.0",
    "availablePaths": [
      "instrument.hydrophone.sensitivity_curve",
      "deployment.audio.raw_wav"
    ],
    "availableFiles": [
      { "uri": "calibrations/sensor_tf.json", "mimeType": "application/json", "sizeBytes": 18420 },
      { "uri": "deployments/station_001.x.flac", "mimeType": "audio/x-flac", "sizeBytes": 982451200 }
    ],
    "availableColumns": [
      "makara.recordings.recording_uri",
      "core.audio_segments.tstzrange"
    ]
  }
]
```

### 3.5 Workflow / Mix Definition (`/workflows/<workflow-id>.json`)

```json
{
  "id": "noaa-harp-soundscape-ncei-mix-v1",
  "name": "NOAA HARP Calibrated Soundscape & NCEI Archive Pipeline",
  "version": "1.0.0",
  "description": "End-to-end seafloor HARP workflow with parallel QAQC + SPL + LTSA fan-out.",
  "author": "NOAA PAM Soundscape Working Group",
  "created_at": "2026-11-15T18:00:00Z",
  "updated_at": "2026-12-01T12:00:00Z",
  "schema_ref": "noaa-pam-schema",
  "schema_version": "1.0.0",
  "tags": ["HARP", "SPL", "x.flac", "NCEI"],
  "nodes": [
    {
      "node_id": "n-sensor-1",
      "component_id": "platform-harp-hydrophone-v1",
      "position": { "x": 60, "y": 180 },
      "label_override": "Optional custom step title",
      "notes": "Optional step annotations"
    }
  ],
  "edges": [
    {
      "id": "e-1",
      "source": "n-sensor-1",
      "sourceHandle": "out:platform_spec",
      "target": "n-mission-2",
      "targetHandle": "in:platform_spec",
      "manual_override": false
    }
  ],
  "schema_mappings": [
    {
      "schema_path": "instrument.hydrophone.sensitivity_curve",
      "dataset_variable": "gs://noaa-pam-public-sample/calibrations/HARP_TF_894.json",
      "notes": "Full-band transfer function"
    }
  ]
}
```

### 3.6 Portable All-in-One Workspace Bundle (`mixtape-workspace-bundle.json`)
Allows saving/restoring a complete working environment (local `localStorage` snapshot OR downloadable `.json`):
```json
{
  "bundleType": "mixtape-workspace-bundle",
  "version": "1.1.0",
  "savedAt": "2026-12-18T15:00:00Z",
  "activeProfileId": "noaa-pam",
  "config": { "...": "MixtapeConfig" },
  "categories": [ "...CategoryConfig[]" ],
  "activeSchemaRef": "noaa-pam-schema",
  "activeSchemaVersion": "1.0.0",
  "schemas": [ "...SchemaDefinition[]" ],
  "savedSchemaMaps": [ "...SavedSchemaMap[]" ],
  "catalog": [ "...CatalogComponent[]" ],
  "communityWorkflows": [ "...WorkflowDefinition[]" ],
  "ruleset": { "...": "ReviewRuleset" },
  "myMix": { "...": "WorkflowDefinition" },
  "wishlist": [ "...WishlistItem[]" ]
}
```

---

## 4. Three-Pane Layout, Default States & Core User Flows

```mermaid
flowchart LR
  subgraph Left["Panel 1: Catalog (The Track Library)"]
    C1["Components & Local Category Tree"]
    C2["Community Mixes (/workflows)"]
    C3["Add New / JSON Dropzone"]
    C4["Community Wishlist"]
  end

  subgraph Center["Panel 2: Canvas (The Studio)"]
    S0["Studio Home (Quick Tour + Topics + Rotating Tips)"]
    S1["Catalog Grid & Spec Tabs (Cerulean 'Lib')"]
    S2["Workflow Graph Patchbay (Amber 'Mix')"]
    S3["Schema Registry & Field Mapper (Teal 'Map')"]
    S4["Review Audit & Read-Only Cloud Dry-Run"]
  end

  subgraph Right["Panel 3: My Mix (Workflow)"]
    R0["Default Empty State + 'Load Recent' Shortcut"]
    R1["Contextual QAQC Prompt ('Add now or defer?')"]
    R2["Topological Sequencer + Green/Red Port Badges"]
    R3["Save As (Fork) + Multi-Format Export"]
  end

  C1 -->|"Click Card"| S1
  C1 -->|"+ Add to My Mix"| R1
  R1 <-->|"Real-time Zustand Sync"| S2
  S3 -->|"Bridges & Validates"| S2
  R3 -->|"JSON / .md / Marimo .py / PDF"| S4
```

### 4.1 Calm Default Launch Screen
- **Left Panel (`Catalog`)**: Displays the active profile's ordered category tree with track counts and a gear icon (`Customize Categories`) to rename, reorder, add, or hide categories locally and export `mixtape.config.json`.
- **Center Panel (`The Studio`)**: Opens on a single **Studio Home** tab containing:
  1. One-sentence value proposition (*"Just like a mixtape, select existing components from the library to build your own reproducible workflow."*).
  2. **Quick Tour** modal launcher, **Load Last Workspace** button (when a browser snapshot exists), and 1-click Profile switcher pills (*Starter*, *eDNA Demo*, *NOAA PAM*).
  3. **What do you want to do?** — Clean, collapsed topic headers (*Review Track Components*, *Create a MixTape*, *Link or Map Database*, *Audit, Dry-Run & Export*, *Switch Domain Profile*) that reveal numbered steps and a direct action button **only** when clicked.
  4. **Tips & Tricks** — Subtle footer card rotating every 9 seconds (pauses on hover, manual prev/next buttons).
- **Right Panel (`My Mix`)**: Defaults to **"Your Mix is Empty"** (never auto-loads a complex workflow on startup) with a 1-click **`Load Recent: <Workflow Name>`** shortcut if a prior Mix was saved in that profile, or **`Try Sample: <Workflow Name>`** if brand new.
- **Collapsible Side Rails & `ⓘ` Progressive Disclosure**: Both side panels collapse into slim vertical badge rails for small laptop screens, and secondary explanations/ERD links across all Studio views stay tucked inside clickable **`ⓘ` (`InfoDrawerTrigger`)** buttons by default.

### 4.2 Core User Flows
1. **Profile Selection & URL Deep-Linking**:
   - Users switch profiles in **Profiles & Config** (or load `?profile=noaa-pam` / `?profile=edna-demo` directly via URL). Switching profiles dynamically updates CSS accent variables (`--color-catalog-*`, `--color-mix-*`), categories, catalog items, schemas, sample workflows, and GitHub issue targets.
2. **Color-Coded Multi-Tab Inspection**:
   - Clicking a category or component in the Catalog opens a **Cool Cerulean (`Lib`)** tab.
   - Clicking a step in `My Mix` or **Open Full Mix in Studio** opens a **Warm Amber (`Mix`)** tab.
   - Multiple tabs remain open simultaneously so researchers can compare specs side-by-side with their workflow graph.
3. **Auto-Aligned + Manual Draw.io-Style Graph Wiring**:
   - Adding a component runs `computePreliminaryAutoEdges()` (matching upstream output `schema_path` to downstream input `schema_path`) followed by `autoLayoutWorkflowNodes()` (`dagre` LR layout supporting linear chains, one-to-many fan-outs, and parallel branches).
   - Users can freely drag nodes, connect any two ports manually, detach wires, or drag wire endpoints to re-route (`edgesReconnectable`).
4. **Contextual QAQC Prompting**:
   - Adding a component with `linked_qaqc` IDs not yet in `My Mix` triggers a non-intrusive banner in `My Mix`: *"Add recommended QAQC now, or defer to final review?"*
   - Clicking **Add now** opens `QaqcPickerModal` pre-filtered to the recommended QAQC tracks and auto-wires selected checks; clicking **Defer** logs it for the final Review Audit.
5. **Schema-Driven Port Validation & Dataset Field Mapping**:
   - Every edge is evaluated live against `activeSchemaRef@activeSchemaVersion` and `myMix.schema_mappings`:
     - **Valid (`Green` solid wire)**: Exact `schema_path` match (or bridged because both paths map to the same `dataset_variable` in the Schema Mapper), both paths exist in the active `schema_version`, and MIME `data_type`s match either identically or via `compatible_types[]` declared on the field in the active Schema JSON (zero hardcoded domain MIME groups in engine code).
     - **Mismatch (`Red` dashed wire + diagnostic hover tooltip)**: Lists exact mismatch reasons (`schema_path` mismatch, `data_type` mismatch, or `schema_version` drift such as a `2.0.0` component inside a `1.0.0` workflow).
6. **Comprehensive Mix Review & Sandboxed Read-Only Dry-Run**:
   - **Review Mix** computes a `0–100` health score auditing missing branch QAQC (with 1-click `+ Insert` fix buttons), red wires, disconnected orphan nodes, unsatisfied `required: true` inputs, unmapped schema paths, retired components, secret-pattern hygiene, and complementary upstream/downstream Catalog suggestions.
   - **Dry-Run** checks external workflow inputs against either a **Local Manifest** (`.json` / `.csv` headers or built-in sample manifests) or **Ephemeral Read-Only GCP OAuth** (`storage.objects.list` / `bigquery.tables.get`).
7. **Multi-Format Export Bundle**:
   - **JSON (`.json`)** *(default)*: Full workflow graph, node coordinates, edges, schema version, mappings, embedded component specs, and audit report.
   - **Markdown (`.md`)** *(default)*: Human-readable FAIR provenance report with a `mermaid` `flowchart LR` topology diagram, step contracts, citations, and QAQC summary.
   - **Marimo Notebook (`.py`)**: Runnable reactive Python 3 notebook (`marimo.App`) topologically ordered so each workflow node becomes an `@app.cell` taking upstream Python output variables as function arguments, emitting safe `# TODO` stubs, and wrapping verbose raw component JSON inside a collapsed `mo.accordion({...})` block by default.
   - **PDF Summary**: Clean print-formatted report (`window.print()`).
8. **GitHub-Native Submissions & Universal Config Import/Export**:
   - Guided forms (Component, Share Mix, relaxed open-ended Wishlist, and drag-and-drop raw `.json` import) run the local FAIR Review Engine (`/src/review-engine/` + `/review-rules/default-rules.json`) and package the JSON + preliminary audit + submitter attribution into a pre-filled GitHub Issue URL (when unlocked) and downloadable `.json` file.

---

## 5. Engine Security vs. Domain Pack Separation ("Record Player vs. Albums")

To keep the template 100% reusable across any scientific discipline, **universal security guardrails** live permanently in the **Engine** ("the Record Player"), while **scientific data rules** live strictly in **Domain Pack JSONs** ("the Albums"):

### 5.1 Universal Security Guardrails — 100% Engine Layer (`/src` & `scripts/`)
These domain-agnostic safety fuses protect *every* adopter of the template regardless of science discipline:
- **Zero Persisted Cloud Tokens:** Ephemeral OAuth tokens reside strictly in module-scoped JS runtime memory (never `localStorage` or cookies), scrub `#access_token` from `window.location.hash` immediately via `history.replaceState`, and auto-purge on `pagehide` / `beforeunload`.
- **Read-Only Scopes & HTTP GET Guard:** Only `https://www.googleapis.com/auth/devstorage.read_only` and `https://www.googleapis.com/auth/bigquery.readonly` are requested (`prompt: 'login consent'`, `include_granted_scopes: 'false'`). `safeReadOnlyGcpGet()` enforces `https:`, allowlisted `*.googleapis.com` metadata hosts, `method: 'GET'`, and explicitly blocks `/jobs` and `/upload/` paths so compute jobs or mutations are structurally impossible.
- **CI Hygiene Scanner:** `npm run audit:security` fails the build if any file contains API keys, OAuth client IDs/tokens, PEM keys, or DB password URIs, or if any JSON model lacks `schema_ref` / `schema_version`.

### 5.2 NOAA PAM & NMFS Cloud Schema — 100% Domain Data Layer (`profiles/noaa-pam/` & Downstream Fork Only)
Zero NOAA or acoustic logic belongs inside `/src`. Instead, when populating the `noaa-pam` profile pack (or your dedicated downstream `pam-noaa` repository), encode these domain rules strictly inside JSON config, schema, and catalog files:
1. **9 Canonical NOAA PAM Categories (`config.json`):**
   `Platform & Sensor` → `Mission Execution` → `Data Transfer & Storage` → `Pre-Processing` → `QAQC` → `Process Raw Audio Data` → `Analysis & Modeling` → `Archive Data/Metadata` → `Management Products`.
2. **Authoritative Relational Separation (`schemas/noaa-pam-schema-v1.json` & `catalog/*.json`):**
   - Keep `core.acoustic_files` (immutable GCS `(obj_gsuri, obj_generation_number)` containers), `core.audio_segments` (unpacked subfiles/channels—critical for HARP `.x.wav` and `flac --keep-foreign-metadata` `.x.flac` containers holding hundreds of segments), and `core.recording_channels` (zero-based logical channel timelines—critical when AFSC AURAL calls span sequential files or NEFSC MARU channels represent separate deployments) distinct.
   - `core.annotations` links back to audio **exclusively** via `recording_channel_id`, retains `organization_code` for declarative list partitioning, enforces `core.sharing_scopes` (`ORG_INTERNAL`, `NOAA_INTERNAL`, `PACM_SUMMARY_ONLY`, `PUBLIC_DATA_ONLY`, `PUBLIC`), and uses GiST-indexed `tstzrange` (documented as UTC `start_time` / `end_time` for analysts).
   - Surface the interactive NMFS Annotation DB ERD (`https://anndb-frontend-app-948464146942.us-east4.run.app/`, accessible via NOAA browser login) and GCS Autoclass standard-tier crawl notes via `config.json` `domainResources` and `domainNotes`.

---

## 6. Lessons Learned (Recommendations for the Rebuild)

1. **Architect Multi-Profile Isolation on Day 1:**
   - Initially making NOAA PAM the root `mixtape.config.json` blurred the boundary between *MixTape the reusable open-science engine* and *NOAA PAM the domain instance*. Structuring **three clean profiles** upfront (`template-starter` as default, `edna-demo` as a compact cross-science showcase, and `noaa-pam` as a dedicated domain pack—each scoping its own categories, catalog, schemas, workflows, sample manifests, and GitHub repo) keeps every workspace focused and uncluttered.
2. **Eliminate Subtle Domain Leaks from `/src/engine/` Helpers:**
   - In `beta-mixtape`, two small acoustic assumptions leaked into engine TypeScript files:
     - *Leak A (`cloudDryRun.ts`):* Built-in sample dry-run manifests (*HARP Deployment* / *Deck Offload*) and a `.wav`/`.flac` filename fallback were hardcoded in `/src/engine/cloudDryRun.ts`, meaning eDNA demo users still saw HARP sample names in the dry-run dropdown. **Rebuild Fix:** Load `sample-manifests.json` from the active profile directory and match GCS filenames strictly via `expected_file_extensions` declared on each `SchemaField` in the Schema JSON.
     - *Leak B (`compatibility.ts`):* Alongside reading `compatible_types` from the Schema JSON, the engine included a hardcoded `audioLosslessGroup` (`audio/wav` ↔ `audio/x-flac`). **Rebuild Fix:** Remove all hardcoded MIME groups from `compatibility.ts` and rely 100% on `compatible_types[]` in the Schema JSON so genomics (`fastq` ↔ `fastq.gz`), climate (`netcdf` ↔ `zarr`), and acoustics (`wav` ↔ `x.flac`) all work through the exact same domain-neutral mechanism.
3. **Gate Upstream Template Demos with `templateSandboxMode: true`:**
   - Public template demos invite visitors to click every button—including "Submit GitHub Issue" and "Wishlist." Gating external GitHub links behind `"templateSandboxMode": true` in the template repo while keeping local saves, edits, and exports 100% functional prevents test-issue spam on the upstream repo and gives template adopters a clear, single-file activation step (`"templateSandboxMode": false` + `"repository"`).
4. **Favor Calm Defaults & `ⓘ` Progressive Disclosure Over Walls of Text:**
   - Pre-loading an 8-node workflow graph, multiple open tabs, and multi-sentence banners on first open creates visual overload.
   - Launching into a **single Studio Home tab** (1-sentence summary, collapsible *"What do you want to do?"* topics, Quick Tour, slowly rotating Tips) paired with an **empty `My Mix` panel offering a 1-click `Load Recent` button** and collapsible **`ⓘ` info drawers** gave the interface breathing room while keeping power features one click away.
5. **Separate "Domain Configuration" from "User Workspace" (and Provide Universal JSON Import):**
   - Researchers need both *repo-level config files* (for PRs/forks) and *personal session persistence* (remembering their active schema, dataset mappings, and recent workflows across reloads). Providing a single **All-in-One Workspace Bundle (`.json`)** plus a smart importer that auto-recognizes *any* MixTape JSON file (`config`, `schema`, `schema-map`, `ruleset`, `component`, `workflow`, or `workspace-bundle`) removes format confusion.
6. **Plan for GitHub Pages & Managed Workstation Realities Early:**
   - **GitHub Pages Action Setup:** `actions/deploy-pages@v4` fails on new repos until **Settings → Pages → Source** is explicitly switched from *Deploy from a branch* to **GitHub Actions** (ignoring GitHub's Jekyll/Static HTML suggestion cards). Highlight this prominently in `README.md`.
   - **Relative Asset Paths (`base: './'`):** Essential so renaming a repository (`mixtape` → `beta-mixtape` → `pam-noaa`) never breaks JS/CSS/JSON asset URLs on GitHub Pages.
   - **Bundle Splitting:** Configure Rollup `manualChunks` (`vendor-react`, `vendor-graph`, `vendor-icons`) from the start so `@xyflow/react` + `dagre` compile cleanly without 500 kB chunk warnings.
   - **Managed Government Laptops:** Standard NOAA Windows images may not include global `node`/`npm` on `PATH`. Supporting browser-only JSON editing + GitHub Actions CI builds (and documenting portable Node / Codespaces options) ensures non-developer scientists can contribute `/catalog/*.json` tracks seamlessly.
7. **High-Value Enhancements to Consider in the Next Build:**
   - **JSON Schema (`$schema`) Meta-Validation:** Ship `/schemas/meta/component.schema.json` and `workflow.schema.json` so VS Code and GitHub Actions automatically validate contributor PRs with inline autocomplete.
   - **Direct On-Node Dataset Binding:** Allow clicking an unwired input port directly on a Studio Canvas node to bind a dataset URI/column inline (syncing automatically with the Schema Mapper).
   - **Shareable URL / Raw JSON Loader (`?loadUrl=...`):** Allow colleagues to share a read-only link to a workflow JSON hosted in a GitHub branch or Gist for zero-download peer review.
   - **Editable Draw.io Diagram Export (`.drawio.svg` / `.drawio`)**:
  - Keep **React Flow (`@xyflow/react`)** as the live interactive Studio Canvas (preserving strict two-way sync with `My Mix`, port-level Green/Red schema validation, and zero external iframe dependencies) and keep inline **Mermaid** inside the exported `.md` report so single-file Markdown renders natively on GitHub Issues and PRs.
  - Add a **Draw.io (`.drawio.svg`)** export option in the Multi-Format Export Modal generated directly in TypeScript (`<mxGraphModel>` XML embedded inside a standard SVG wrapper, requiring zero external libraries or network calls).
  - **Requirements for the Draw.io Exporter**:
    1. Preserve the user's exact `(x, y)` node coordinates, component titles, categories, and port labels from the Studio Canvas.
    2. Style connection arrows in **Green** (valid schema match) or **Red dashed** (unresolved mismatch) to mirror live Studio validation.
    3. Emit as `.drawio.svg` so the exported file works both as a standard vector image on GitHub/web pages and as a fully editable diagram when opened in `app.diagrams.net` or the VS Code Draw.io extension for manuscripts, posters, and slide decks.
