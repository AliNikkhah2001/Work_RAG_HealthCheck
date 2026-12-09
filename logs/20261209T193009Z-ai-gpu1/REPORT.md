# GPU Full Recovery Report — `20261209T193009Z-ai-gpu1`

| Field | Value |
|------|------|
| UTC | 2026-12-09T19:47:09Z |
| Host | ai-gpu1 |
| Status | **HEALTHY** |
| Mode | `compose` |
| Umbrella HEAD | 6334e4b |
| last_good | 2578997c77df60f14efb81e6160b095c67afd1c4 |
| deployed | none |
| QA | 10 / 10 chat passes |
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
random_qa_1 http=200
random_qa_2 http=200
random_qa_3 http=200
random_qa_4 http=200
random_qa_5 http=200
random_qa_6 http=200
random_qa_7 http=200
random_qa_8 http=200
random_qa_9 http=200
random_qa_10 http=200
random_qa_batch passed=10/10 seed=1796844665
qa_pass=10/10
```

## Knowledgebase details
```
=== Knowledgebase container ===
KB container: dana-backend-kb-1
--- KB container env ---
KB_RERANKER_BACKEND=local
NO_PROXY=localhost,127.0.0.1,kb,guardrails,orchestrator,postgres,redis,tracing,172.30.110.1
no_proxy=localhost,127.0.0.1,kb,guardrails,orchestrator,postgres,redis,tracing,172.30.110.1
KB_DB_MODE=pgvector
KB_EMBED_DEVICE=cuda:0
KB_WEB_HOST=0.0.0.0
KB_OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
KB_EMBED_DIM=384
KB_WEB_PORT=8000
KB_OPENROUTER_API_KEY=
KB_DB_URL=postgresql://REDACTED
KB_EMBED_BACKEND=local
KB_REDIS_URL=redis://REDACTED
KB_RERANKER_MODEL=/opt/dana-hf-cache/models--BAAI--bge-reranker-v2-m3/snapshots/953dc6f6f85a1b2dbfca4c34a2796e7dde08d41e
KB_RERANKER_DEVICE=cuda:0
KB_EMBED_MODEL=/opt/dana-hf-cache/models--sentence-transformers--paraphrase-multilingual-MiniLM-L12-v2/snapshots/e8f8c211226b894fcb81acc59f3b34ba3efd5f42
KB_USE_TANTIVY=true

--- KB container processes ---
OCI runtime exec failed: exec failed: unable to start container process: exec: "ps": executable file not found in $PATH

=== KB search API health ===
{
    "status": "ok",
    "db_mode": "pgvector",
    "db_driver": "asyncpg",
    "db_url": "postgres:5432/kb_manager",
    "db_ok": true,
    "doc_count": 21,
    "chunk_count": 1319,
    "reranker_ok": true,
    "embed_backend": "local",
    "reranker_backend": "local",
    "reranker_model": "/opt/dana-hf-cache/models--BAAI--bge-reranker-v2-m3/snapshots/953dc6f6f85a1b2dbfca4c34a2796e7dde08d41e",
    "reranker_error": null,
    "dense_ok": true,
    "llm_upstream_mode": "self_hosted",
    "error": null
}

=== KB search test (sample query) ===
{
    "query": "\u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc",
    "normalized_query": "\u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc",
    "tokens": [
        "\u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc",
        "\u0627\u0639\u062a",
        "\u0639\u062a\u0628",
        "\u062a\u0628\u0627",
        "\u0628\u0627\u0631",
        "\u0627\u0631\u0633",
        "\u0631\u0633\u0646",
        "\u0633\u0646\u062c",
        "\u0646\u062c\u06cc"
    ],
    "total_chunks_indexed": 1298,
    "bm25_results": [
        {
            "chunk_id": "cb143421-5868-4723-bb14-a92671cb3deb",
            "doc_id": "7468c636-f116-4967-be6e-41671e960eb7",
            "doc_title": "\u0628\u0627\u0646\u06a9 \u0633\u0648\u0627\u0644\u0627\u062a \u0627\u0641\u0631\u0627\u062f \u062f\u0631 \u0632\u0645\u06cc\u0646\u0647 \u06af\u0632\u0627\u0631\u0634 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u062a\u0633\u0647\u06cc\u0644\u0627\u062a-\u0627\u0635\u0644\u06cc",
            "heading_path": "Sheet: Sheet1",
            "folder_hierarchy": [
                "\u067e\u0627\u06cc\u06af\u0627\u0647 \u062f\u0627\u0646\u0634",
                "\u0627\u0634\u062e\u0627\u0635 \u062d\u0642\u06cc\u0642\u06cc",
                "\u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u062a\u0633\u0647\u06cc\u0644\u0627\u062a",
                "\u0628\u0627\u0646\u06a9 \u0633\u0648\u0627\u0644\u0627\u062a"
            ],
            "content_preview": "\u0633\u0648\u0627\u0644: \u0622\u06cc\u0627 \u0633\u0627\u0628\u0642\u0647 \u0633\u0641\u062a\u0647 \u062f\u0631 \u0633\u0627\u0645\u0627\u0646\u0647 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u062b\u0628\u062a \u0645\u06cc\u200c\u0634\u0648\u062f \u0648 \u0628\u0631 \u0631\u062a\u0628\u0647 \u0648 \u0627\u0645\u062a\u06cc\u0627\u0632 \u0645\u0646 \u0627\u062b\u0631 \u0645\u06cc\u200c\u06af\u0630\u0627\u0631\u062f\u061f\n\u067e\u0627\u0633\u062e \u06a9\u0648\u062a\u0627\u0647: \u062e\u06cc\u0631. \u062f\u0631 \u062d\u0627\u0644 \u062d\u0627\u0636\u0631 \u062f\u0627\u062f\u0647 \u0647\u0627\u06cc \u0645\u0631\u0628\u0648\u0637 \u0628\u0647 \u0633\u0641\u062a\u0647 \u062f\u0631 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u0627\u0641\u0631\u0627\u062f \u0648 \u0634\u0631\u06a9\u062a \u0647\u0627 \u0644\u062d\u0627\u0638 \u0646\u0645\u06cc\u200c\u0634\u0648\u062f.\n\u067e\u0627\u0633\u062e \u06a9\u0627\u0645\u0644: \u062e\u06cc\u0631. \u062f\u0631 \u062d\u0627\u0644 \u062d\u0627\u0636\u0631 \u062f\u0627\u062f\u0647 \u0647\u0627\u06cc \u0645\u0631\u0628\u0648\u0637 \u0628\u0647 \u0633\u0641\u062a\u0647 \u062f\u0631 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u0627\u0641\u0631\u0627\u062f \u0648 \u0634\u0631\u06a9\u062a \u0647\u0627 \u0644\u062d\u0627\u0638 \u0646\u0645\u06cc\u200c\u0634\u0648\u062f. \u0633\u0627\u0628\u0642\u0647 \u062a\u0633\u0647\u06cc\u0644\u0627\u062a (\u0686\u0647 \u0645\u0633\u062a\u0642\u06cc\u0645 \u0648 \u0686\u0647 \u062f\u0631 \u0646\u0642\u0634 \u0636\u0627\u0645\u0646) \u060c \u0686\u06a9\u200c\u0647\u0627\u06cc \u0628\u0631\u06af\u0634\u062a\u06cc\u060c \u0628\u062f\u0647\u06cc\u200c\u0647\u0627\u06cc \u0645\u0627\u0644\u06cc\u0627\u062a\u06cc\u060c \u0645\u062d\u06a9\u0648\u0645\u06cc\u062a \u0645\u0627\u0644\u06cc \u0648 \u0642\u0636\u0627\u06cc\u06cc \u0648 \u0635\u062f\u06a9 \u062f\u0631\u0622\u0645\u062f\u06cc \u062f\u0631 \u067e\u0627\u06cc\u06af\u0627\u0647 \u062f\u0627\u062f\u0647 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u062b\u0628\u062a \u0645\u06cc\u200c\u0634\u0648\u062f \u0648 \u0628\u0631 \u0631\u062a\u0628\u0647 \u0648 \u0627\u0645\u062a\u06cc\u0627\u0632 \u0627\u0639\u062a\u0628\u0627\u0631\u06cc \u0627\u0641\u0631\u0627\u062f \u062a\u0627\u062b\u06cc\u0631\u06af\u0630\u0627\u0631 \u0627\u0633\u062a.\n\u062f\u0633\u062a\u0647\u200c\u0628\u0646\u062f\u06cc: \u0633\u0648\u0627\u0628\u0642 \u0645\u0646\u0641\u06cc \u0648 \u0628\u062f\u0647\u06cc\u200c\u0647\u0627",
            "content": "\u0633\u0648\u0627\u0644: \u0622\u06cc\u0627 \u0633\u0627\u0628\u0642\u0647 \u0633\u0641\u062a\u0647 \u062f\u0631 \u0633\u0627\u0645\u0627\u0646\u0647 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u062b\u0628\u062a \u0645\u06cc\u200c\u0634\u0648\u062f \u0648 \u0628\u0631 \u0631\u062a\u0628\u0647 \u0648 \u0627\u0645\u062a\u06cc\u0627\u0632 \u0645\u0646 \u0627\u062b\u0631 \u0645\u06cc\u200c\u06af\u0630\u0627\u0631\u062f\u061f\n\u067e\u0627\u0633\u062e \u06a9\u0648\u062a\u0627\u0647: \u062e\u06cc\u0631. \u062f\u0631 \u062d\u0627\u0644 \u062d\u0627\u0636\u0631 \u062f\u0627\u062f\u0647 \u0647\u0627\u06cc \u0645\u0631\u0628\u0648\u0637 \u0628\u0647 \u0633\u0641\u062a\u0647 \u062f\u0631 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u0627\u0641\u0631\u0627\u062f \u0648 \u0634\u0631\u06a9\u062a \u0647\u0627 \u0644\u062d\u0627\u0638 \u0646\u0645\u06cc\u200c\u0634\u0648\u062f.\n\u067e\u0627\u0633\u062e \u06a9\u0627\u0645\u0644: \u062e\u06cc\u0631. \u062f\u0631 \u062d\u0627\u0644 \u062d\u0627\u0636\u0631 \u062f\u0627\u062f\u0647 \u0647\u0627\u06cc \u0645\u0631\u0628\u0648\u0637 \u0628\u0647 \u0633\u0641\u062a\u0647 \u062f\u0631 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u0627\u0641\u0631\u0627\u062f \u0648 \u0634\u0631\u06a9\u062a \u0647\u0627 \u0644\u062d\u0627\u0638 \u0646\u0645\u06cc\u200c\u0634\u0648\u062f. \u0633\u0627\u0628\u0642\u0647 \u062a\u0633\u0647\u06cc\u0644\u0627\u062a (\u0686\u0647 \u0645\u0633\u062a\u0642\u06cc\u0645 \u0648 \u0686\u0647 \u062f\u0631 \u0646\u0642\u0634 \u0636\u0627\u0645\u0646) \u060c \u0686\u06a9\u200c\u0647\u0627\u06cc \u0628\u0631\u06af\u0634\u062a\u06cc\u060c \u0628\u062f\u0647\u06cc\u200c\u0647\u0627\u06cc \u0645\u0627\u0644\u06cc\u0627\u062a\u06cc\u060c \u0645\u062d\u06a9\u0648\u0645\u06cc\u062a \u0645\u0627\u0644\u06cc \u0648 \u0642\u0636\u0627\u06cc\u06cc \u0648 \u0635\u062f\u06a9 \u062f\u0631\u0622\u0645\u062f\u06cc \u062f\u0631 \u067e\u0627\u06cc\u06af\u0627\u0647 \u062f\u0627\u062f\u0647 \u0627\u0639\u062a\u0628\u0627\u0631\u0633\u0646\u062c\u06cc \u062b\u0628\u062a \u0645\u06cc\u200c\u0634\u0648\u062f \u0648 \u0628\u0631 \u0631\u062a\u0628\u0647 \u0648 \u0627\u0645\u062a\u06cc\u0627\u0632 \u0627\u0639\u062a\u0628\u0627\u0631\u06cc \u0627\u0641\u0631\u0627\u062f \u062a\u0627\u062b\u06cc\u0631\u06af\u0630\u0627\u0631 \u0627\u0633\u062a.\n\u062f\u0633\u062a\u0647\u200c\u0628\u0646\u062f\u06cc: \u0633\u0648\u0627\u0628\u0642 \u0645\u0646\u0641\u06cc \u0648 \u0628\u062f\u0647\u06cc\u200c\u0647\u0627",
            "bm25_score": 76.9812,
            "semantic_score": 0.0,
            "dense_score": 0.0,
            "hybrid_score": 0.0,
            "rerank_score": 0.0,
            "ordinal": 230
        },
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
root        6428  0.2  0.0  58280 49144 ?        Ss   10:16   1:31 python -m uvicorn app:app --host 0.0.0.0 --port 3000
root        6447  0.9  0.0 3529456 353084 ?      Ssl  10:16   5:10 /usr/local/bin/python3 -m uvicorn open_webui.main:app --host 0.0.0.0 --port 8080 --forwarded-allow-ips * --workers 1 --ws-per-message-deflate true
root        6602  0.2  0.0  58484 49760 ?        Ss   10:16   1:38 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999         6674  0.0  0.0 220368 29368 ?        Ss   10:16   0:12 postgres
999         6681  0.0  0.0 17247808 366892 ?     Ss   10:16   0:02 postgres
999         6714  0.0  0.0 220368 29328 ?        Ss   10:16   0:11 postgres
root        6750  0.0  0.0   2564  1420 ?        Ss   10:16   0:01 /usr/bin/tini -- /usr/local/bin/jenkins.sh
999         7525  0.0  0.0 17247940 139036 ?     Ss   10:16   0:00 postgres: checkpointer 
999         7526  0.0  0.0 17247964 137460 ?     Ss   10:16   0:00 postgres: background writer 
999         7528  0.0  0.0 17247808 22692 ?      Ss   10:16   0:00 postgres: walwriter 
999         7529  0.0  0.0 17249404 9384 ?       Ss   10:16   0:00 postgres: autovacuum launcher 
999         7530  0.0  0.0 17249392 8504 ?       Ss   10:16   0:00 postgres: logical replication launcher 
root        7709  0.5  0.0 42851800 740676 ?     Sl   10:16   2:52 java -Duser.home=/var/jenkins_home -Djenkins.install.runSetupWizard=false -Djenkins.model.Jenkins.slaveAgentPort=50000 -Dhudson.lifecycle=hudson.lifecycle.ExitLifecycle -jar /usr/share/jenkins/jenkins.war
999         7937  0.0  0.0 220500  9628 ?        Ss   10:16   0:00 postgres: checkpointer 
999         7938  0.0  0.0 220524  7740 ?        Ss   10:16   0:00 postgres: background writer 
999         7942  0.0  0.0 220368 10352 ?        Ss   10:16   0:00 postgres: walwriter 
999         7943  0.0  0.0 221964  9244 ?        Ss   10:16   0:00 postgres: autovacuum launcher 
999         7945  0.0  0.0 221952  8332 ?        Ss   10:16   0:00 postgres: logical replication launcher 
999         8128  0.0  0.0 220500  8752 ?        Ss   10:16   0:00 postgres: checkpointer 
999         8129  0.0  0.0 220524  7248 ?        Ss   10:16   0:00 postgres: background writer 
999         8131  0.0  0.0 220368 10256 ?        Ss   10:16   0:00 postgres: walwriter 
999         8132  0.0  0.0 221964  9040 ?        Ss   10:16   0:00 postgres: autovacuum launcher 
999         8133  0.0  0.0 221952  8564 ?        Ss   10:16   0:00 postgres: logical replication launcher 
999         8397  0.0  0.0 225728 19972 ?        Ss   10:16   0:02 postgres: postgres kb_manager 172.30.101.7(60606) idle
999        18269  0.0  0.0 225920 28804 ?        Ss   10:19   0:14 postgres: postgres kb_manager 172.30.1.6(35046) idle
999       422997  0.0  0.0 225804 28476 ?        Ss   13:14   0:08 postgres: postgres kb_manager 172.30.1.6(57978) idle
999      1351456  0.2  0.0 220368 29596 ?        Ss   19:30   0:00 postgres
root     1351471  1.5  0.0  59288 50576 ?        Ss   19:30   0:00 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999      1351602  0.0  0.0 220500  6336 ?        Ss   19:30   0:00 postgres: checkpointer 
999      1351603  0.0  0.0 220524  6732 ?        Ss   19:30   0:00 postgres: background writer 
999      1351605  0.0  0.0 220368 10456 ?        Ss   19:30   0:00 postgres: walwriter 
999      1351606  0.0  0.0 221964  9472 ?        Ss   19:30   0:00 postgres: autovacuum launcher 
999      1351607  0.0  0.0 221952  8540 ?        Ss   19:30   0:00 postgres: logical replication launcher 
root     1353571 37.5  0.0   2584  1692 ?        Ss   19:31   0:00 /bin/sh -c pg_isready -U postgres
root     1353582  100  0.0  13940  9252 ?        R    19:31   0:00 /usr/bin/perl /usr/bin/pg_isready -U postgres
```

## How to re-run
```bash
DANA_HOST_REPO=/splunk-data/production/Work_Credit-RAG_Phase1 bash /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/scripts/gpu_full_recover_report.sh
```

Artifacts live under `docs/ops/gpu-recover-reports/20261209T193009Z-ai-gpu1/` in Work_RAG-Server-Setup.
