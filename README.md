# lkv — Hyper-fast in-memory Key-Value store (Redis-style) in LisaacΩ

**lkv** is an in-memory TCP key-value store written in **LisaacΩ**, featuring an open-addressing FNV-1a hash table, `select()` event loop, `TCP_NODELAY`, and full TCP pipelining support (`PING`, `SET`, `GET`, `DEL`).

---

## Visual Performance Comparison (100k `SET` + 100k `GET` = 200,000 ops)

```text
Throughput (Operations/sec) — Higher is better
──────────────────────────────────────────────────────────────────────
lkv (LisaacΩ FNV-1a + select)  ████████████████████████████████████  945,600 ops/s  [1.65x faster!]
Python dict TCP KV server      ██████████████████████                573,796 ops/s
```

| Server | Operations | Time | Throughput |
| :--- | :---: | :---: | :---: |
| **Python `dict` TCP KV server** | 200,000 | 0.349 s | 573,796 ops/s |
| **`lkv` (LisaacΩ)** | **200,000** | **0.212 s** | **945,600 ops/s** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lkv\lkv.li -hyper_boost -cc_option "-march=native -lws2_32" -q
.\projects\lkv\lkv.exe 6379
```
