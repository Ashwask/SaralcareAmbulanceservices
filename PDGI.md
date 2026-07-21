# How SaralcareAmbulanceservices follows PDGI

An open directory of ambulance providers across India (records are currently `source-published`; founder phone-verification has not yet begun — 0 records phone-verified). Built on **People's Digital Goods & Infrastructure (PDGI)** principles — people before digital, rights-centric, commons-oriented, transparent ([pdgi.org](https://pdgi.org/)).

This is a public scorecard of how those principles are implemented here, with honest notes on where it falls short. It was generated from a repository audit (2026-07); update it as the code changes.

**License:** MIT (code) + CC BY-NC-SA 4.0 (data) · **Live:** https://www.ambulance.saralcare.com

Status key: ✅ implemented · 🟡 partial · ⛳ gap · — not applicable.

## Scorecard

### People before digital — ✅
Built for patients-in-emergency; provenance and freshness over vanity metrics. Records are labelled `source-published` and **0 are phone-verified yet** — the scorecard says so plainly rather than implying an emergency-contact reliability it hasn't earned.

### Transparency and accountability — ✅
Per-record source, status and verify-date; public corrections and takedown logs.

### Decentralisation and no lock-in — ✅
A YAML commons + JSON API (/v1/*.json) + a mirroring doc; no lock-in.

### Free software and the digital commons — 🟡
Code is MIT, but the data is CC BY-NC-SA — the non-commercial clause limits the commons.

### Privacy — ✅
No analytics or trackers; dedicated privacy and no-marketing pages.

### Platform cooperativism — ✅
Add / re-verify via PR; a report form; a claim / for-providers opt-in flow.

### Humans in the loop (AI does not cut people out) — ✅
schema.org AmbulanceService JSON-LD; human phone verification in the loop (add llms.txt next).

### A non-digital alternative — ✅
tel: / 108 call paths; a PWA offline.html + service worker.

### Grassroots and reaching the divide-affected — 🟡
An 8-language i18n scaffold, but hi/kn are machine-only and the rest are stubs (honestly flagged).

### Algorithmic fairness — —
A directory with distance sort; no fairness-sensitive ranking.

**Overall:** 7✅ 2🟡 0⛳

## Fork this
Want to show your project follows PDGI? Copy this file, map each principle to the concrete thing you do, link the evidence, and mark the gaps honestly. The git history becomes the record of your work. Framework: [pdgi.org](https://pdgi.org/).
