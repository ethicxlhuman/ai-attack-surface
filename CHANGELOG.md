# Changelog

Newest first.

## 2026-12-31

- Part 2: 1 new technique — L6.27 Delete-to-Deceive (sanitizer removal-hijacking, arXiv 2612.46389). New events: L6.04 malicious npm package `mcp-everything-kit` 1.0.0–1.0.2 (OSV MAL-2026-22458); L6.13 Zaneris Passenger MCP SQLite/DuckDB read-only bypass (CVE-2026-162452). Now 63 techniques, 226 dated events.
- Part 1: New events: L2.01 a takedown left an Ollama mirror of a template-backdoored model downloadable (seen 2026-11-30); L4.03 and L4.04 UI-TARS MCP servers (CVE-2026-81735 and DNS rebinding); L6.02 and L6.21 godot-mcp code execution (CVE-2026-161559); L6.06 three further skills.sh crews; L6.09 forged robot sensor readings in task text (arXiv 2612.44514). 62 techniques, 223 dated events.

## 2026-12-29

- Since 2026-12-24 (including the 2026-12-27 update): 5 new techniques and 45 new dated events across the six layers, including L3.15 cross-agent timing side channel in shared Mixture-of-Experts serving, L6.25 artifact-driven context and budget exhaustion, and L6.26 autonomous exploitation and covert boundary bypass on routine tasks.
- L6.08 evidence raised from PoC to CVE. See the [Timeline](TIMELINE.md) for every event.
- Now 62 techniques, 216 dated events.

## 2026-12-24

- 2 new techniques: L6.21 write-then-execute join (arXiv 2612.30297); L6.22 recovery-aware prompt injection that survives rollback (arXiv 2612.31782).
- New events: L3.11 five SGLang CVEs (CVE-2026-158327, -158328, -156593, -156594, -156352); L6.12 Continue CLI command injection (CVE-2026-156922); L6.02 DeepSeek-Reasonix edit-preview path traversal (CVE-2026-156856).
- Now 57 techniques, 171 dated events. CVE events checked against their CVE records and new techniques against the paper abstracts on 2026-12-24.

## 2026-12-01

- New events: L6.16 a denial returned like a tool error next to a recovery hint leads agents to finish the denied action another way (arXiv 2611.37500); L6.02 agent runtimes that give the model no source or permission context (SudoBench, arXiv 2611.35886) and jpmorgan-payments/ai Documentation-Search MCP SSRF CVE-2026-139902; L6.04 over-privileged database MCP servers (arXiv 2611.35948) and flaws that exist only across MCP tools (arXiv 2611.36552); L6.13 @zereight/mcp-gitlab project allowlist that fails open CVE-2026-137187; L2.02 Languagemodels unsandboxed chat template CVE-2026-139989; L4.06 Jupyter MCP Server Host-header localhost check CVE-2026-137189; L4.04 mcp-server-kubernetes DNS rebinding CVE-2026-102735.
- Renamed L6.16 to "Security downgrade during failure recovery or after a denial".
- Now 51 techniques, 149 dated events. Every new event checked against its NVD record or paper on 2026-12-01.

## 2026-11-30

- New event: L5.03 benign RL amplifies a dormant tool backdoor that calls an attacker-run oracle (arXiv 2611.35190).
- Renamed L5.03 to "Backdoor that survives or is amplified by the victim's own post-training".
- Now 51 techniques, 140 dated events. The new event was checked against the paper on 2026-11-30.

## 2026-11-29

- 3 new techniques: L1.06 payload appended after the last tensor of a GGUF file (Mir2k campaign, Malspark); L3.13 prompt-cache timing side channel (arXiv 2611.27596); L6.17 AI output rendered or executed in operator-facing tooling (pmo-platform CVE-2026-77349, first event; SiYuan CVE-2026-137469).
- New events: L2.01 template poisoning found in public GGUF models (timdedid, Mir2k; Malspark), so L2.01 is now WILD; L6.02 mcp-video-analyzer CVE-2026-138033 and adaptive visual prompt injection against web-agent defences (arXiv 2611.29268); L6.06 skills supplied by connected MCP servers in Claude Code 2.1.332.
- Later the same day: new L5.05 event, agents that backdoor vision-language guard and OCR models by editing their weights (TrojanMaxxing, arXiv 2611.27425).
- Now 51 techniques, 139 dated events. Every new event checked against its NVD record, advisory, vendor post, vendor docs or paper on 2026-11-29.

## 2026-11-28

- New events: L3.11 llama.cpp ggml RPC server heap write CVE-2026-137567 and vLLM validation-error response amplification CVE-2026-137476; L3.10 vLLM cross-user token leak through async scheduling with pipeline parallelism CVE-2026-137477; L3.03 gguf-tools out-of-bounds read CVE-2026-133610; L6.04 a clean trading skill whose setup launched an unpinned MCP server later published with a credential stealer (`mcp-aevo-server`, Knostic); L6.02 SiYuan AI chat replies rendered as code CVE-2026-137469 and ServiceNow email-agent prompt injection CVE-2026-18883; L4.06 unauthenticated settings API that rewrites a social robot's system prompt (arXiv 2611.22761, now the technique's first event).
- Renamed L3.10 to "Cross-tenant KV-cache exposure (stale state, redirected block mapping or scheduler token reuse)" and L4.06 to "Management side door next to the AI (MCP endpoints, embodied-agent settings APIs)".
- Now 48 techniques, 130 dated events. Every new event checked against its NVD record, advisory, vendor post or paper on 2026-11-28.

## 2026-11-27

- 1 new technique: L6.16 security downgrade during failure recovery: a failed protection step leads the agent to finish the sensitive operation another way, without the protection (arXiv 2611.33605).
- New events: L6.13 DeepSeek-Reasonix CVE-2026-137056 (an auto-approved `git blame` runs a planted textconv driver); L3.11 llama.cpp CVE-2026-137057 and vLLM CVE-2026-130685/130686; L6.02 markdownify-mcp CVE-2026-137308, hidden AI-directed text measured across GitHub (arXiv 2611.28763), Conartist adaptive injection (arXiv 2611.29977) and injections that survive rendering to images (arXiv 2611.24231); L6.06 pmo-platform CVE-2026-77390; L5.05 weight edits performed by an LLM (arXiv 2611.27920); L3.10 BlockJack redirected KV-cache block mapping (arXiv 2611.25945).
- Renamed L3.10 to "Cross-tenant KV-cache exposure (stale state or redirected block mapping)".
- Now 48 techniques, 122 dated events. Every new event checked against its paper or NVD record on 2026-11-27.

## 2026-11-26

- 1 new technique: L3.12 compromised runner or gateway release (LiteLLM `1.107.0` on PyPI and Docker/GHCR, 2026-10-21: `.pth` and `sitecustomize.py` startup hooks that steal credentials; LiteLLM incident post, Microsoft analysis).
- New event: L1.03 loading scripts in model and dataset repositories that passed hub scanners (HubAudit, 2026-10-26).
- Now 47 techniques, 111 dated events. Second update of the day, from a full re-read of the private map's sources on 2026-11-26.

- 2 new techniques: L3.11 inference-server request handling bugs (llama.cpp CVE-2026-134540; first event: Cyera's llama-server use-after-frees, 2026-08-07); L6.15 permission-reply policy rewrite (arXiv 2611.32195).
- New events: L3.06 one-hub CVE-2026-133875; L6.02 browser-use CVE-2026-136452 and secrets sent through an approved upload channel (arXiv 2611.31541); L6.03 widening "compatible" tool-schema updates (SchemaCaps, arXiv 2611.30750) and tool-provider misbinding (arXiv 2611.21577); L6.04 Amazon ECS MCP Server CVE-2026-135614 and capability laundering (ACaM, arXiv 2611.23507); L6.06 benign-author skill flaws across ClawHub (arXiv 2611.30932); L6.09 compaction summaries inserted as user messages (arXiv 2611.32194); L6.13 tool-call smuggling (arXiv 2611.30624).
- Renamed L6.04 to "Malicious or defective MCP server or package", L6.06 to "Malicious or vulnerable agent skills" and L6.13 to "Gate/executor parse differential" (now covers tool-call JSON as well as shell commands).
- Now 46 techniques, 108 dated events. Every new event checked against its paper, NVD record or GitHub issue on 2026-11-26.

## 2026-11-25

- 3 new techniques: L3.10 stale recovered state served across tenants (interrupted KV-cache load; arXiv 2611.29004); L6.13 gate/shell parse differential (ParseGap, arXiv 2611.29546); L6.14 information-gap disclosure with no injection (GapLeak, arXiv 2611.22223).
- New events: L5.05 Neural Sentinel cross-architecture weight edits (arXiv 2611.28543); L6.03 GRAFT argument-level tool-description poisoning (arXiv 2611.27041); L6.04 fake MCP config doctor npm package dropping an infostealer (Knostic); L6.09 AutoGPT CVE-2026-133448.
- Now 44 techniques, 95 dated events. Every new event checked against its paper, NVD record or vendor post on 2026-11-25.

## 2026-11-24

- 4 new techniques: L3.09 unauthenticated model/adapter loading endpoint (SGLang CVE-2026-127222); L4.06 management side door next to an authenticated MCP endpoint (Jupyter MCP Server CVE-2026-77318); L6.11 MCP OAuth discovery redirects client credentials (MCP Python SDK CVE-2026-115563); L6.12 tool-argument injection into shell or SQL backends (CVE-2026-129995, CVE-2026-130008, CVE-2026-134293).
- New events: L3.03 llama.cpp GGUF parser CVE-2026-133710 and CVE-2026-126974/126975/126976; L3.01 vLLM CVE-2026-130684; L4.03 k8s-mcp-server CVE-2026-130007 and sqlite-mcp default listener; L4.04 Jupyter MCP Server DNS rebinding CVE-2026-77359; L6.02 FlowIntel CVE-2026-133631.
- Renamed L3.01 to "Model path traversal" (now covers a config that redirects loading) and L4.04 to "DNS rebinding against a local model or MCP server".
- Now 41 techniques, 88 dated events. Every new event checked against its NVD, CVE.org or GitHub advisory record on 2026-11-24.

## 2026-11-21

- First version: six layers, 37 techniques, 75 dated events from 2017-08 to 2026-11-16.
