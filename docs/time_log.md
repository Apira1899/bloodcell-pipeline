# Time log – team `bcellaj`

One line per work session. Durations marked ≈ are approximate and confirmed by each member. **Each member checks their own lines.**

| Date | Member | Task | Duration | Blocker / note |
|---|---|---|---|---|
| 20/11/2026 | Apiramy | Read the subject, choose the use case (BloodMNIST blood-cell classification), plan the team split | 0 h 45 | – |
| 20/11/2026 | Apiramy | Training notebook on Colab: baselines, small CNN, ResNet-18 fine-tuning, ONNX export, metrics | 1 h 15 | – |
| 20/11/2026 | Apiramy | FastAPI inference API, pytest tests, multi-stage Dockerfile; GitHub repo + `ci.yml` (GHCR) | 1 h 00 | GHCR package private by default → made public |
| 20/11/2026 | Apiramy | Region checks (policy + Flex Consumption), resource group, Cosmos DB Free Tier (CLI), storage, queues, Log Analytics + App Insights | 1 h 00 | Cloud Shell lost variables after each disconnection |
| 20/11/2026 | Apiramy | Container Apps environment + API deployment (0→2 replicas), probes, internet test | 0 h 45 | Placeholder left in image name (`ghcr.io//…`) |
| 20/11/2026 | Apiramy | Function App (Flex), managed identity + role assignments, settings, code deployment, Event Grid subscription, tests valid / invalid / poison | 1 h 15 | Remote build failed: `azure-functions==2.4.0` needs Python 3.13 → pinned 1.26.0 |
| 24/11/2026 | Apiramy | Dashboard (`$web` + Chart.js) and CORS | 0 h 30 | – |
| 24/11/2026 | Apiramy | Fix red CI (ruff UP017), `deploy.yml` with OIDC, `production` environment + reviewer | 1 h 00 | `AADSTS700213`: GitHub subject now contains owner/repo IDs → new federated credential |
| 24/11/2026 | Apiramy | Budget $25 (20/50/80 %), traffic generation, 3 KQL queries + screenshots | 0 h 30 | A budget `budget-dscc` already existed → `budget-bcellaj` on the resource group |
| 24/11/2026 | Apiramy | Alert (action group + log alert), deliberate trigger, email verification | 1 h 00 | Hidden CLI extension prompt; email receivers must be verified (OTP) |
| 24/11/2026 | Apiramy | README, screenshots, documentation | 0 h 45 | – |
| 26/11/2026 | UDAIYAKUMAR Rajarethinam | Project report: structure, sections 1–5, screenshots | ≈ 2 h 00 | Report too long (23 pages) → cut to 10 |
| 30/11/2026 | UDAIYAKUMAR Rajarethinam | README review: team section, problems table, links | ≈ 1 h 30 | – |
| 27/11/2026 | THAPASURAMAN Thavamani | Presentation: outline, slide design, screenshots | ≈ 2 h 00 | – |
| 30/11/2026 | THAPASURAMAN Thavamani | Presentation redesign to 12 step-by-step slides | ≈ 1 h 30 | Too many general slides → focused on what we did |
| 01/12/2026 | BALASUNDRAM Nandaa | Demo video: script and rehearsal of the live demo | ≈ 1 h 00 | – |
| _dd/12_ | BALASUNDRAM Nandaa | Demo video: recording and editing (5 min) | ≈ 2 h 00 (planned) | – |
| _D15_ | _member_ | Cost report: actual cost in Cost Management | _h_ | – |
| _defence_ | All | Video recording + defence rehearsal | _h_ | – |
| _defence + 1_ | Apiramy | Clean-up (`az group delete`) + proofs | _h_ | – |

## Total per member

| Member | Total |
|---|---|
| JEYAHARAN Apiramy | 9 h 45 (to date) |
| UDAIYAKUMAR Rajarethinam | ≈ 2 h 30 |
| THAPASURAMAN Thavamani | ≈ 1 h 30 |
| BALASUNDRAM Nandaa | ≈ 1 h 00 (incl. planned recording) |
| **Team** | ≈ 14 h 45 |