<div align="center">
  <h1>Bokinala Rajeswara Rao</h1>
  <p><b>Full-Stack Developer · Building web applications and deterministic safety/verification layers for AI agents.</b></p>
  <p>
    <a href="mailto:rajeswararaobokinala@gmail.com">rajeswararaobokinala@gmail.com</a> ·
    <a href="https://www.linkedin.com/in/rajeswara-rao-bokinala-8921ab295/">LinkedIn</a> ·
    <a href="https://codewithrj006.github.io/portfolio/">Portfolio</a>
  </p>
</div>

<br/>

## Executive Summary
> *3rd-year B.Tech CSE student at St. Martin's Engineering College, Hyderabad (2024–2028, CGPA 8.0). I build full-stack web apps and AI-agent safety/verification systems—pairing AI coding tools with deterministic guardrails and automated test suites.*

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>Current Focus</h3>
      <ul>
        <li>Deterministic safety boundaries for AI agents (<b>SAHI</b>, <b>Warden</b>, <b>VERITY-CART</b>).</li>
        <li>Full-stack retrieval &amp; verification systems (<b>CanIApply</b>, <b>NISHCHAY</b>, <b>MANDATE</b>).</li>
        <li>Contributing bug fixes and compiler/eval improvements to open-source repositories.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Quick Facts</h3>
      <ul>
        <li><b>Education:</b> 3rd-year B.Tech CSE, St. Martin's Engineering College, Hyderabad (2024–2028, CGPA 8.0).</li>
        <li><b>Leadership:</b> Co-Lead (Web Development) at CoHo Club; Graphic Designer at Byte Club.</li>
        <li><b>Open Source:</b> GSSoC '26 Contributor; 6 merged PRs (Salesforce LWC, Sure, Flint, KanaDojo).</li>
        <li><b>Hackathons:</b> 8 entered, 5 podium finishes; iQOO Hackathon Hyderabad finalist.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Open-Source Contributions

*Status as of 5 Dec 2026 (live via GitHub API).*

| Repository | Pull Request | Summary | Status |
| --- | --- | --- | --- |
| `we-promise/sure` | [#6048](https://github.com/we-promise/sure/pull/6048) | Support Mercury credit card accounts via `/credit` | **Merged** |
| `we-promise/sure` | [#6055](https://github.com/we-promise/sure/pull/6055) | Parse falsey `dry_run` args in `securities:deduplicate` | **Merged** |
| `salesforce/lwc` | [#5965](https://github.com/salesforce/lwc/pull/5965) | Register `@api` props on mixin classes in SSR compiler | **Merged** |
| `flint-fyi/flint` | [#4073](https://github.com/flint-fyi/flint/pull/4073) | Add missing Biome rules to rule-data | **Merged** |
| `flint-fyi/flint` | [#4078](https://github.com/flint-fyi/flint/pull/4078) | Fill in comment directive report secondary and suggestions | **Merged** |
| `lingdojo/kana-dojo` | [#34602](https://github.com/lingdojo/kana-dojo/pull/34602) | Add new trivia question | **Merged** |
| `Nasiko-Labs/nasiko` | [#404](https://github.com/Nasiko-Labs/nasiko/pull/404) | Sync `Cargo.lock` with workspace manifests | Open |
| `vibrantlabsai/ragas` | [#3177](https://github.com/vibrantlabsai/ragas/pull/3177) | Prevent `RecursionError` in `MetricResult` copy/deepcopy/pickle | Open |
| `bentoml/BentoML` | [#5809](https://github.com/bentoml/BentoML/pull/5809) | Pass normalized headers to OTLP exporter to prevent `TypeError` | Open |
| `CalebBell/fluids` | [#112](https://github.com/CalebBell/fluids/pull/112) | Clamp round contraction `rc/Di2` to `1.0` for Rennels method | Open |
| `CalebBell/fluids` | [#113](https://github.com/CalebBell/fluids/pull/113) | Fix staged conical diffuser velocity-head reference diameter basis | Open |
| `CalebBell/ht` | [#28](https://github.com/CalebBell/ht/pull/28) | Fix counterflow P-NTU overflow for `R1 > 1` | Open |

---

## Featured Projects (Pinned)

### [SAHI](https://github.com/CodeWithRJ006/sahi) — Indic Voice-Agent Amount Safety Benchmark & Guard
- Deterministic `AmountEngine` + `SahiGuard` parsing Hindi, Telugu, Hinglish, and Indian English up to a ₹10 crore (`₹100,000,000`) ceiling with a ₹50,000 straight-through limit.
- **146 offline unit/integration tests passing** (1 opt-in live Sarvam API test skipped by default) with an atomic SQLite mock bank ledger.

### [CanIApply](https://github.com/CodeWithRJ006/canIapply) — Job Eligibility Verifier & Hybrid Search
- Hybrid PostgreSQL FTS + `pgvector` (384-dim `bge-small-en-v1.5`) retrieval achieving **0.0%** SQL constraint violation rate vs **83.3%–97.2%** for semantic-only vector search in repo benchmarks.
- **185 automated tests passing** across the stack (**105** backend pytest + **59** frontend Vitest + **21** Playwright E2E) with `mypy --strict` and CodeQL green.

### [VERITY-CART](https://github.com/CodeWithRJ006/verity-cart) — Autonomous Negotiation Agent with Exit Gate
- Implemented in pure Python 3.9+ standard library with **0 third-party runtime dependencies** and **0** runtime inference cost (Techfest, IIT Bombay 2026-27 entry).
- **339 unit, property, and fuzz tests passing**, with **0 policy** and **0 truth violations** across **25** black-box attack scenarios.

### [Warden](https://github.com/CodeWithRJ006/warden) — Go Security Gateway for AI Financial Tools
- Mediates agent tool calls via Redis rate limiting, Presidio + PostgreSQL PII tokenization, fail-closed model routing, and role/amount bounds (e.g., `finance-operator <= ₹10k`).
- **6 Go tests with 30 subtests** passing across `model`, `pii`, `policy`, and `server` packages alongside **8** documented Architecture Decision Records.

### [MANDATE](https://github.com/CodeWithRJ006/mandate) — Cryptographic Recourse Layer for UAP
- Enforces ECDSA `prime256v1` signatures, nonce replay checks, a **>0.60** lexical similarity floor, and **2.0%** price tolerance for Razorpay UAP Track 2.
- **22 Jest tests passing** across **2** suites with clean Next.js 16 + TypeScript production builds in CI.

### [NISHCHAY](https://github.com/CodeWithRJ006/nishchay_sih) — Legal Metrology Verification Platform (SIH26036)
- Covers **4** role workflows (`BUSINESS`, `LMO`, `GATC`, `ADMIN`), **7** statutory trust-loop milestones, `HTTP 409` fee-gate refusal, and browser-side WebCrypto ECDSA P-256 verification.
- **222 Vitest tests passing** across **38** test files with ESLint, TypeScript, and Vite build verification in CI.

---

## Hackathons & Leadership

<details>
  <summary><b>Competitive Hackathons (8 entered, 5 podium finishes)</b></summary>
  <br/>
  <ul>
    <li><b>VNR Convergence 2025:</b> 1st Place, Connect-a-ton · 2nd Place, Ideathon · 3rd Place, Game-a-thon</li>
    <li><b>VNR Convergence 2026:</b> 2nd Prize, Software Hackathon (PiggyBack / MOSAIC, SH-205 logistics recovery)</li>
    <li><b>Darknetrix State-Level Hackathon, Loyola Academy:</b> 3rd Place</li>
    <li><b>iQOO Hackathon Hyderabad:</b> Finalist</li>
    <li><b>The CEO Challenge, Impulse BVRIT</b> <i>(not counted as a podium)</i>: Special Mention</li>
  </ul>
</details>

<details>
  <summary><b>Leadership &amp; Community</b></summary>
  <br/>
  <ul>
    <li><b>Co-Lead (Web Development), CoHo Club:</b> Leading web engineering initiatives and mentoring peers.</li>
    <li><b>Graphic Designer, Byte Club:</b> Design and visual communication for club events.</li>
    <li><b>Open Source Contributor, GSSoC '26:</b> Contributing fixes across open-source repositories.</li>
  </ul>
</details>
