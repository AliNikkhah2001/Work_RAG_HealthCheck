# GPU Full Recovery Report — `20261209T101818Z-ai-gpu1`

| Field | Value |
|------|------|
| UTC | 2026-12-09T10:31:42Z |
| Host | ai-gpu1 |
| Status | **DEGRADED** |
| Mode | `compose` |
| Umbrella HEAD | 6334e4b |
| last_good | 2578997c77df60f14efb81e6160b095c67afd1c4 |
| deployed | none |
| QA | 0 / 10 chat passes |
| Health failures | 0 |

## What this run did
1. Host metadata (uptime, nvidia-smi, docker ps, df, free, journal, shutdown/reboot events)
2. ALL git commits (last 3 days, all branches, all submodules)
3. ALL shell commands run (last 3 days, bash history + journalctl)
4. ALL container logs (docker logs --timestamps --tail 5000 per container, up or down)
5. Database (PostgreSQL) logs + DVC knowledgebase logs
6. All host /tmp logs
7. Knowledgebase details (current KB, chunks, version, commit history, entity lists)
8. All builds/runs (Jenkins logs, compose logs)
9. Command/shutdown/reboot/user metadata
10. Attempted restart of last known services
11. Curl health matrix (all endpoints each service serves)
12. E2E chat QA + KB search + OpenWebUI direct test
13. Headless screenshots of all service endpoints
14. HTML dashboard

## Health matrix
```
port   service          http_code  body_preview
9000   manager          000        
8000   kb               200        
8200   guardrails       200        
8100   orchestrator     200        
3000   trace-collector  000        
3001   langfuse         000        
13000  webui            200        
8085   jenkins          200        
8088   service:8088     200        
8010   service:8010     000        
8001   service:8001     200        
8002   service:8002     200        
8003   service:8003     200        
18000  gemma            200        
18100  service:18100    200        
18200  service:18200    200        
13100  service:13100    200        
```

## E2E summary
```
random_qa_1 http=000
random_qa_2 http=000
random_qa_3 http=000
random_qa_4 http=000
random_qa_5 http=000
random_qa_6 http=000
random_qa_7 http=000
random_qa_8 http=000
random_qa_9 http=000
random_qa_10 http=000
random_qa_batch passed=0/10 seed=1796811547
qa_pass=0/10
```

## Knowledgebase details
```
=== Knowledgebase container ===
KB container: dana-stage-kb-1
--- KB container env ---
KB_EMBED_BACKEND=local
KB_EMBED_MODEL=sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
KB_RERANKER_BACKEND=openrouter
HF_HUB_CACHE=/models
KB_DB_MODE=pgvector
KB_USE_TANTIVY=false
KB_WEB_HOST=0.0.0.0
KB_EMBED_DIM=384
HF_HOME=/models
KB_OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
KB_REDIS_URL=redis://REDACTED
KB_RERANKER_DEVICE=cpu
KB_OPENROUTER_API_KEY=
KB_DB_URL=postgresql://REDACTED
KB_WEB_PORT=8000
KB_EMBED_DEVICE=cpu
KB_RERANKER_MODEL=cohere/rerank-v3.5

--- KB container processes ---
OCI runtime exec failed: exec failed: unable to start container process: exec: "ps": executable file not found in $PATH

=== KB search API health ===
{}

=== KB search test (sample query) ===
{}

=== KB document count / chunks ===
stats endpoint unavailable

documents endpoint unavailable

=== KB version from git ===
KB is not a git checkout

=== KB entity lists ===
no entity_lists dir
no data dir
```

## Screenshots
- ![](gemma-docs.png)
- ![](guard-docs.png)
- ![](jenkins-login.png)
- ![](jenkins-status.png)
- ![](kb-manager-docs.png)
- ![](orch-docs.png)
- ![](webui-alt.png)

## Post-restart processes
```
root        6428  0.6  0.0  58280 49048 ?        Ss   10:16   0:00 python -m uvicorn app:app --host 0.0.0.0 --port 3000
root        6447  9.4  0.0 2242136 330952 ?      Ssl  10:16   0:13 /usr/local/bin/python3 -m uvicorn open_webui.main:app --host 0.0.0.0 --port 8080 --forwarded-allow-ips * --workers 1 --ws-per-message-deflate true
root        6602  0.5  0.0  58300 49256 ?        Ss   10:16   0:00 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999         6674  0.0  0.0 220368 29368 ?        Ss   10:16   0:00 postgres
999         6681  0.2  0.0 17247808 366892 ?     Ss   10:16   0:00 postgres
999         6714  0.0  0.0 220368 29328 ?        Ss   10:16   0:00 postgres
root        6750  0.0  0.0   2564  1420 ?        Ss   10:16   0:00 /usr/bin/tini -- /usr/local/bin/jenkins.sh
999         7525  0.0  0.0 17247940 6184 ?       Ss   10:16   0:00 postgres: checkpointer 
999         7526  0.1  0.0 17247964 137460 ?     Ss   10:16   0:00 postgres: background writer 
999         7528  0.0  0.0 17247808 22692 ?      Ss   10:16   0:00 postgres: walwriter 
999         7529  0.0  0.0 17249404 9384 ?       Ss   10:16   0:00 postgres: autovacuum launcher 
999         7530  0.0  0.0 17249392 8504 ?       Ss   10:16   0:00 postgres: logical replication launcher 
root        7709 17.9  0.0 42853848 597012 ?     Sl   10:16   0:25 java -Duser.home=/var/jenkins_home -Djenkins.install.runSetupWizard=false -Djenkins.model.Jenkins.slaveAgentPort=50000 -Dhudson.lifecycle=hudson.lifecycle.ExitLifecycle -jar /usr/share/jenkins/jenkins.war
999         7937  0.0  0.0 220500  6196 ?        Ss   10:16   0:00 postgres: checkpointer 
999         7938  0.0  0.0 220524  7352 ?        Ss   10:16   0:00 postgres: background writer 
999         7942  0.0  0.0 220368 10288 ?        Ss   10:16   0:00 postgres: walwriter 
999         7943  0.0  0.0 221964  9244 ?        Ss   10:16   0:00 postgres: autovacuum launcher 
999         7945  0.0  0.0 221952  8332 ?        Ss   10:16   0:00 postgres: logical replication launcher 
999         8128  0.0  0.0 220500  6116 ?        Ss   10:16   0:00 postgres: checkpointer 
999         8129  0.0  0.0 220524  7248 ?        Ss   10:16   0:00 postgres: background writer 
999         8131  0.0  0.0 220368 10256 ?        Ss   10:16   0:00 postgres: walwriter 
999         8132  0.0  0.0 221964  9040 ?        Ss   10:16   0:00 postgres: autovacuum launcher 
999         8133  0.0  0.0 221952  8564 ?        Ss   10:16   0:00 postgres: logical replication launcher 
999         8397  0.0  0.0 225728 19972 ?        Ss   10:16   0:00 postgres: postgres kb_manager 172.30.101.7(60606) idle
```

## How to re-run
```bash
DANA_HOST_REPO=/splunk-data/production/Work_Credit-RAG_Phase1 bash /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/scripts/gpu_full_recover_report.sh
```

Artifacts live under `docs/ops/gpu-recover-reports/20261209T101818Z-ai-gpu1/` in Work_RAG-Server-Setup.
