<!--
  ERICK MWANGI (SWIZ) — GITHUB PROFILE
  Repository: github.com/devmwangi/devmwangi
-->

<div align="center">

<a href="https://mwangidev.terraseptsolutions.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png" />
    <img src="./assets/banner.png" alt="Erick Mwangi (Swiz) — Systems engineered for bad networks, strict regulation, and untrusted agents." width="100%" />
  </picture>
</a>

<br/><br/>

<a href="https://terraseptsolutions.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/terrasept-badge.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/terrasept-badge-light.svg" />
    <img src="./assets/terrasept-badge.svg" alt="TerraSept Solutions" height="30" />
  </picture>
</a>
&nbsp;
<a href="https://mwangidev.terraseptsolutions.com">
  <img src="https://img.shields.io/badge/PORTFOLIO-08090A?style=for-the-badge&logo=vercel&logoColor=F7F8F8" alt="Portfolio" height="30"/>
</a>
&nbsp;
<a href="https://www.linkedin.com/in/erick-mwangi-tech/">
  <img src="https://img.shields.io/badge/LINKEDIN-08090A?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn" height="30"/>
</a>
&nbsp;
<a href="https://mwangidev.terraseptsolutions.com/contact">
  <img src="https://img.shields.io/badge/CONTACT-08090A?style=for-the-badge&logo=minutemailer&logoColor=F7F8F8" alt="Contact" height="30"/>
</a>

<br/><br/>

```bash
npx devmwangi   # or: curl -sL mwangidev.terraseptsolutions.com/cli
```

</div>

<br/>

## 01 / Architectural Scope &amp; Active Focus

Most software assumes stable 4G, clean inputs, and benign callers. My work targets the opposite: **zero-trust agentic gateways**, **offline-first clinical and field sync**, and **storage-enforced domain invariants** across East Africa.

- **Building:** [T-Aegis](https://github.com/devmwangi/t-aegis) — zero-trust Rust/Go proxy &amp; CEL policy engine for LLM, MCP, and A2A traffic.
- **Hardening:** [TerraCase](https://github.com/devmwangi/t-case) &amp; [TotoAfya](https://github.com/devmwangi/totoafya) — storage-layer invariants and offline-first FHIR R4 sync.
- **Documenting:** [Living Architecture Decision Records (ADRs)](https://mwangidev.terraseptsolutions.com/decisions) — trade-offs, rejected options, and accepted debt.

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Agentic Security &amp; Gateways</strong><br/>
      <sub>Deterministic CEL policy enforcement, token/cost budgets, and OpenTelemetry tracing across LLM providers, MCP tools, and A2A handoffs.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>Storage-Layer Invariants</strong><br/>
      <sub>PostgreSQL 16 partial unique indexes, immutable audit logs, and pgvector RAG pipelines with mandatory human-in-the-loop sign-off.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Offline-First Synchronization</strong><br/>
      <sub>Encrypted SQLite WAL outboxes, idempotent reconciliation, and quantized INT8 MobileNetV3 inference on low-cost Android hardware.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>Regulated Interoperability</strong><br/>
      <sub>HL7 FHIR R4 clinical mapping (Patient, Encounter, Observation, Immunization) aligned with the Kenya Digital Health Act 2023 &amp; DPA 2019.</sub>
    </td>
  </tr>
</table>

<br/>

## 02 / Production Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mwangidev.terraseptsolutions.com/work/t-aegis">
        <img src="./assets/taegis.png" alt="T-Aegis Operator Console" width="100%" />
      </a>
      <br/><br/>
      <strong><a href="https://github.com/devmwangi/t-aegis">T-Aegis</a></strong> · <code>Apache 2.0</code><br/>
      <sub>Single-binary Rust data plane (<code>taegis-app</code>) + Go control plane enforcing inline CEL policies and spend caps across 7+ LLM providers, MCP, and A2A.</sub>
      <br/><br/>
      <code>Rust</code> <code>Go</code> <code>SQLite WAL</code> <code>CEL</code> <code>OpenTelemetry</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://mwangidev.terraseptsolutions.com/work/terracase">
        <img src="./assets/terracase.png" alt="TerraCase Registry & Investigation Portal" width="100%" />
      </a>
      <br/><br/>
      <strong><a href="https://github.com/devmwangi/t-case">TerraCase</a></strong> · <code>194 Passing Tests</code><br/>
      <sub>8-portal LegalTech platform for the Advocates Complaints Commission of Kenya. Partial unique indexes, 384-dim pgvector RAG (<code>verified: false</code> hold), and LiveKit voice intake.</sub>
      <br/><br/>
      <code>FastAPI</code> <code>Next.js 16</code> <code>PostgreSQL 16</code> <code>pgvector</code> <code>LiveKit</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mwangidev.terraseptsolutions.com/work/kilimoiq">
        <img src="./assets/kilimoiq.png" alt="KilimoIQ Platform" width="100%" />
      </a>
      <br/><br/>
      <strong><a href="https://mwangidev.terraseptsolutions.com/work/kilimoiq">KilimoIQ</a></strong> · <code>5,000+ Farmers</code><br/>
      <sub>On-device INT8 MobileNetV3 crop disease diagnostics for zero-signal fields, paired with KAMIS market price ingestion and Swahili/English guidance.</sub>
      <br/><br/>
      <code>Python</code> <code>TensorFlow Lite</code> <code>PostGIS</code> <code>React Native</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://mwangidev.terraseptsolutions.com/work/totoafya">
        <img src="./assets/totoafya.png" alt="TotoAfya Facility Overview" width="100%" />
      </a>
      <br/><br/>
      <strong><a href="https://github.com/devmwangi/totoafya">TotoAfya Digital</a></strong> · <code>HL7 FHIR R4</code><br/>
      <sub>Offline-first maternal &amp; child EHR for rural clinics using encrypted SQLite outboxes and conflict-safe FHIR R4 resource synchronization.</sub>
      <br/><br/>
      <code>TypeScript</code> <code>HL7 FHIR R4</code> <code>SQLite</code> <code>PostgreSQL</code>
    </td>
  </tr>
</table>

> **Additional Systems:** [**ETHOS Framework**](https://mwangidev.terraseptsolutions.com/work/ethos-framework) (WHO-guideline fallback trees + SHAP/LIME) · [**SwizAuth**](https://mwangidev.terraseptsolutions.com/work/swizauth) (Multi-tenant Go auth, RS256 JWT & AES-256-GCM MFA) · [**Timy**](https://github.com/devmwangi/timey) (Conflict-safe university scheduler + [Kotlin Room Android](https://github.com/devmwangi/timey-android))

<br/>

## 03 / Signature Architecture

<a href="https://mwangidev.terraseptsolutions.com/work">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.png" />
    <img src="./assets/architecture.png" alt="Untrusted Boundaries -> Deterministic Enforcement -> Storage-Layer Invariants" width="100%" />
  </picture>
</a>

<br/>

## 04 / Runtime & Protocol Stack

<div align="left">
  <a href="https://skillicons.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,go,ts,py,nextjs,react,postgres,sqlite,redis,docker,linux,kotlin&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=rust,go,ts,py,nextjs,react,postgres,sqlite,redis,docker,linux,kotlin&theme=light" />
      <img src="https://skillicons.dev/icons?i=rust,go,ts,py,nextjs,react,postgres,sqlite,redis,docker,linux,kotlin&theme=dark" alt="Core Tech Stack" />
    </picture>
  </a>
</div>

<br/>

- **Languages &amp; Runtimes:** `Rust` · `Go` · `TypeScript` · `Python` · `Kotlin` · `SQL`
- **Storage &amp; Infra:** `PostgreSQL 16` · `pgvector` · `SQLite WAL` · `Redis 7` · `Docker` · `Linux`
- **Protocols &amp; Standards:** `HL7 FHIR R4` · `MCP` · `A2A` · `CEL` · `OpenTelemetry` · `M-Pesa Daraja 2.0`

<br/>

## 05 / Recent Writing

<!-- WRITING:START -->
- **[Zero-Trust Gateways for MCP Tools & A2A Agents](https://mwangidev.terraseptsolutions.com/thinking/zero-trust-gateways-for-mcp-and-a2a-agents)** · `2026-04-12`
- **[Enforcing LegalTech Workflow Invariants in PostgreSQL](https://mwangidev.terraseptsolutions.com/thinking/storage-layer-invariants-in-legaltech)** · `2026-03-08`
- **[Architecting Healthcare AI for Low-Resource Rural Clinics in East Africa](https://mwangidev.terraseptsolutions.com/thinking/shipping-healthcare-ai-in-low-resource-clinics)** · `2026-02-10`
<!-- WRITING:END -->

<br/>

## 06 / Recognition & Operating Principles

| Award | System | Year |
| :--- | :--- | :---: |
| **Best Health Innovation** — WRICC | TotoAfya Digital | `2026` |
| **Best Agri-Tech Innovation** — WRICC | KilimoIQ | `2026` |
| **Top Project Overall** — Kisii University Innovation Week | KilimoIQ | `2026` |
| **National Championship Finalist** — Kenya National AI Coding Championship | QueueLess | `2025` |

1. **Enforce invariants at the storage layer.** Uniqueness, state transitions, and idempotency belong in PostgreSQL/SQLite constraints—not application handlers alone.
2. **Design offline as a primary state.** Queue writes locally with deterministic reconciliation instead of assuming uninterrupted connectivity.
3. **Hold high-stakes AI outputs behind human sign-off.** Model briefings remain `verified: false` and cite source chunks until a domain reviewer approves them.

<br/>

<div align="center">

<sub><strong>Erick Mwangi (Swiz)</strong> · Kisii &amp; Nairobi, Kenya · <a href="https://mwangidev.terraseptsolutions.com">mwangidev.terraseptsolutions.com</a></sub>

</div>
