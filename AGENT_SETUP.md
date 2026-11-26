# Agent Setup Runbook (`8rapid-strata`)

This runbook lets an AI coding agent (OpenCode, Oh My Pi, Claude Code, Codex, Antigravity) install, configure, and verify **Qwen3.8-Flash-Next** (`Abiray/Qwen3.8-Flash-Next-Orca-Abliterated-GSQ-RCO-Coder-GGUF`) on **PolyStrata** (`strata`) for an 8 GB+ GPU.

---

## Step 1: Check Hardware Requirements

- **GPU:** NVIDIA (RTX 20/30/40/50, `8 GB+` VRAM) or AMD ROCm (`12 GB+` recommended, `8 GB` possible on Linux) or Apple Silicon (`48 GB+` unified memory).
- **System RAM:** **`48 GB+`** recommended (pins `~22.5 GiB` of routed experts via `STRATA_PIN_BY_NEED=1` + OS + MTP/KV). On `32 GB` RAM, remove `STRATA_PIN_BY_NEED=1` or use a smaller quant.
- **Storage:** Fast **NVMe SSD** (for `--ple-io direct` streaming of the `28.8 GB` PLE table `-00002-of-00002.gguf`).

---

## Step 2: Install PolyStrata & Download Model

1. Clone and set up **PolyStrata** (`https://github.com/simplexai-labs/PolyStrata`) via `polystrata.py` / `terminal/setup.py`.
2. Download the split GGUF + projector from HuggingFace (`Abiray/Qwen3.8-Flash-Next-Orca-Abliterated-GSQ-RCO-Coder-GGUF`):
   - `Qwen3.8-Flash-Next-GSQ-RCO-IQ1_M-00001-of-00002.gguf` (`29.85 GB`)
   - `Qwen3.8-Flash-Next-GSQ-RCO-IQ1_M-00002-of-00002.gguf` (`28.80 GB` PLE table)
   - `mmproj-Qwen3.8-Flash-Next-BF16.gguf` (`907 MB`, optional for vision)
3. Ensure PolyStrata's pack (`abiray-coder-iq3s`), MTP drafter (`mtp/rt`), and `expert-profile-coder.bin` are installed.

---

## Step 3: Build Config From Template

- For **256K native context** (fastest, `51.9–57.6 tok/s`): copy `configs/strata-qwen38-256k.template.json`.
- For **512K YaRN `2.0×` context** (`46.1–47.5 tok/s`): copy `configs/strata-qwen38-512k.template.json`.
- Replace `<POLYSTRATA_DIR>`, `<MODEL_SHARD_1>`, `<MODEL_SHARD_2>`, `<MMPROJ_PATH>`, `<PACK_DIR>`, `<MTP_DIR>`, `<EXPERT_PROFILE>`, and `<TOKENIZER_DIR>`.
- **Important stability rules:**
  - Do **not** add `--prefill-head-alias`, `--lookup-chain 3` at 512K, or `--mtp-q4 all` alongside `--kv-grow`.
  - On Windows 8 GB cards, keep `--vram-reserve-mib 64` (or `110` if browsers/IDEs use VRAM).
  - Do **not** add `--kv-resident 20480` unless you need 200K+ pinned KV (it slows decode to `8.5–22.5 tok/s`).

---

## Step 4: Configure OpenCode & Oh My Pi (`omp`)

- **OpenCode (`~/.config/opencode/opencode.jsonc`):** Merge `configs/opencode.snippet.jsonc`.
- **Oh My Pi (`~/.omp/agent/models.yml`):** Merge `configs/omp-models.snippet.yml` (notice `omp` automatically uses `replace` edit mode for `qwen 3.8`).

---

## Step 5: Start & Verify

1. Start PolyStrata:
   ```bash
   python terminal/serve/server.py --engine strata --config strata-qwen38-coder-iq3s.json --port 8080
   ```
2. Wait for `http://127.0.0.1:8080/health` (`"loaded": true`).
3. Run a short prompt + code-edit test against `http://127.0.0.1:8080/v1/chat/completions` and check the log for `50+ tok/s` decode and `0` errors.
