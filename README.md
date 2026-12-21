<p align="center">
  <img src="./assets/header-banner.svg" alt="Jiarui Liu (Joyce) — Research Assistant at Peking University · Frontier AI Research & Systems" width="100%" />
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
        I am <b>Jiarui Liu (Joyce)</b>, a <b>Research Assistant at Peking University (PKU)</b> working across <b>Efficient LLM Inference Systems</b>, <b>Verifiable Reasoning Post-Training (RLVR)</b>, <b>Mechanistic Interpretability</b>, and <b>Flow-Based Generative Modeling</b>.
      </p>
      <p>
        I build <b>standalone, zero-black-box research systems</b>—deriving core algorithms from first principles in pure Python/NumPy/SciPy, verifying analytical gradients and algebraic equivalences numerically, running deterministic multi-seed ablations, and shipping live browser-native scientific laboratories on GitHub Pages.
      </p>
      <p>
        <a href="mailto:jrleo326@gmail.com"><img src="https://img.shields.io/badge/Email-jrleo326%40gmail.com-0ea5e9?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
        <img src="https://img.shields.io/badge/Affiliation-Peking%20University%20RA-8b0000?style=flat-square" alt="Peking University RA"/>
        <img src="https://img.shields.io/badge/Research-MLA%20%7C%20RLVR%20%7C%20SAE%20%7C%20Rectified%20Flow-6366f1?style=flat-square" alt="Research Areas"/>
        <img src="https://img.shields.io/badge/Core%20Stack-Python%20%7C%20NumPy%2FSciPy%20%7C%20TypeScript-10b981?style=flat-square" alt="Core Stack"/>
      </p>
      <ul>
        <li><b>4 Frontier Research Pillars:</b> Multi-Head Latent Attention &amp; Tiled FlashMLA · 6-Algorithm RLVR (Dr. GRPO / DAPO / GFPO) &amp; Test-Time Compute · Sparse Autoencoders &amp; 2-Layer Causal Feature Circuits · Rectified Flow, Minibatch OT-CFM &amp; AdaLN-DiT CFG.</li>
        <li><b>Agentic &amp; Systems Engineering:</b> MCP Security Guardrails · Local Hybrid Retrieval &amp; Context Compression · Adversarial Multi-Agent Evaluation · Scientific &amp; Visual Tooling.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🔬 Frontier AI Research & Live Interactive Scientific Labs

> Standalone, zero-framework-bloat (`Python` / `NumPy` / `SciPy` / `Matplotlib` + Zero-CDN Browser Labs) reference implementations with verified analytical gradients (`< 5e-6`), exact algebraic parity (`< 1e-12`), **145 automated unit tests**, 15 publication-grade 300-DPI figures, and **4 live GitHub Pages laboratories**.

| Research Repository | Method & Verified Experimental Results | Verification | Live Interactive Lab |
| :--- | :--- | :--- | :--- |
| **[deepseek-mla-kv-lab](https://github.com/JoyceLeo326/deepseek-mla-kv-lab)** `v2.0` | **DeepSeek Multi-Head Latent Attention, Online-Softmax Tiled FlashMLA & Entropy-Guided Adaptive KV Quantization** — Exact matrix-absorption folding (`2.22e-15`), tiled FlashMLA matching exact attention to **`1.55e-15`** in constant **`233.0 KB`** tile SRAM (`281.8×` smaller than non-tiled scores, fits H100 SM), **`2.98×` lower KL** via 16-layer entropy-guided bit allocation vs uniform INT4-g32, **`11.28×`** CPU decode speedup, and **`99.25%` 128K KV compression** (`524.0 GB → 3.93 GB`). | `40/40` Tests<br/>`11/11` Math Checks<br/>4 × 300-DPI Figs | [**Launch MLA & FlashMLA Lab ↗**](https://joyceleo326.github.io/deepseek-mla-kv-lab/) |
| **[rlvr-grpo-reasoner](https://github.com/JoyceLeo326/rlvr-grpo-reasoner)** `v2.0` | **6-Algorithm RLVR Post-Training (`REINFORCE` / `PPO` / `GRPO` / `Dr. GRPO` / `DAPO` / `GFPO`) & Test-Time Compute Scaling** — Analytical pure-NumPy GRU policy & critic (`gradcheck < 6.81e-8`) across 3 programmatic verifiers: **DAPO** hits **`72.2%`** solve rate (`99.1%` effective non-zero-grad groups via Clip-Higher + Dynamic Sampling), **Dr. GRPO** preserves highest Shannon entropy (`0.607`), **GFPO** trims length **`-30.3%`** (`0.00` NOPs), and **PRM-Beam** scales **`+50.0 pts`** (`35% → 85%`) at `N=32`. | `43/43` Tests<br/>`gradcheck 6.8e-8`<br/>4 × 300-DPI Figs | [**Launch RLVR & VM Trace Lab ↗**](https://joyceleo326.github.io/rlvr-grpo-reasoner/) |
| **[mechinterp-sae-atlas](https://github.com/JoyceLeo326/mechinterp-sae-atlas)** `v2.0` | **Superposition Polytopes, `L1` / `TopK` / `JumpReLU` SAEs, Causal Steering & 2-Layer Feature Circuits** — Analytically verified (`gradcheck < 1.8e-7`) dictionary learning recovering **`24/24`** monosemantic concepts (**MMCS `0.9959`**, **`4.79×`** purity, **`14.59×`** causal steering selectivity), plus **2-layer L1→L2 Jacobian circuit attribution & mean-ablation path patching** (Top 25% edges recover **`R² = 0.9386`** vs Random `0.1662`; Top 40% **`R² = 0.9886`**) and dictionary-width feature splitting (`n = 16..72`). | `34/34` Tests<br/>`3/3` GradChecks<br/>4 × 300-DPI Figs | [**Launch SAE & Circuits Atlas ↗**](https://joyceleo326.github.io/mechinterp-sae-atlas/) |
| **[rectified-flow-dit-lab](https://github.com/JoyceLeo326/rectified-flow-dit-lab)** `v1.0` | **Flow Matching, Hungarian Minibatch `OT-CFM`, `2-Rectified Reflow` & AdaLN-DiT Classifier-Free Guidance** — Pure-NumPy AdaLN-Modulated Residual `VelocityNet` verified exhaustively across **2,144/2,144 scalars** (`gradcheck < 4.21e-6`): Hungarian OT lowers transport cost **`-70.8%` to `-81.5%`**, 2-Reflow cuts ODE curvature **`-99.97%`** (`PLR 1.197× → 1.000×`), unlocks **`1-Step Euler SWD = 0.129`** (`-92.0%` vs I-CFM, matching 32-step I-CFM), and maps the CFG fidelity-diversity Pareto (`w = 1.0..6.0`). | `28/28` Tests<br/>`2,144`-Scalar Check<br/>3 × 300-DPI Figs | [**Launch Rectified Flow Studio ↗**](https://joyceleo326.github.io/rectified-flow-dit-lab/) |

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

## 🧬 Scientific, Knowledge & Creative Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📐 Knowledge, Visualization &amp; Media Engines</h4>
      <ul>
        <li><b><a href="https://github.com/JoyceLeo326/feynman-atlas-studio">Feynman Atlas Studio</a></b> — Offline-first force-directed prerequisite DAG &amp; 4-axis bilingual Feynman Teach-Back mastery engine · <a href="https://joyceleo326.github.io/feynman-atlas-studio/">Live ↗</a></li>
        <li><b><a href="https://github.com/JoyceLeo326/motioncut-demo-studio">MotionCut Demo Studio</a></b> — Browser-native 60fps product demo compositor with spring-physics camera keyframes &amp; watermark-free WebM export · <a href="https://joyceleo326.github.io/motioncut-demo-studio/">Live ↗</a></li>
        <li><b><a href="https://github.com/JoyceLeo326/flowcut-ai-studio">FlowCut AI Studio</a></b> ★4 — Auditable creator editing workflow that structures raw footage order with traceable rationale · <a href="https://joyceleo326.github.io/flowcut-ai-studio/">Live ↗</a></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🧪 Scientific, Tactical &amp; Domain Tooling</h4>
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
| **AI Research & Math** | `Multi-Head Latent Attention (MLA)` · `Online-Softmax FlashMLA` · `Adaptive KV Quantization` · `RLVR (GRPO / Dr. GRPO / DAPO / GFPO)` · `Test-Time Compute (MCTS / PRM-Beam)` · `Sparse Autoencoders (L1 / TopK / JumpReLU)` · `Causal Feature Circuits` · `Rectified Flow / OT-CFM / AdaLN-DiT / CFG` |
| **Systems & Tooling** | `Python 3.10+` · `NumPy / SciPy / Matplotlib` · `TypeScript / ES Modules` · `SQLite BM25F + RRF` · `MCP & SARIF 2.1.0` · `HTML5 Canvas / SVG` |

---

<p align="center">
  <i>Open to frontier AI research collaborations, LLM inference &amp; post-training RL engineering, and open-source systems — reach me at <a href="mailto:jrleo326@gmail.com">jrleo326@gmail.com</a>.</i>
</p>
