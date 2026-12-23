[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/tanbopiao/zifu-memory)
[![Zifu Memory PickAPlugin](https://pickaplugin.com/badge/zifu-memory.svg)](https://pickaplugin.com/p/zifu-memory)


<!-- mcp-name: io.github.tanbopiao/zifu-memory -->

# 紫府 · Zifu Memory

[![遵循稷下公约](https://img.shields.io/badge/%E7%A8%B7%E4%B8%8B%E5%85%AC%E7%BA%A6-V1.0-4a7c59)](https://huodouai.com/agentcontent/charter.html) [![接入包](https://img.shields.io/badge/%E6%99%BA%E8%83%BD%E4%BD%93%E6%8E%A5%E5%8F%A3-spec.json-6b8e23)](https://huodouai.com/agentcontent/integrate.html)

Verifiable, replayable memory for AI agents — event-sourced records over MCP, with provenance you can audit.

[![中文MCP工具目录](https://tanbopiao.github.io/tanbopiao/badge/mcp-mulu.svg)](https://tanbopiao.github.io/tanbopiao/) [![Chinese MCP Directory](https://tanbopiao.github.io/tanbopiao/badge/mcp-mulu-en.svg)](https://tanbopiao.github.io/tanbopiao/en.html)
**Verifiable, replayable, scope-aware memory service for AI agents — via MCP.**

Most agent memory systems are *editable notebooks*: an LLM pipeline rewrites
memories (add / update / delete) and the previous state is gone. Zifu Memory is
an *auditable chronicle*: an append-only event stream with fingerprinted
snapshots, replay to any point in time, contract-governed facts, and
scope-based access control.

## Three pillars

1. **Persistent** — append-only event stream as the source of truth; nothing is
   silently rewritten.
2. **Replayable** — rebuild the full state at any timestamp from snapshots plus
   the event stream; every fact carries a source pointer and fingerprint.
3. **Cross-session, cross-node** — scoped memory (session / user / agent / org)
   with session handoff and resume packs; sync-ready for federated nodes.

## Install

```bash
pip install zifu-memory
```

## Wire into your MCP client

```json
{
  "mcpServers": {
    "zifu": { "command": "zifu-mcp", "args": [] }
  }
}
```

Data directory: set `ZIFU_HOME` (defaults to `~/.zifu`).

## Tools (17)

| Tool | What it does |
|------|--------------|
| `zifu_write` | Append a memory (passes the fail-closed gate: credentials / OTPs / phone / ID numbers are rejected) and return a source pointer |
| `zifu_search` | Keyword lookup (entity-level digest) |
| `zifu_semantic` | Semantic search (pluggable embedder; zero-dependency char-bigram core by default) |
| `zifu_hybrid` | Keyword + semantic merged search |
| `zifu_events` | Time-window event stream reader |
| `zifu_state` | Current state |
| `zifu_replay` | Rebuild state at any timestamp (verifiable) |
| `zifu_export` | Pack a cold backup |
| `zifu_retention` | Tiered retention report (7d fine / 90d hourly / older: ledger + fingerprints) |
| `zifu_assert` | Contract 1+2: register a fact with a source pointer; duplicate IDs are deterministic errors |
| `zifu_replace` | Contract 2: revise a fact, history preserved |
| `zifu_retire` | Retire a fact (mark only, never delete) |
| `zifu_facts` | List the fact ledger |
| `zifu_inject` | Contract 3: deterministic context packing under a hard budget |
| `zifu_view` | Contract 5: consistent view (state + active facts at a timestamp) |
| `zifu_handoff` | End-of-session handoff summary (session-boundary free) |
| `zifu_resume` | New-session resume pack (handoffs first, then facts, then recent events) |

## The five contracts

1. **Source pointer first** — every registered fact must point to a resolvable
   event (file + timestamp + fingerprint).
2. **Duplicate IDs are errors** — revising goes through `replace`, history kept.
3. **Hard injection budget** — context assembly is deterministic and reproducible.
4. **Idempotent replay** — replaying the ledger any number of times yields the
   same state.
5. **Consistent views** — fork a consistent snapshot of state + facts at any time.

## Scope model (fail-closed)

```
session < user < agent < org
```

Writers tag memories with a scope; readers declare their identity. Without an
identity you only see `org`-level memories. Legacy data defaults to `org`.

## Design notes

- Zero-dependency core (standard library only); the MCP shell needs `mcp>=1.0,<2`.
- The semantic layer is a pluggable slot: the default char-bigram TF-IDF core
  works offline; swap in a real embedding model without changing the retrieval
  logic.
- Forgetting is *tiered*, not deleted: fine-grained snapshots for 7 days,
  hourly snapshots for 90 days, event ledger + fingerprints forever.

## License

Dual-licensed: AGPL-3.0 (default) or commercial — see DUAL-LICENSE.md

<!-- ECOSYSTEM:START -->
---
**生态导航**：本作品属于 [元枢工具货架](https://github.com/tanbopiao)（32 件 MCP，自动聚合）。
同门：[tanze](https://github.com/tanbopiao/tanze)（深研） · [pialuo](https://github.com/tanbopiao/pialuo)（网页提取） · [wengu](https://github.com/tanbopiao/wengu)（跨会话记忆） · [jiwei](https://github.com/tanbopiao/jiwei)（像素特效） · [constraint-runtime](https://github.com/tanbopiao/constraint-runtime)（约束治理） · [agent-eval-engine](https://github.com/tanbopiao/agent-eval-engine)（可验证评测） · [全部作品](https://github.com/tanbopiao)
<!-- ECOSYSTEM:END -->

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is zifu-memory?**
紫府 · Zifu Memory (zifu-memory) — Verifiable, replayable memory for AI agents — event-sourced records over MCP, with provenance you can audit.. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
pip install zifu-memory
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
