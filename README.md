<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Bohdan Pinchuk. Quantitative Research, Software Development, AI Engineering" src="assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="https://www.linkedin.com/in/bpinchuk"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PGcgZmlsbD0iI2ZmZiI+PHJlY3QgeD0iMyIgeT0iOSIgd2lkdGg9IjQiIGhlaWdodD0iMTIiLz48Y2lyY2xlIGN4PSI1IiBjeT0iNSIgcj0iMi4zIi8+PHBhdGggZD0iTTkuNSA5aDMuOHYxLjdjLjYtMSAxLjktMiAzLjktMiA0IDAgNC42IDIuNiA0LjYgNlYyMWgtNHYtNS41YzAtMS40LS4xLTMuMS0yLTMuMS0yIDAtMi4zIDEuNS0yLjMgM1YyMWgtNHoiLz48L2c+PC9zdmc+" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Languages-English%20%C2%B7%20Deutsch%20%C2%B7%20Ukrainian%20%C2%B7%20Russian-57606a?style=flat-square" alt="English, Deutsch, Ukrainian, Russian">
</p>

I build trading research systems in Python and Rust. Since June 2026 I develop them together with coding agents (Codex and Claude Code), and I publish the tooling that keeps this work reproducible.

Since 2019 I have worked on quantitative trading research and development at FOBS Asset Management, where I am a founding and managing partner: REST and WebSocket adapters for eight exchanges, a Parquet market data store, a backtester, a risk module and a Rust execution engine with order reconciliation. About 6,000 commits since June 2026 and over 1,000 tests in the Rust engine. M.Sc. in Industrial Management, thesis on algorithmic crypto trading and model validation.

## Open source

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/bpinchukde-cpu/research-agent-harness"><b>research-agent-harness</b></a><br>
      <sub>Python · MCP · Docker</sub><br><br>
      Coding agents (Claude Code, Codex, Grok Build) freeze a research task, rerun the committed code offline in a fence (macOS sandbox or read-only Docker without network) and record reviews bound to sha256 receipts. Agents cannot approve their own results.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/bpinchukde-cpu/agent-harness"><b>agent-harness</b></a><br>
      <sub>Codex · Claude Code · Docker</sub><br><br>
      Several coding agents on one codebase: shared rules, handoffs, scheduled runs with owner gates, isolated execution and measured token costs. Uncached input per model call went down by about half.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/bpinchukde-cpu/exchange-sandbox"><b>exchange-sandbox</b></a><br>
      <sub>Python · asyncio · FastAPI</sub><br><br>
      A local mock trading venue (REST and WebSocket) with deterministic fault injection, plus a resilient async client. Test exchange adapters against latency, timeouts and HTTP errors without touching a real exchange.
    </td>
  </tr>
</table>

## How I work

- **Reproducible research.** Inputs are hashed, every trial is recorded, and holdout data stays separate until the final check.
- **Agents do the work, people approve.** Agents write and test code in isolated workspaces. Orders, credentials and exchange access need my explicit approval.
- **Tests and CI before merge.** Unit, integration, regression and mutation tests, run in GitHub Actions. Linters (Ruff, Clippy) and dependency and secret scans (pip-audit, cargo deny, gitleaks) run there too.

## Tools

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/asyncio-306998?style=flat-square" alt="asyncio">
  <img src="https://img.shields.io/badge/Tokio-4B4B4B?style=flat-square" alt="Tokio">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Axum-6F4E37?style=flat-square" alt="Axum">
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic">
  <img src="https://img.shields.io/badge/aiohttp-2C5BB4?style=flat-square&logo=aiohttp&logoColor=white" alt="aiohttp">
  <img src="https://img.shields.io/badge/WebSocket-1F2328?style=flat-square" alt="WebSocket">
  <br>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Numba-00A3E0?style=flat-square&logo=numba&logoColor=white" alt="Numba">
  <img src="https://img.shields.io/badge/Apache%20Arrow%20%C2%B7%20Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white" alt="Apache Arrow and Parquet">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/ccxt-1F2328?style=flat-square" alt="ccxt">
  <br>
  <img src="https://img.shields.io/badge/MCP-1F2328?style=flat-square" alt="MCP">
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Codex-412991?style=flat-square" alt="Codex">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black" alt="Ruff">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
</p>

## Writing

- [What changed when we moved quant research to coding agents](https://www.linkedin.com/pulse/what-changed-when-we-moved-quant-research-coding-agents-pinchuk-n8pqe) · LinkedIn, December 2026

## Contact

Happy to talk about AI agents in engineering teams, reproducible research tooling and trading systems. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/bpinchuk).
