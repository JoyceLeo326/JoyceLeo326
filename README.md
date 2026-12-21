<p align="center">
  <img src="./assets/header-banner.svg" alt="Jiarui Liu (Joyce) — Research Assistant at Peking University · Frontier AI Research & Agentic Systems" width="100%" />
</p>

<table>
  <tr>
    <td width="215" align="center" valign="top">
      <img src="./assets/portrait-card.png" alt="Jiarui Liu (Joyce)" width="195" />
      <br />
      <sub><b>Jiarui Liu · Joyce</b></sub><br />
      <sub>Research Assistant · Peking University</sub>
    </td>
    <td valign="top">
      <h3>Research &amp; Systems Profile</h3>
      <p>
        I am <b>Jiarui Liu (Joyce)</b>, a <b>Research Assistant at Peking University (PKU)</b> working across <b>LLM Inference Systems</b>, <b>Verifiable Reasoning Post-Training (RLVR)</b>, <b>Mechanistic Interpretability</b>, and <b>Auditable Agentic Infrastructure</b>.
      </p>
      <p>
        I favor <b>standalone, zero-black-box implementations</b>—deriving core algorithms from first principles, verifying analytical gradients and algebraic equivalences numerically, running reproducible multi-seed ablations, and shipping interactive tools that let anyone inspect the mechanics directly.
      </p>
      <p>
        <a href="mailto:jrleo326@gmail.com"><img src="https://img.shields.io/badge/Email-jrleo326%40gmail.com-0ea5e9?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
        <img src="https://img.shields.io/badge/Affiliation-Peking%20University%20RA-8b0000?style=flat-square" alt="Peking University RA"/>
        <img src="https://img.shields.io/badge/Research-LLM%20Inference%20%7C%20RLVR%20%7C%20MechInterp-6366f1?style=flat-square" alt="Research Areas"/>
        <img src="https://img.shields.io/badge/Core%20Stack-Python%20%7C%20NumPy%2FSciPy%20%7C%20TypeScript-10b981?style=flat-square" alt="Core Stack"/>
      </p>
      <ul>
        <li><b>Frontier Research Reproductions:</b> Multi-Head Latent Attention &amp; KV-Cache Quantization · Critic-Free GRPO / GFPO &amp; Test-Time Compute Scaling · Superposition &amp; TopK / JumpReLU Sparse Autoencoders.</li>
        <li><b>Systems &amp; Agent Engineering:</b> MCP Security Guardrails · Local Hybrid Retrieval &amp; Context Compression · Adversarial Multi-Agent Evaluation · Local-First Interactive Products.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🔬 Frontier AI Research & From-Scratch Reproductions

> Standalone, zero-framework-bloat (`Python` / `NumPy` / `SciPy` / `Matplotlib`) reference implementations with verified analytical gradients (`< 1e-7`), algebraic equivalence proofs (`< 1e-11`), multi-seed ablation plots, and full automated test suites.

| Research Repository | Method & Verified Experimental Results | Stack | Interactive / Artifacts |
| :--- | :--- | :--- | :--- |
| **[deepseek-mla-kv-lab](https://github.com/JoyceLeo326/deepseek-mla-kv-lab)** | **Multi-Head Latent Attention (MLA), Decoupled RoPE & Outlier-Aware KV Quantization** — Exact matrix-absorption folding matching decompressed MLA to `2.22e-15` (`float64`), `10.57×` measured CPU decode speedup, `56.1×` lower attention KL via Outlier-Protected INT4, and **`99.25%` 128K KV-cache compression** (`524.0 GB → 3.93 GB`). | Python / NumPy / SciPy / 29 Tests | [300-DPI Roofline & Pareto Plots ↗](https://github.com/JoyceLeo326/deepseek-mla-kv-lab#experimental-results) |
| **[rlvr-grpo-reasoner](https://github.com/JoyceLeo326/rlvr-grpo-reasoner)** | **RLVR Post-Training (REINFORCE / PPO / GRPO / GFPO) & Test-Time Compute Scaling** — Custom pure-NumPy GRU policy & critic (`gradcheck < 6.8e-8`) trained on 3 programmatic verifiers: Critic-Free GRPO/GFPO saves **`49.4%` params & AdamW memory**, GFPO cuts trajectory length **`-30.3%`** (`0.00` NOPs) at `63.9%` solve rate, and PRM-Beam scales **`+50.0 pts`** (`35% → 85%`) at `N=32`. | Python / Custom Autograd / 32 Tests | [3-Seed Learning & TTC Curves ↗](https://github.com/JoyceLeo326/rlvr-grpo-reasoner#experimental-results) |
| **[mechinterp-sae-atlas](https://github.com/JoyceLeo326/mechinterp-sae-atlas)** | **Mechanistic Interpretability: Superposition Polytopes, L1 / TopK / JumpReLU SAEs & Causal Steering** — Analytically verified (`gradcheck < 1.8e-7`) dictionary learning recovering **`24/24` monosemantic features** (Hungarian MMCS `0.9959`), **`4.79×` purity gain**, and **`14.59×` causal steering selectivity** (`-89.45%` off-target bleed). | Python / NumPy + Browser Lab / 25 Tests | [**Launch Live SAE Atlas ↗**](https://joyceleo326.github.io/mechinterp-sae-atlas/) |

---

## ⚙️ Agentic Infrastructure, Security & Evaluation Systems

| Repository | Architecture & Capabilities | Stack | Live / Runtime |
| :--- | :--- | :--- | :--- |
| **[mcp-guardrail-auditor](https://github.com/JoyceLeo326/mcp-guardrail-auditor)** | **MCP & AI Agent Static Security Auditor** — 22 OWASP Agentic / CWE rules auditing `mcp_config.json`, `SKILL.md`, `AGENTS.md`, and `.env` with SARIF 2.1.0 export & one-click auto-hardening diffs (`22/22` tests). | Node ESM / CLI / Browser | [**Live Workbench ↗**](https://joyceleo326.github.io/mcp-guardrail-auditor/) |
| **[ctxpack-local-search](https://github.com/JoyceLeo326/ctxpack-local-search)** | **On-Device Hybrid Retrieval & Signal-Preserving Context Compressor** — Zero-dependency Python engine combining SQLite `BM25F + Trigram Fuzzy + RRF` with Python AST skeletonization & log deduplication cutting **73%–95% LLM tokens** with 100% byte-for-byte `FATAL`/Traceback survival (`22/22` tests). | Python 3.10+ / SQLite / AST / MCP | Local Web Explorer (`ctxpack serve`) |
| **[agent-arena-replay](https://github.com/JoyceLeo326/agent-arena-replay)** | **Red-vs-Blue Adversarial Agent Evaluation Sandbox & Trace Replay** — Seeded chaos simulations across 4 attack scenarios, frame-by-frame state diff inspector, 5-axis SVG resilience radar with A/B comparison, and LangGraph/MCP JSON trace import (`20/20` tests). | ES Modules / SVG / Telemetry | [**Open Eval Arena ↗**](https://joyceleo326.github.io/agent-arena-replay/) |
| **[contextpulse-forge-copilot](https://github.com/JoyceLeo326/contextpulse-forge-copilot)** | **Deterministic Engineering Governance Copilot** — Unifies Jira metadata, Confluence ADRs, postmortems, and service topology into a `0–100` Release Confidence Gate on Atlassian Forge + Rovo (`16/16` tests). | Node.js / Atlassian Forge / Rovo | Enterprise App |
| **[civicmesh-open-agentic-web](https://github.com/JoyceLeo326/civicmesh-open-agentic-web)** | **Static Browser-Native Multi-Agent Network** — RFC 8615 `.well-known/agent-network.json`, WebMCP tool schemas, and CORS live peer discovery with zero proprietary backend. | ES Modules / WebMCP / JSON | [**Live Network ↗**](https://joyceleo326.github.io/civicmesh-open-agentic-web/) |
| **[relaycare-voiceguard-twilio](https://github.com/JoyceLeo326/relaycare-voiceguard-twilio)** | **Sub-400ms Barge-In Dual-Transport Voice AI Engine** — Constant-time HMAC-SHA1 webhook verification, `< 0.05ms` PII voice redaction, and ConversationRelay + Gather fallback (`24/24` tests). | Python / WebSockets / Twilio | Local Simulator & Server |

---

## 🎨 Interactive Research Tools & Applied Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📐 Knowledge, Visualization &amp; Creative Engines</h4>
      <ul>
        <li><b><a href="https://github.com/JoyceLeo326/feynman-atlas-studio">Feynman Atlas Studio</a></b> — Offline-first force-directed prerequisite DAG &amp; 4-axis bilingual Feynman Teach-Back mastery engine · <a href="https://joyceleo326.github.io/feynman-atlas-studio/">Live ↗</a></li>
        <li><b><a href="https://github.com/JoyceLeo326/motioncut-demo-studio">MotionCut Demo Studio</a></b> — Browser-native 60fps product demo compositor with spring-physics camera keyframes &amp; watermark-free WebM export · <a href="https://joyceleo326.github.io/motioncut-demo-studio/">Live ↗</a></li>
        <li><b><a href="https://github.com/JoyceLeo326/misunderstanding-museum">Misunderstanding Museum v7.0</a></b> — Gallery-edition local-first pragmatics studio with 24 full-bleed 3:2 plates, V1→V2 auditable reconciliation &amp; Canvas PNG plaque export · <a href="https://joyceleo326.github.io/misunderstanding-museum/">Live ↗</a></li>
        <li><b><a href="https://github.com/JoyceLeo326/flowcut-ai-studio">FlowCut AI Studio</a></b> ★4 — Auditable creator editing workflow that structures raw footage order with traceable rationale · <a href="https://joyceleo326.github.io/flowcut-ai-studio/">Live ↗</a></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🧬 Scientific, Tactical &amp; Domain Tooling</h4>
      <ul>
        <li><b><a href="https://github.com/JoyceLeo326/life-science-challenge-tmc1-2026">TMC1 Virtual Screening Research</a></b> — Reproducible computational life-science virtual screening &amp; analysis pipeline</li>
        <li><b><a href="https://github.com/JoyceLeo326/stratforge-tactical-copilot">StratForge Tactical Copilot</a></b> — Real-time VALORANT &amp; LoL draft game-theory engine with 2,000-trial seeded Monte Carlo economy simulation · <a href="https://joyceleo326.github.io/stratforge-tactical-copilot/">Live ↗</a></li>
        <li><b><a href="https://github.com/JoyceLeo326/literature-workbench">WenJing Literature Workbench</a></b> — Structured research workbench linking scattered papers, judgments, and field evidence</li>
        <li><b><a href="https://github.com/JoyceLeo326/translation-tech-agent-gui">YISHU (译述) Localization Workbench</a></b> — Desktop PySide6/Python agent GUI with auditable terminology verification</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🛠️ Core Technical Stack

| Domain | Technologies & Methods |
| :--- | :--- |
| **AI Research & Math** | `Multi-Head Latent Attention (MLA)` · `KV-Cache Quantization` · `RLVR / GRPO / GFPO` · `Test-Time Compute (MCTS / PRM-Beam)` · `Sparse Autoencoders (L1 / TopK / JumpReLU)` · `Causal Activation Steering` |
| **Systems & Tooling** | `Python 3.10+` · `NumPy / SciPy / Matplotlib` · `TypeScript / ES Modules` · `SQLite BM25F + RRF` · `MCP & SARIF 2.1.0` · `HTML5 Canvas / SVG` |

---

<p align="center">
  <i>Open to frontier AI research collaborations, inference/RLVR engineering, and open-source systems — reach me at <a href="mailto:jrleo326@gmail.com">jrleo326@gmail.com</a>.</i>
</p>
