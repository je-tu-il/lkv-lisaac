# lkv — Hyper-fast in-memory Key-Value store (Redis-style) in LisaacΩ

**lkv** is an in-memory TCP key-value store written in **LisaacΩ**, featuring an open-addressing FNV-1a hash table, `select()` event loop, `TCP_NODELAY`, and full TCP pipelining support (`PING`, `SET`, `GET`, `DEL`).

---

## Benchmark Results

Measured on Windows localhost (100,000 `SET` + 100,000 `GET` = **200,000 operations**, pipelined batch=100):

| Server | Operations | Time | Throughput |
| :--- | :---: | :---: | :---: |
| **Python `dict` TCP KV server** | 200,000 | 0.349 s | 573,796 ops/s |
| **`lkv` (LisaacΩ)** | **200,000** | **0.212 s** | **945,600 ops/s** |

*(Even with a Python benchmark client bottlenecked on socket I/O, `lkv` reaches nearly **1M ops/s**.)*

---

## Build & Run

From `Lisaac/`:

```powershell
# Compile with -hyper_boost (-O3) + native arch + Winsock2
.\bin\lisaac.exe projects\lkv\lkv.li -hyper_boost -cc_option "-march=native -lws2_32" -q

# Run on port 6379
.\projects\lkv\lkv.exe 6379
```
