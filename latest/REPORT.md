# GPU Full Recovery Report — `20261205T005345Z-ai-gpu1`

| Field | Value |
|------|------|
| UTC | 2026-12-05T01:13:31Z |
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
random_qa_batch passed=10/10 seed=1796432071
qa_pass=10/10
```

## Knowledgebase details
```
=== Knowledgebase container ===
KB container: dana-prod-kb-1
--- KB container env ---
KB_OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
KB_EMBED_MODEL=/opt/dana-hf-cache/models--sentence-transformers--paraphrase-multilingual-MiniLM-L12-v2/snapshots/e8f8c211226b894fcb81acc59f3b34ba3efd5f42
KB_RERANKER_DEVICE=cuda:0
KB_DB_MODE=pgvector
KB_REDIS_URL=redis://REDACTED
KB_USE_TANTIVY=true
KB_RERANKER_BACKEND=local
KB_OPENROUTER_API_KEY=
KB_WEB_PORT=8000
KB_DB_URL=postgresql://REDACTED
KB_EMBED_BACKEND=local
KB_EMBED_DIM=384
KB_EMBED_DEVICE=cuda:0
KB_RERANKER_MODEL=/opt/dana-hf-cache/models--BAAI--bge-reranker-v2-m3/snapshots/953dc6f6f85a1b2dbfca4c34a2796e7dde08d41e
KB_WEB_HOST=0.0.0.0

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
        {
            "chunk_id": "74b21260-ee67-4006-aef3-a9b07cf38e08",
```

## Screenshots
- ![](gemma-docs.png)
- ![](guard-docs.png)
- ![](jenkins-login.png)
- ![](jenkins-status.png)
- ![](kb-manager-docs.png)
- ![](kb-manager-redoc.png)
- ![](orch-docs.png)
- ![](webui-alt.png)
- ![](webui-main.png)
- ![](webui-stage.png)

## Post-restart processes
```
root        4034  0.2  0.0  58284 56436 ?        Ss   Dec01  13:54 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999         4620  0.0  0.0 17247808 409496 ?     Ss   Dec01   0:20 postgres
999         4970  0.0  0.0 220368 71932 ?        Ss   Dec01   1:54 postgres
root        4982  0.0  0.0   2564  2268 ?        Ss   Dec01   0:18 /usr/bin/tini -- /usr/local/bin/jenkins.sh
root        5041  0.8  0.0 5440212 415612 ?      Ssl  Dec01  45:30 /usr/local/bin/python3 -m uvicorn open_webui.main:app --host 0.0.0.0 --port 8080 --forwarded-allow-ips * --workers 1 --ws-per-message-deflate true
root        5974  0.3  0.1 42800340 1125876 ?    Sl   Dec01  19:30 java -Duser.home=/var/jenkins_home -Djenkins.install.runSetupWizard=false -Djenkins.model.Jenkins.slaveAgentPort=50000 -Dhudson.lifecycle=hudson.lifecycle.ExitLifecycle -jar /usr/share/jenkins/jenkins.war
999         5999  0.0  0.0 17247940 192628 ?     Ss   Dec01   0:00 postgres: checkpointer 
999         6000  0.0  0.0 17247964 192304 ?     Ss   Dec01   0:04 postgres: background writer 
999         6002  0.0  0.0 17247808 77460 ?      Ss   Dec01   0:04 postgres: walwriter 
999         6003  0.0  0.0 17249404 62076 ?      Ss   Dec01   0:04 postgres: autovacuum launcher 
999         6004  0.0  0.0 17249392 61636 ?      Ss   Dec01   0:00 postgres: logical replication launcher 
999         6326  0.0  0.0 220500 62560 ?        Ss   Dec01   0:00 postgres: checkpointer 
999         6327  0.0  0.0 220524 62256 ?        Ss   Dec01   0:03 postgres: background writer 
999         6329  0.0  0.0 220368 65160 ?        Ss   Dec01   0:04 postgres: walwriter 
999         6330  0.0  0.0 221964 62008 ?        Ss   Dec01   0:07 postgres: autovacuum launcher 
999         6331  0.0  0.0 221952 61636 ?        Ss   Dec01   0:00 postgres: logical replication launcher 
999         6534  0.0  0.0 225728 68964 ?        Ss   Dec01   0:18 postgres: postgres kb_manager 172.30.101.5(52014) idle
root      714577  0.2  0.0  59288 57692 ?        Ss   Dec01  13:41 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999       714580  0.0  0.0 220368 71912 ?        Ss   Dec01   1:52 postgres
999       714917  0.0  0.0 220500 70256 ?        Ss   Dec01   0:00 postgres: checkpointer 
999       714920  0.0  0.0 220524 62408 ?        Ss   Dec01   0:03 postgres: background writer 
999       714926  0.0  0.0 220368 65192 ?        Ss   Dec01   0:04 postgres: walwriter 
999       714928  0.0  0.0 221964 61992 ?        Ss   Dec01   0:06 postgres: autovacuum launcher 
999       714929  0.0  0.0 221952 61696 ?        Ss   Dec01   0:00 postgres: logical replication launcher 
root     2936245  0.2  0.0  37572 24800 ?        SN   00:46   0:01 python3 /splunk-data/production/Work_Credit-RAG_Phase1/scripts/monitor/shoot_gallery.py --out /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/docs/ops/gpu-recover-reports/20261205T004033Z-ai-gpu1/screenshots --delay 10 --jenkins-pass-file /splunk-data/production/.jenkins-admin-pass
root     2949697  0.1  0.0  42028 32048 ?        SN   00:52   0:00 /opt/dana-playwright/bin/python -c  import sys, time from playwright.sync_api import sync_playwright url, out, settle, kind, user, password, wait_sel, wemail, wpass = sys.argv[1:10] settle = float(settle) with sync_playwright() as p:     browser = p.chromium.launch(args=["--no-sandbox", "--disable-gpu"])     page = browser.new_page(viewport={"width": 1400, "height": 900})     page.goto(url, wait_until="domcontentloaded", timeout=90000)     # Wait for UI chrome (Swagger / WebUI / Jenkins) — avoid blank SPA shells     for sel in [s.strip() for s in wait_sel.split(",") if s.strip()]:         try:             page.wait_for_selector(sel, timeout=20000, state="visible")             break         except Exception:             continue     try:         page.wait_for_load_state("networkidle", timeout=20000)     except Exception:         pass      if kind == "login_jenkins" and user and password:         try:             if page.locator("#j_username").count():                 page.fill("#j_username", user)                 page.fill("input[name='j_password']", password)                 page.click("button[type=submit], input[type=submit]")             elif page.locator("input[name='j_username']").count():                 page.fill("input[name='j_username']", user)                 page.fill("input[name='j_password']", password)                 page.keyboard.press("Enter")             page.wait_for_load_state("networkidle", timeout=30000)             page.goto(url.split("/login")[0].rstrip("/") + "/", wait_until="domcontentloaded", timeout=30000)             page.wait_for_selector("#main-panel, .dashboard, a.model-link, .jenkins-button", timeout=20000)         except Exception as e:             sys.stderr.write(f"jenkins login warn: {e}\n")      if kind == "webui" and wemail and wpass:         # Optional sign-in when landing on auth form         try:             if page.locator("input[type='email'], input[name='email']").count():                 page.fill("input[type='email'], input[name='email']", wemail)                 page.fill("input[type='password']", wpass)                 page.click("button[type='submit']")                 page.wait_for_load_state("networkidle", timeout=30000)         except Exception as e:             sys.stderr.write(f"webui login warn: {e}\n")      if kind == "swagger":         try:             page.wait_for_selector(".opblock, .swagger-ui .info, .information-container", timeout=25000)         except Exception:             pass      time.sleep(settle)     # Reject near-empty captures (raw JSON /health is typically tiny + white)     page.screenshot(path=out, full_page=True)     browser.close()  http://127.0.0.1:8100/docs /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/docs/ops/gpu-recover-reports/20261205T004033Z-ai-gpu1/screenshots/orch-docs.png 10.0 swagger   .swagger-ui, .opblock, #swagger-ui
root     3239316  0.9  0.0 5524480 436368 ?      Ssl  Dec02  36:59 /usr/local/bin/python3 -m uvicorn open_webui.main:app --host 0.0.0.0 --port 8080 --forwarded-allow-ips * --workers 1 --ws-per-message-deflate true
999      3504080  0.0  0.0 225920 76384 ?        Ss   Dec02   1:30 postgres: postgres kb_manager 172.30.110.6(43500) idle
999      3522152  0.0  0.0 228556 78904 ?        Ss   Dec02   1:24 postgres: postgres kb_manager 172.30.110.6(35846) idle
999      3956597  0.0  0.0 222592 16512 ?        Ss   Dec03   0:03 postgres: postgres kb_manager 172.30.101.5(37300) idle
```

## How to re-run
```bash
DANA_HOST_REPO=/splunk-data/production/Work_Credit-RAG_Phase1 bash /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/scripts/gpu_full_recover_report.sh
```

Artifacts live under `docs/ops/gpu-recover-reports/20261205T005345Z-ai-gpu1/` in Work_RAG-Server-Setup.
