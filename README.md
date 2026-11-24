<div align="center">

# Bruno Luçardo Olivaes
### Engenheiro de Qualidade (QA) · Inteligência Artificial, Observabilidade & Python

[![Portfolio](https://img.shields.io/badge/Portfolio-bruno--olivaes.github.io-1E3A5F?style=flat-square&logo=githubpages&logoColor=white)](https://bruno-olivaes.github.io)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--5351--446X-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-5351-446X)
[![Zenodo](https://img.shields.io/badge/Zenodo_CERN-12_DOIs_Permanentes-024472?style=flat-square&logo=zenodo&logoColor=white)](https://bruno-olivaes.github.io)
[![Academia.edu](https://img.shields.io/badge/Academia.edu-Bruno_Olivaes-41454A?style=flat-square)](https://independent.academia.edu/BrunoOlivaes)

Florianópolis, SC, Brazil · 100% Remoto (PJ) · `brunoolivaes@gmail.com`

</div>

---

### Core Stack — AI QA, Automação & Engenharia

- **QA & Automação:** `Python 3.12`, `pytest` (`195+` testes), `unittest`, `Playwright` (E2E), `Grafana k6` (testes de carga / SLA P95/P99), `GitHub Actions CI/CD`.
- **AI Quality & Observability:** `LangGraph` (`StateGraph` com retry condicional), `DeepEval / RAGAS` (`LLMTestCase`, *Faithfulness*, *Answer Relevancy*, *Hallucination*, *Contextual Precision*), `JEV (System-1)` (decisão tipada `Pydantic v2`, calibração ECE/Brier, detecção de drift PSI/JS), `Arize Phoenix / OpenTelemetry` (OpenInference), `Datadog` (logs correlacionados `dd.trace_id` & monitores P95/erro/faithfulness), `Velith` anti-alucinação.
- **APIs, Dados & Produção:** `FastAPI`, `Pydantic v2`, `Next.js 15`, `PostgreSQL / Supabase / SQLite`, `Prisma ORM`, `Docker`, `n8n`, `Stripe`, `Shopify`, `Bling ERP`, `PyTorch`, `Qiskit 2.5`.

---

### Repositórios em Destaque

| Repositório | Escopo & Stack | Qualidade & CI |
| :--- | :--- | :--- |
| **[`jev-ai-qa-observability-suite`](https://github.com/bruno-olivaes/jev-ai-qa-observability-suite)** | FastAPI + Pydantic v2 (`extra="forbid"`), JEV System-1 (`Accuracy 1.00`, `ECE 0.0801`, `PSI 1.5491`), LangGraph retry loop (`9.33/10`), DeepEval/RAGAS, 206 spans OpenTelemetry/Phoenix, 206 logs + 3 monitores Datadog e Grafana k6 (`2.232 reqs`, `0,00%` falhas, `P95 = 12,34 ms`) | [![CI](https://github.com/bruno-olivaes/jev-ai-qa-observability-suite/actions/workflows/ci.yml/badge.svg)](https://github.com/bruno-olivaes/jev-ai-qa-observability-suite/actions/workflows/ci.yml) (`10/10 pytest`) |
| **[`qiskit-lombscargle-zne`](https://github.com/bruno-olivaes/qiskit-lombscargle-zne)** | Auditoria v3.0 *Equal-Budget* e *Out-of-Family* em Qiskit 2.5 `AerSimulator` (`Pauli Twirling` + seletor `Auto_LombScargle_ZNE` com 0% instabilidade) · DOI `10.5281/zenodo.24121693` | [![CI](https://github.com/bruno-olivaes/qiskit-lombscargle-zne/actions/workflows/ci.yml/badge.svg)](https://github.com/bruno-olivaes/qiskit-lombscargle-zne/actions/workflows/ci.yml) (`7/7 pytest`) |
| **[`explosive-sync-markov`](https://github.com/bruno-olivaes/explosive-sync-markov)** | Dinâmica não-linear, integrador exato $O(N)$ (`atol=1e-12`), ablação fatorial e seleção Bayesiana BIC · DOI `10.5281/zenodo.24485294` | [![CI](https://github.com/bruno-olivaes/explosive-sync-markov/actions/workflows/ci.yml/badge.svg)](https://github.com/bruno-olivaes/explosive-sync-markov/actions/workflows/ci.yml) (`7/7 pytest`) |
| **[`oscillatory-dark-energy-euclid`](https://github.com/bruno-olivaes/oscillatory-dark-energy-euclid)** | Cosmologia observacional v3.0 (Planck 2018 3D, DESI DR2, DES-SN5YR Dovekie, MCMC e Euclid 2027 Fisher) · DOI `10.5281/zenodo.24485004` | `12/12 pytest` · [![CI](https://github.com/bruno-olivaes/oscillatory-dark-energy-euclid/actions/workflows/ci.yml/badge.svg)](https://github.com/bruno-olivaes/oscillatory-dark-energy-euclid/actions/workflows/ci.yml) |
| **[`lhc-nsbi-dsi`](https://github.com/bruno-olivaes/lhc-nsbi-dsi)** | PyTorch Neural Simulation-Based Inference (`ConditionalDensityMLP`) vs. verossimilhança exata em 17.458 eventos CMS/CERN · DOI `10.5281/zenodo.24149842` | Validação cruzada `4×64` Gauss-Legendre |
| **[`bruno-olivaes.github.io`](https://github.com/bruno-olivaes/bruno-olivaes.github.io)** | Portfólio científico completo indexando 1 Monografia (45 págs.) + 11 artigos auditados com **12 DOIs CERN/Zenodo** | Site estático + PDFs atualizados |
