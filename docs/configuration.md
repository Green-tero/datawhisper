# DataWhisper Configuration Reference

All settings in DataWhisper can be configured via environment variables (`DW_*`) or passed directly to `DataWhisperConfig` in Python code.

---

## 1. Safety & Execution Limits (`DW_QUERY_*`, `DW_MAX_*`)

| Environment Variable | Type | Default | Description |
| -------------------- | ---- | ------- | ----------- |
| `DW_QUERY_TIMEOUT` | float | `10.0` | Hard query execution timeout in seconds before interrupting the driver. |
| `DW_MAX_ROWS` | int | `1000` | Maximum number of rows returned per query result. |
| `DW_MAX_REPAIRS` | int | `3` | Maximum SQL query repair attempts during the ReAct loop. |
| `DW_MAX_ITERATIONS` | int | `8` | Maximum ReAct agent turns per `ask` call. |
| `DW_MAX_SAMPLES` | int | `12` | Maximum sample values inspected during column profiling. |

---

## 2. Privacy & PII Scrubbing (`DW_PII_*`)

| Environment Variable | Type | Default | Description |
| -------------------- | ---- | ------- | ----------- |
| `DW_PII_ENABLED` | bool | `true` | Enables in-engine PII detection and redaction before results leave memory. |
| `DW_PII_MODE` | str | `hash` | PII redaction mode: `hash`, `mask`, `tokenize`, `redact`, `pseudonymize`, `differential_privacy`. |
| `DW_PII_HMAC_SALT` | str | fallback to `DW_PII_SALT` | Primary HMAC-SHA256 salt key. Takes precedence over `DW_PII_SALT`. |
| `DW_PII_SALT` | str | `"datawhisper-local-salt"` | Secondary salt for `hash` mode. Set a custom secret in production or CI. |
| `DW_PII_HASH_LENGTH` | int | `16` | Hex length of HMAC-SHA256 hashes/pseudonyms. |
| `DW_PII_ALLOW_COLUMNS` | list[str] | `[]` | Comma-separated list of column names exempt from automatic PII scrubbing. |
| `DW_PII_DP_EPSILON` | float | `1.0` | Privacy parameter $\epsilon$ for Laplace noise scale in `differential_privacy` mode. |
| `DW_PII_DP_DELTA` | float | `1e-5` | Relaxed differential privacy parameter $\delta$. |
| `DW_PII_DP_SENSITIVITY` | float | `1.0` | Query sensitivity bound for Laplace noise scaling. |
| `DW_PII_DP_CLAMP_MIN` | float | `None` | Optional lower clamp bound applied to numeric values in DP mode. |
| `DW_PII_DP_CLAMP_MAX` | float | `None` | Optional upper clamp bound applied to numeric values in DP mode. |
| `DW_PII_DP_SEED` | int | `None` | Optional PRNG seed for deterministic DP testing. |

---

## 3. Cost & Plan Policy (`DW_COST_*`, `DW_MAX_SCAN_ROWS`, `DW_AUTO_LIMIT`)

| Environment Variable | Type | Default | Description |
| -------------------- | ---- | ------- | ----------- |
| `DW_COST_ENABLED` | bool | `true` | Enables query planner cost gate inspection before execution. |
| `DW_MAX_SCAN_ROWS` | int | `5000000` | Maximum estimated rows scanned allowed by the query planner before rejecting execution. |
| `DW_AUTO_LIMIT` | int | `500` | Injected root `LIMIT` when `DW_FORCE_LIMIT` is enabled and a query omits `LIMIT`. |
| `DW_FORCE_LIMIT` | bool | `true` | Rewrites unbounded queries with a root `LIMIT` using `DW_AUTO_LIMIT`. |
| `DW_REJECT_CARTESIAN` | bool | `true` | Rejects unconstrained Cartesian joins (`CROSS JOIN` or missing/vacuous join predicates). |
| `DW_PLAN_FAILURE_POLICY` | str | `allow_with_budget` | Behavior when `EXPLAIN` fails: `allow_with_budget` or `reject`. |

---

## 4. Schema Graph & Hybrid Retrieval (`DW_GRAPH_*`, `DW_BM25_*`, `DW_DOMAIN_PRUNING`)

| Environment Variable | Type | Default | Description |
| -------------------- | ---- | ------- | ----------- |
| `DW_GRAPH_MAX_TABLES` | int | `6` | Maximum candidate tables selected for prompt context. |
| `DW_GRAPH_NEIGHBORS` | int | `2` | Maximum neighbor tables pulled in along foreign-key paths. |
| `DW_GRAPH_MAX_COLUMNS` | int | `12` | Maximum columns serialized per table in prompt context. |
| `DW_GRAPH_MAX_TOKENS` | int | `1500` | Token budget ceiling for serializing schema tables and foreign-key paths. |
| `DW_BM25_K1` | float | `1.5` | BM25 term-frequency saturation parameter. |
| `DW_BM25_B` | float | `0.75` | BM25 document-length normalization parameter. |
| `DW_DOMAIN_PRUNING` | bool | `true` | Groups large schemas into domains before ranking tables. |
| `DW_MAX_DOMAINS` | int | `3` | Maximum number of candidate domains retained during schema pruning. |
| `DW_GRAPH_SUBGRAPH_THRESHOLD` | int | `50` | Table count threshold above which subgraph isolation activates. |
| `DW_GRAPH_WEIGHTED_DIJKSTRA` | bool | `true` | Uses weighted Dijkstra shortest paths for multi-hop join discovery. |
| `DW_GRAPH_IMPLICIT_RELATIONS` | bool | `true` | Infers implicit `<table>_id` foreign-key edges when explicit FKs are absent. |
| `DW_GRAPH_HYBRID_DENSE` | bool | `true` | Enables 128-dimensional character-trigram hash projection alongside sparse BM25 scoring. |
| `DW_GRAPH_HYBRID_WEIGHT` | float | `0.35` | Weight assigned to character-trigram hash similarity in hybrid ranking. |
| `DW_GRAPH_DENSE_DIM` | int | `128` | Vector dimension for character-trigram feature hashing. |

---

## 5. System-1 Decision Engine & Firewall (`DW_DECISION_*`, `DW_RISK_THRESHOLD`, `DW_FIREWALL_ENABLED`)

| Environment Variable | Type | Default | Description |
| -------------------- | ---- | ------- | ----------- |
| `DW_DECISION_PROVIDER` | str | `auto` | Engine backend: `auto`, `heuristic`, `onnx`, `http`. |
| `DW_RISK_THRESHOLD` | float | `0.7` | Safety score threshold $[0.0, 1.0]$. Queries scoring above this threshold trigger `SecurityViolation`. |
| `DW_DECISION_MODEL_PATH` | str | `""` | Path to local ONNX model file when using the ONNX decision driver. |
| `DW_LAYA_ENDPOINT` | str | `""` | URL to remote decision microservice when using `http` driver. |
| `DW_DECISION_TIMEOUT` | float | `0.25` | HTTP timeout in seconds for remote decision calls. |
| `DW_FIREWALL_ENABLED` | bool | `true` | Enables the System-1 semantic firewall before AST parsing. |
| `DW_DECISION_FALLBACK` | bool | `true` | Falls back to heuristic engine if ONNX/HTTP driver initialization or scoring fails. |

---

## 6. Language Model Provider (`DW_LLM_*`, `GEMINI_API_KEY`, `OPENAI_API_KEY`)

| Environment Variable | Type | Default | Description |
| -------------------- | ---- | ------- | ----------- |
| `DW_LLM_PROVIDER` | str | auto-detected | LLM provider: `gemini`, `openai`, `none`. |
| `DW_LLM_MODEL` | str | provider default | Model ID (e.g., `gemini-3-flash` or `gpt-4o-mini`). |
| `DW_LLM_TEMPERATURE` | float | `0.1` | Sampling temperature for SQL generation. |
| `GEMINI_API_KEY` | str | `""` | API key for Google Gemini (`google-genai` client). Also reads `GOOGLE_API_KEY`. |
| `OPENAI_API_KEY` | str | `""` | API key for OpenAI API. |

---

## 7. GitHub CI Integration (`DATAWHISPER_GITHUB_TOKEN`, `DW_GITHUB_*`)

| Environment Variable | Type | Default | Description |
| -------------------- | ---- | ------- | ----------- |
| `DATAWHISPER_GITHUB_TOKEN` | str | fallback to `GITHUB_TOKEN` | GitHub API token for posting PR audit comments. |
| `DW_GITHUB_REPO` | str | `""` | Default repository slug (`owner/name`). |
| `DW_GITHUB_API_BASE` | str | `https://api.github.com` | GitHub REST API base URL (override for GitHub Enterprise). |
| `DW_GITHUB_TIMEOUT` | float | `20.0` | HTTP request timeout in seconds for GitHub API calls. |
