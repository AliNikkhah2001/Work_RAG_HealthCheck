# GPU Full Recovery Report — `20261202T091709Z-ai-gpu1`

| Field | Value |
|------|------|
| UTC | 2026-12-02T09:35:39Z |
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
random_qa_batch passed=0/10 seed=1796203085
qa_pass=0/10
```

## Knowledgebase details
```
=== Knowledgebase container ===
KB container: dana-prod-kb-1
--- KB container env ---
KB_USE_TANTIVY=true
KB_WEB_HOST=0.0.0.0
KB_WEB_PORT=8000
KB_EMBED_DIM=384
KB_EMBED_DEVICE=cuda:0
KB_RERANKER_MODEL=/opt/dana-hf-cache/models--BAAI--bge-reranker-v2-m3/snapshots/953dc6f6f85a1b2dbfca4c34a2796e7dde08d41e
KB_DB_URL=postgresql://REDACTED
KB_REDIS_URL=redis://REDACTED
HF_HOME=/models
KB_DB_MODE=pgvector
KB_EMBED_MODEL=/opt/dana-hf-cache/models--sentence-transformers--paraphrase-multilingual-MiniLM-L12-v2/snapshots/e8f8c211226b894fcb81acc59f3b34ba3efd5f42
KB_OPENROUTER_API_KEY=
KB_EMBED_BACKEND=local
KB_RERANKER_BACKEND=local
KB_RERANKER_DEVICE=cuda:0
KB_OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

--- KB container processes ---
OCI runtime exec failed: exec failed: unable to start container process: exec: "ps": executable file not found in $PATH

=== KB search API health ===
{
    "status": "degraded",
    "db_mode": "pgvector",
    "db_driver": "asyncpg",
    "db_url": "postgres:5432/kb_manager",
    "db_ok": true,
    "doc_count": 21,
    "chunk_count": 1319,
    "reranker_ok": false,
    "embed_backend": "local",
    "reranker_backend": "local",
    "reranker_model": "/opt/dana-hf-cache/models--BAAI--bge-reranker-v2-m3/snapshots/953dc6f6f85a1b2dbfca4c34a2796e7dde08d41e",
    "reranker_error": "Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx",
    "dense_ok": false,
    "llm_upstream_mode": "self_hosted",
    "error": null
}

=== KB search test (sample query) ===
{
    "error": "Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx",
    "retrieval_failed": true,
    "reranker_failed": false,
    "traceback": "Traceback (most recent call last):\n  File \"/app/kb_manager/web/routes/search.py\", line 1339, in search_api\n    steps = await search_knowledge_base(query, top_k, keyword_boost=keyword_boost, filter_path=filter_path)\n            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/app/kb_manager/web/routes/search.py\", line 679, in search_knowledge_base\n    chunk_data, bm25_pair, dense, reranker, hyde = await _get_index()\n                                                   ^^^^^^^^^^^^^^^^^^\n  File \"/app/kb_manager/web/routes/search.py\", line 639, in _get_index\n    chunk_data, bm25, dense, reranker, hyde = await _build_index()\n                                              ^^^^^^^^^^^^^^^^^^^^\n  File \"/app/kb_manager/web/routes/search.py\", line 534, in _build_index\n    dense = load_or_build(\n            ^^^^^^^^^^^^^^\n  File \"/app/kb_manager/dense.py\", line 424, in load_or_build\n    index.build(ids, texts, titles, headings, chunk_types)\n  File \"/app/kb_manager/dense.py\", line 275, in build\n    vecs = self._encode(texts_to_embed)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/app/kb_manager/dense.py\", line 191, in _encode\n    model = self._ensure_model()\n            ^^^^^^^^^^^^^^^^^^^^\n  File \"/app/kb_manager/dense.py\", line 113, in _ensure_model\n    self._model = SentenceTransformer(\n                  ^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/local/lib/python3.11/site-packages/sentence_transformers/util/decorators.py\", line 46, in wrapper\n    return func(*args, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/local/lib/python3.11/site-packages/sentence_transformers/sentence_transformer/model.py\", line 207, in __init__\n    super().__init__(\n  File \"/usr/local/lib/python3.11/site-packages/sentence_transformers/base/model.py\", line 325, in __init__\n    self.to(device)\n  File \"/usr/local/lib/python3.11/site-packages/sentence_transformers/base/model.py\", line 1781, in to\n    result = super().to(*args, **kwargs)\n             ^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py\", line 1392, in to\n    return self._apply(convert)\n           ^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/local/lib/python3.11/site-packages/sentence_transformers/base/model.py\", line 1809, in _apply\n    return super()._apply(*args, **kwargs)\n           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^\n  File \"/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py\", line 933, in _apply\n    module._apply(fn)\n  File \"/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py\", line 933, in _apply\n    module._apply(fn)\n  File \"/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py\", line 933, in _apply\n    module._apply(fn)\n  [Previous line repeated 1 more time]\n  File \"/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py\", line 966, in _apply\n    param_applied = fn(param)\n                    ^^^^^^^^^\n  File \"/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py\", line 1374, in convert\n    return t.to(\n           ^^^^^\n  File \"/usr/local/lib/python3.11/site-packages/torch/cuda/__init__.py\", line 616, in _lazy_init\n    torch._C._cuda_init()\nRuntimeError: Found no NVIDIA driver on your system. Please check that you have an NVIDIA GPU and installed a driver from http://www.nvidia.com/Download/index.aspx\n"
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
                <li><a href="/ingestion" class="nav-link ">Ingestion Suite</a></li>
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
root        4034  0.2  0.0  58284 49196 ?        Ss   Dec01   4:00 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999         4620  0.0  0.0 17247808 367312 ?     Ss   Dec01   0:06 postgres
999         4970  0.0  0.0 220368 29564 ?        Ss   Dec01   0:30 postgres
root        4982  0.0  0.0   2564  1424 ?        Ss   Dec01   0:05 /usr/bin/tini -- /usr/local/bin/jenkins.sh
root        5041  0.8  0.0 3816748 355328 ?      Ssl  Dec01  13:26 /usr/local/bin/python3 -m uvicorn open_webui.main:app --host 0.0.0.0 --port 8080 --forwarded-allow-ips * --workers 1 --ws-per-message-deflate true
root        5974  0.5  0.1 42801364 1140812 ?    Sl   Dec01   7:49 java -Duser.home=/var/jenkins_home -Djenkins.install.runSetupWizard=false -Djenkins.model.Jenkins.slaveAgentPort=50000 -Dhudson.lifecycle=hudson.lifecycle.ExitLifecycle -jar /usr/share/jenkins/jenkins.war
999         5999  0.0  0.0 17247940 139044 ?     Ss   Dec01   0:00 postgres: checkpointer 
999         6000  0.0  0.0 17247964 137392 ?     Ss   Dec01   0:01 postgres: background writer 
999         6002  0.0  0.0 17247808 22604 ?      Ss   Dec01   0:01 postgres: walwriter 
999         6003  0.0  0.0 17249404 9112 ?       Ss   Dec01   0:01 postgres: autovacuum launcher 
999         6004  0.0  0.0 17249392 8252 ?       Ss   Dec01   0:00 postgres: logical replication launcher 
999         6326  0.0  0.0 220500  8908 ?        Ss   Dec01   0:00 postgres: checkpointer 
999         6327  0.0  0.0 220524  7336 ?        Ss   Dec01   0:01 postgres: background writer 
999         6329  0.0  0.0 220368 10296 ?        Ss   Dec01   0:01 postgres: walwriter 
999         6330  0.0  0.0 221964  9060 ?        Ss   Dec01   0:02 postgres: autovacuum launcher 
999         6331  0.0  0.0 221952  8248 ?        Ss   Dec01   0:00 postgres: logical replication launcher 
999         6534  0.0  0.0 225728 19804 ?        Ss   Dec01   0:06 postgres: postgres kb_manager 172.30.101.5(52014) idle
root      714577  0.2  0.0  59288 50924 ?        Ss   Dec01   3:18 python -m uvicorn app:app --host 0.0.0.0 --port 3000
999       714580  0.0  0.0 220368 29348 ?        Ss   Dec01   0:25 postgres
999       714917  0.0  0.0 220500 16616 ?        Ss   Dec01   0:00 postgres: checkpointer 
999       714920  0.0  0.0 220524  7536 ?        Ss   Dec01   0:00 postgres: background writer 
999       714926  0.0  0.0 220368 10348 ?        Ss   Dec01   0:01 postgres: walwriter 
999       714928  0.0  0.0 221964  8992 ?        Ss   Dec01   0:01 postgres: autovacuum launcher 
999       714929  0.0  0.0 221952  8452 ?        Ss   Dec01   0:00 postgres: logical replication launcher 
root     3239316  1.4  0.0 3179944 373456 ?      Ssl  08:30   0:39 /usr/local/bin/python3 -m uvicorn open_webui.main:app --host 0.0.0.0 --port 8080 --forwarded-allow-ips * --workers 1 --ws-per-message-deflate true
999      3344413  0.1  0.0 225932 29320 ?        Ss   09:17   0:00 postgres: postgres kb_manager 172.30.110.6(55106) idle
```

## How to re-run
```bash
DANA_HOST_REPO=/splunk-data/production/Work_Credit-RAG_Phase1 bash /splunk-data/production/Work_Credit-RAG_Phase1/components/server-setup/scripts/gpu_full_recover_report.sh
```

Artifacts live under `docs/ops/gpu-recover-reports/20261202T091709Z-ai-gpu1/` in Work_RAG-Server-Setup.
