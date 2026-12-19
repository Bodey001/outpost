# Memory Sheet — Llama-3.2-1B-Instruct-Q4_K_M

- **Source Log:** `results/startup-c8192-np8.log`
- **Model File:** `models/Llama-3.2-1B-Instruct-Q4_K_M.gguf`
- **GGUF File Size:** `807,694,464` bytes (**770.28 MiB**)
- **Parameters / Quant:** `1,235,814,432` params | `Q4_K - Medium` (`general.file_type = 15`)
- **Context / Slots:** `n_ctx = 8192`, `n_seq_max = 8`, `n_ctx_seq = 1024`, `kv_unified = false`

## 1. Architecture Parameters (KV-Relevant)

| Parameter | Value |
| :--- | ---: |
| `n_layer` | 16 |
| `n_head_kv` | 8 |
| `n_embd_head_k` / `value_length` | 64 |
| `type_k` / `type_v` | `f16` (2 bytes/elem) |
| `n_ctx_train` | 131,072 |
| `vocab_size` | 128,256 |

## 2. KV Cache Calculation

- **Per-token formula:** $2 \text{ (K+V)} \times n_{\text{layer}} \times n_{\text{head\_kv}} \times d_{\text{head}} \times \text{bytes}$
- **Per token:** $2 \times 16 \times 8 \times 64 \times 2\text{ B} = 32{,}768\text{ B} = \mathbf{32\text{ KiB/token}}$
- **Per slot (`1024` tokens):** $1024 \times 32\text{ KiB} = \mathbf{32.00\text{ MiB}}$
- **Total (`n_ctx = 8192`):** $8192 \times 32\text{ KiB} = \mathbf{256.00\text{ MiB}}$ (`128.00 MiB` K + `128.00 MiB` V)
- **Logged KV buffer:** `256.00 MiB` (`268,435,456` bytes) — **exact match**

## 3. Runtime Memory Breakdown (`status_change`)

| Buffer | Vulkan0 (iGPU) | Host (`Vulkan_Host`) |
| :--- | ---: | ---: |
| **Model** | 762.81 MiB (`799,862,912` B) | 205.49 MiB (`215,470,112` B) |
| **KV Cache (`context`)** | 256.00 MiB (`268,435,456` B) | 0.00 MiB |
| **Compute** | 65.01 MiB (`68,171,840` B) | 17.02 MiB (`17,844,320` B) |
| **Subtotal** | **1,083.82 MiB** (`1,136,470,208` B) | **222.51 MiB** (`233,314,432` B) |

- **Total allocated (Vulkan0 + Host):** **1,306.33 MiB** (~1.28 GiB)
- **Vulkan0 device reported total / free:** `8,446,248,960` B / `6,334,901,760` B (`6,041.43 MiB` free)
- **File vs. Vulkan0 model buffer delta:** `807,694,464 - 799,862,912 = 7,831,552` B (~7.47 MiB metadata & tokenizer)

## 4. KV-Scaling Measurements (`-np 1`, `Vulkan0`, `f16` KV)

Measured via `llama serve -v` and `Get-Process llama` (`WorkingSet64` / `PrivateMemorySize64`).

| `-c` (`n_ctx`) | `-np` | Predicted KV (MiB) | Log-reported KV (MiB) | Compute `Vulkan0` + `Host` (MiB) | Idle `WS_MiB` | Idle `Private_MiB` | Peak `WS_MiB` | Peak `Private_MiB` | Load Delta (WS / Private) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2048 | 1 | 64.00 | 64.00 | 66.01 + 18.02 | 1258 | 1265 | 1266 | 1272 | +8 / +7 MiB |
| 4096 | 1 | 128.00 | 128.00 | 68.01 + 20.02 | 1326 | 1333 | 1334 | 1340 | +8 / +7 MiB |
| 8192 | 1 | 256.00 | 256.00 | 72.01 + 24.02 | 1463 | 1470 | 1470 | 1477 | +7 / +7 MiB |

### Key Takeaways

- **Exact linear KV scaling:** Predicted and log-reported KV buffers match to the byte (`32 KiB/token` for `f16` K+V).
- **Constant baseline overhead:** Fixed overhead (runtime + Vulkan driver) sits at `~149–150 MiB` above the logged `Vulkan0` + `Host` buffers (`1265 - 1116.33 = 148.67 MiB` at `2048`; `1333 - 1184.33 = 148.67 MiB` at `4096`; `1470 - 1320.33 = 149.67 MiB` at `8192`).
- **Scaling deltas match buffers:**
  - `2048 → 4096`: `+64 MiB` KV + `+4 MiB` compute = **`+68 MiB`** (measured `Private_MiB`: `+68 MiB`).
  - `4096 → 8192`: `+128 MiB` KV + `+8 MiB` compute = **`+136 MiB`** (measured `Private_MiB`: `+137 MiB`).
- **Flat load bump:** Active decoding adds only **`+7 MiB` Private** across all three context sizes because KV and compute buffers are pre-allocated at startup.
- **Logs & process note:** Binary runs as `llama serve` (process name `llama`); `-v` prints buffer allocations, while `-lv 2` suppresses them.
- **Idle working-set trimming:** On tight host RAM, Windows can trim idle `WS_MiB` down drastically (observed `34 MiB` while `Private_MiB` stayed at `1265 MiB`); `Private_MiB` is the reliable committed-memory metric.
