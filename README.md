# 🐊 Kemnode — kemnode.com

**Electrical Systems Field Survey Platform**  
Developed by [Sobek Systems LLC](https://sobeksystems.com) · Indianapolis, IN

---

## What is Kemnode?

Kemnode is a professional platform for electrical systems field data collection and ETAP model preparation. It bridges the gap between subcontractors who trace cables in the field and engineers who build power system models.

**The platform consists of three layers:**

| Product | Role | Status |
|---------|------|--------|
| **Scutrace** | Mobile field survey app — captures buses, cables, protection devices, transformers, motors, relays, and photos in a guided source-to-load topology flow | Active |
| **Iteruflo** | Python data pipeline — converts Scutrace JSON exports into ETAP-ready CSV import files | In Development |
| **Kemnode Cloud** | Multi-site project management, team logins, version control, and direct ETAP integration | Roadmap |

---

## This Repository

This repo contains the **kemnode.com** website — a static HTML site deployed via Cloudflare Pages.

```
kemnode-website/
├── index.html        ← Main site (kemnode.com)
├── 404.html          ← Coming soon page for undefined routes
└── README.md         ← This file
```

---

## Deployment

This site is deployed automatically via **Cloudflare Pages**.

**Setup:**
- Framework: None (static HTML)
- Build command: *(leave blank)*
- Output directory: `/` (root)
- Custom domain: `kemnode.com`

Every push to the `main` branch triggers an automatic redeploy. Live within ~30 seconds.

---

## Capabilities Covered

**Scutrace field collection:**
- Source-to-load guided topology entry
- Protection devices: None / Switch / Fuse / CB / CB+Fuse / Fuse+CB
- Cable configurations: Single / Parallel / Junction / Lug-Split
- Incoming main PD per bus
- Transformer nameplate data
- Motor and static load data
- Relay settings: 51/50, 51G, IEC/IEEE curves, CT/PT ratios
- Tie-bus / ring / loop detection
- Photo attachment per element
- Live SVG one-line diagram with IEC symbols
- PDF print report: cover + topology + data tables + SLD
- JSON export for Iteruflo pipeline
- Languages: English, Polish, German, French

**Iteruflo pipeline outputs:**
- `buses.csv` — ETAP Bus elements
- `circuit_breakers.csv` — CB data with full trip settings
- `fuses.csv` — Fuse ratings and interrupting capacity
- `cables.csv` — Conductor data with routing
- `transformers.csv` — Nameplate + connection data
- `loads.csv` — Motors and static loads
- `relays.csv` — Full overcurrent protection settings
- `topology.csv` — Connection matrix
- `summary.md` — Human-readable field report

**ETAP analyses enabled by Kemnode data:**
- Arc Flash — incident energy, boundary, PPE category
- Short Circuit — 3Ø, L-L, L-G, L-L-G at every bus
- Relay Coordination — TCC curves, selectivity
- Load Flow — bus voltages, branch loading
- Breaker Coordination — upstream/downstream selectivity
- Ground Fault Coordination — 51N/51G zero-sequence

---

## Contact

**Sobek Systems LLC**  
Indianapolis, Indiana  
📞 (765) 336-5920  
🌐 [sobeksystems.com](https://sobeksystems.com)  
🌐 [kemnode.com](https://kemnode.com)  

---

© 2025 Sobek Systems LLC · All Rights Reserved · kemnode.com
