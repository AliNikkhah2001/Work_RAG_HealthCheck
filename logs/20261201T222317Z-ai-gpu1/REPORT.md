# GPU Full Recovery Report — `20261201T222317Z-ai-gpu1`

| Field | Value |
|------|------|
| UTC | 2026-12-01T22:43:50Z |
| Host | ai-gpu1 |
| Status | **DEGRADED** |
| Mode | `compose` |
| Umbrella HEAD | 2578997 |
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
random_qa_batch passed=0/10 seed=1796163840
qa_pass=0/10
```

## Knowledgebase details
```
=== Knowledgebase container ===
KB container: dana-prod-kb-1
--- KB container env ---
KB_RERANKER_BACKEND=local
KB_OPENROUTER_API_KEY=
KB_USE_TANTIVY=true
HF_HUB_CACHE=/models
KB_EMBED_DEVICE=cuda:0
KB_DB_MODE=pgvector
KB_REDIS_URL=redis://REDACTED
KB_OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
KB_DB_URL=postgresql://REDACTED
KB_EMBED_DIM=384
HF_HOME=/models
KB_EMBED_BACKEND=local
KB_RERANKER_DEVICE=cuda:0
KB_EMBED_MODEL=sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
KB_RERANKER_MODEL=BAAI/bge-reranker-v2-m3
KB_WEB_PORT=8000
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
    "doc_count": 0,
    "chunk_count": 0,
    "reranker_ok": false,
    "embed_backend": "local",
    "reranker_backend": "local",
    "reranker_model": "BAAI/bge-reranker-v2-m3",
    "reranker_error": "tantivy not installed (pip install tantivy)",
    "dense_ok": false,
    "llm_upstream_mode": "self_hosted",
    "error": null
}

=== KB search test (sample query) ===
{
    "error": "tantivy not installed (pip install tantivy)",
    "retrieval_failed": true,
    "reranker_failed": false,
    "traceback": "Traceback (most recent call last):\n  File \"/app/kb_manager/web/routes/search.py\", line 1385, in search_api\n    steps = await search_knowledge_base(query, top_k, keyword_boost=keyword_boost, filter_path=filter_path)\n            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/app/kb_manager/web/routes/search.py\", line 676, in search_knowledge_base\n    chunk_data, bm25_pair, dense, reranker, hyde = await _get_index()\n                                                   ^^^^^^^^^^^^^^^^^^\n  File \"/app/kb_manager/web/routes/search.py\", line 636, in _get_index\n    chunk_data, bm25, dense, reranker, hyde = await _build_index()\n                                              ^^^^^^^^^^^^^^^^^^^^\n  File \"/app/kb_manager/web/routes/search.py\", line 492, in _build_index\n    bm25_content = TantivyBM25()  # type: ignore\n                   ^^^^^^^^^^^^^\n  File \"/app/kb_manager/tantivy_bm25.py\", line 107, in __init__\n    raise ImportError(\"tantivy not installed (pip install tantivy)\")\nImportError: tantivy not installed (pip install tantivy)\n"
}

=== KB document count / chunks ===
{"detail":"Not Found"}
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Documents - KB Manager</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;700&family=IBM+Plex+Sans+Arabic:wght@300;400;500&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="/static/style.css">
    <script src="/static/lib/chart.umd.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js" onerror="console.warn('CDN Chart.js failed, using local stub')"></script>
    <script>if(typeof Chart==='undefined'){window.Chart=function(){return{update:function(){},data:{datasets:[]}}};window.Chart.register=function(){};console.warn('Chart.js not loaded, using stub - charts disabled');}</script>
</head>
<body>
    <div class="app-layout">
        <nav class="sidebar">
            <div class="sidebar-header">
                <h2>KB Manager</h2>
                <p class="subtitle">Knowledge Base Management System</p>
            </div>
            <ul class="nav-menu">
                <li><a href="/" class="nav-link ">Dashboard</a></li>
                <li><a href="/documents" class="nav-link active">Documents</a></li>
                <li><a href="/chunks" class="nav-link ">Chunks</a></li>
                <li><a href="/pipeline" class="nav-link ">Pipeline</a></li>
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
root        4034  0.2  0.0  58284 49196 ?        Ss   08:02   2:17 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999         4620  0.0  0.0 17247808 367312 ?     Ss   08:02   0:03 postgres
999         4970  0.0  0.0 220368 29564 ?        Ss   08:02   0:17 postgres
root        4982  0.0  0.0   2564  1424 ?        Ss   08:02   0:03 /usr/bin/tini -- /usr/local/bin/jenkins.sh
root        5041  0.8  0.0 3300512 354008 ?      Ssl  08:02   7:37 /usr/local/bin/python3 -m uvicorn open_webui.main:app --host 0.0.0.0 --port 8080 --forwarded-allow-ips * --workers 1 --ws-per-message-deflate true
root        5974  0.5  0.0 42786400 727008 ?     Sl   08:02   4:27 java -Duser.home=/var/jenkins_home -Djenkins.install.runSetupWizard=false -Djenkins.model.Jenkins.slaveAgentPort=50000 -Dhudson.lifecycle=hudson.lifecycle.ExitLifecycle -jar /usr/share/jenkins/jenkins.war
999         5999  0.0  0.0 17247940 139044 ?     Ss   08:02   0:00 postgres: checkpointer 
999         6000  0.0  0.0 17247964 137392 ?     Ss   08:02   0:00 postgres: background writer 
999         6002  0.0  0.0 17247808 22604 ?      Ss   08:02   0:00 postgres: walwriter 
999         6003  0.0  0.0 17249404 9112 ?       Ss   08:02   0:00 postgres: autovacuum launcher 
999         6004  0.0  0.0 17249392 8252 ?       Ss   08:02   0:00 postgres: logical replication launcher 
999         6326  0.0  0.0 220500  8908 ?        Ss   08:02   0:00 postgres: checkpointer 
999         6327  0.0  0.0 220524  7336 ?        Ss   08:02   0:00 postgres: background writer 
999         6329  0.0  0.0 220368 10296 ?        Ss   08:02   0:00 postgres: walwriter 
999         6330  0.0  0.0 221964  9060 ?        Ss   08:02   0:01 postgres: autovacuum launcher 
999         6331  0.0  0.0 221952  8248 ?        Ss   08:02   0:00 postgres: logical replication launcher 
999         6534  0.0  0.0 225728 19804 ?        Ss   08:02   0:03 postgres: postgres kb_manager 172.30.101.5(52014) idle
root      714577  0.2  0.0  59288 50924 ?        Ss   13:22   1:31 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999       714580  0.0  0.0 220368 29348 ?        Ss   13:22   0:11 postgres
999       714917  0.0  0.0 220500  8696 ?        Ss   13:22   0:00 postgres: checkpointer 
999       714920  0.0  0.0 220524  7256 ?        Ss   13:22   0:00 postgres: background writer 
999       714926  0.0  0.0 220368 10268 ?        Ss   13:22   0:00 postgres: walwriter 
999       714928  0.0  0.0 221964  8992 ?        Ss   13:22   0:00 postgres: autovacuum launcher 
999       714929  0.0  0.0 221952  8452 ?        Ss   13:22   0:00 postgres: logical replication launcher 
999       716209  0.0  0.0 225736 20164 ?        Ss   13:22   0:01 postgres: postgres kb_manager 172.30.110.6(52536) idle
root      717364  1.0  0.0 3980240 371780 ?      Ssl  13:22   5:37 /usr/local/bin/python3 -m uvicorn open_webui.main:app --host 0.0.0.0 --port 8080 --forwarded-allow-ips * --workers 1 --ws-per-message-deflate true
999      1233085  0.0  0.0 225680 19792 ?        Ss   17:22   0:00 postgres: postgres kb_manager 172.30.110.6(53848) idle
root     1891985  2.0  0.0  21912 14644 ?        SN   22:23   0:00 python3 /splunk-data/production/Work_Credit-RAG_Phase1/scripts/monitor/shoot_gallery.py --out /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/docs/ops/gpu-recover-reports/20261201T221911Z-ai-gpu1/screenshots --delay 10 --jenkins-pass-file /splunk-data/production/.jenkins-admin-pass
root     1892089 11.8  0.0  42024 31816 ?        SN   22:23   0:00 /opt/dana-playwright/bin/python -c  import sys, time from playwright.sync_api import sync_playwright url, out, settle, kind, user, password, wait_sel, wemail, wpass = sys.argv[1:10] settle = float(settle) with sync_playwright() as p:     browser = p.chromium.launch(args=["--no-sandbox", "--disable-gpu"])     page = browser.new_page(viewport={"width": 1400, "height": 900})     page.goto(url, wait_until="domcontentloaded", timeout=90000)     # Wait for UI chrome (Swagger / WebUI / Jenkins) — avoid blank SPA shells     for sel in [s.strip() for s in wait_sel.split(",") if s.strip()]:         try:             page.wait_for_selector(sel, timeout=20000, state="visible")             break         except Exception:             continue     try:         page.wait_for_load_state("networkidle", timeout=20000)     except Exception:         pass      if kind == "login_jenkins" and user and password:         try:             if page.locator("#j_username").count():                 page.fill("#j_username", user)                 page.fill("input[name='j_password']", password)                 page.click("button[type=submit], input[type=submit]")             elif page.locator("input[name='j_username']").count():                 page.fill("input[name='j_username']", user)                 page.fill("input[name='j_password']", password)                 page.keyboard.press("Enter")             page.wait_for_load_state("networkidle", timeout=30000)             page.goto(url.split("/login")[0].rstrip("/") + "/", wait_until="domcontentloaded", timeout=30000)             page.wait_for_selector("#main-panel, .dashboard, a.model-link, .jenkins-button", timeout=20000)         except Exception as e:             sys.stderr.write(f"jenkins login warn: {e}\n")      if kind == "webui" and wemail and wpass:         # Optional sign-in when landing on auth form         try:             if page.locator("input[type='email'], input[name='email']").count():                 page.fill("input[type='email'], input[name='email']", wemail)                 page.fill("input[type='password']", wpass)                 page.click("button[type='submit']")                 page.wait_for_load_state("networkidle", timeout=30000)         except Exception as e:             sys.stderr.write(f"webui login warn: {e}\n")      if kind == "swagger":         try:             page.wait_for_selector(".opblock, .swagger-ui .info, .information-container", timeout=25000)         except Exception:             pass      time.sleep(settle)     # Reject near-empty captures (raw JSON /health is typically tiny + white)     page.screenshot(path=out, full_page=True)     browser.close()  http://127.0.0.1:8085/login /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/docs/ops/gpu-recover-reports/20261201T221911Z-ai-gpu1/screenshots/jenkins-status.png 10.0 login_jenkins admin eLX3Qyz6Td2vNg2QzWrG #j_username, input[name='j_username'], #main-panel, .jenkins-button
root     1892219  133  0.0   2584  1684 ?        Ss   22:23   0:00 /bin/sh -c pg_isready -U postgres
```

## How to re-run
```bash
DANA_HOST_REPO=/splunk-data/production/Work_Credit-RAG_Phase1 bash /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/scripts/gpu_full_recover_report.sh
```

Artifacts live under `docs/ops/gpu-recover-reports/20261201T222317Z-ai-gpu1/` in Work_RAG-Server-Setup.
