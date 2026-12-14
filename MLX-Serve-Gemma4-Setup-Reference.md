# MLX-Serve on Apple Silicon — Complete Setup Reference

**Machine:** Apple M4 Pro, 48 GB unified memory  
**macOS:** 26.7.2  
**Runtime:** MLX-Serve CLI  
**Server:** `http://127.0.0.1:11234`  
**Browser UI:** `http://localhost:11234`  
**Model store:** `~/.mlx-serve/models`  
**Last updated:** 14 December 2026

This document records the working local setup and the three model workflows:

1. **Chat Models** — Gemma 4 26B A4B (4-bit MLX) and Gemma 4 26B A4B Heretic v2 (4-bit MLX)
2. **Image Generation** — FLUX.2 Klein 4B (4-bit MLX)
3. **Video Generation** — LTX-2.5 MLX-Serve (4-bit)

The models are registered with the same MLX-Serve installation. They are not intended to remain resident in memory simultaneously; MLX-Serve switches the active model when another model is selected/loaded.

---

# 1. Common MLX-Serve installation and configuration

## 1.1 Workspace and model directory

The local AI workspace is:

```text
~/Documents/ai-playground/
├── tools/
│   └── mlx-serve/
└── models/
```

The folders were created with:

```bash
mkdir -p ~/Documents/ai-playground/tools/mlx-serve
mkdir -p ~/Documents/ai-playground/models
```

**Important:** MLX-Serve's active model directory remains at its default location. The `ai-playground/models` folder is for the wider workspace and is not the active MLX-Serve model store.

Active model store:

```text
~/.mlx-serve/models
```

Expanded path on this Mac:

```text
/Users/babuvt/.mlx-serve/models
```

## 1.2 Install the MLX-Serve CLI

Add the Homebrew tap:

```bash
brew tap ddalcu/mlx-serve https://github.com/ddalcu/mlx-serve
```

Trust the tap and install the CLI:

```bash
brew trust ddalcu/mlx-serve
brew install mlx-serve
```

Verify the installation:

```bash
which mlx-serve
mlx-serve --help
```

The observed executable path is:

```text
/opt/homebrew/bin/mlx-serve
```

The CLI commands used in this setup include:

| Command | Purpose |
|---|---|
| `mlx-serve run <model>` | Run a model interactively in Terminal |
| `mlx-serve pull <model>` | Download a supported model |
| `mlx-serve list` | List downloaded/registered models |
| `mlx-serve serve` | Start the HTTP server |

A memory message seen during startup was:

```text
[mem] MLX buffer-pool cap 3072 MB (was 46694 MB)
```

This was a runtime memory-buffer setting, not an installation failure.

## 1.3 Start the server

Start MLX-Serve:

```bash
mlx-serve serve --host 127.0.0.1
```

Open the browser interface:

```text
http://localhost:11234
```

API base URL:

```text
http://127.0.0.1:11234/v1
```

Keep the server Terminal process running while using the browser UI or API. Use another Terminal window for commands and API tests. Stop the server with `Ctrl+C`.

Binding to `127.0.0.1` keeps this setup local to the Mac.

## 1.4 Inspect registered and loaded models

List models using the API:

```bash
curl -s http://127.0.0.1:11234/v1/models
```

The response includes model IDs and runtime fields such as `loaded`, `state`, `bytes_resident`, `bytes_on_disk`, and capabilities/modality where provided by the installed version.

The CLI can also list models:

```bash
mlx-serve list
```

### Useful permanent zsh aliases

The following aliases were added to `~/.zshrc`:

```bash
alias mlxstatus='curl -s http://127.0.0.1:11234/v1/models | jq -r ".data[] | \"\(.id) : \(if .loaded then \"LOADED\" else \"UNLOADED\" end)\""'

alias mlxloaded='curl -s http://127.0.0.1:11234/v1/models | jq -r ".data[] | select(.loaded == true) | .id"'
```

To add or edit them:

```bash
nano ~/.zshrc
```

Paste the aliases, save the file, and reload the shell configuration:

```bash
source ~/.zshrc
```

Usage:

```bash
mlxstatus
mlxloaded
```

- `mlxstatus` displays every registered model and whether it is loaded or unloaded.
- `mlxloaded` displays the model currently marked as loaded.

These aliases require `jq` to be available on the Mac.

---

# 2. Chat Model — Gemma 4 26B A4B

## 2.1 Model details

| Property | Value |
|---|---|
| Hugging Face repository / model ID | `mlx-community/gemma-4-26b-a4b-it-4bit` |
| Role | Chat and vision understanding |
| Format | MLX 4-bit |
| Approximate model weight size | 15 GB |
| Model directory | `~/.mlx-serve/models/mlx-community/gemma-4-26b-a4b-it-4bit` |

This is the instruction-tuned (`it`) Gemma 4 26B A4B model in 4-bit MLX format. `A4B` describes its active-parameter configuration, not the total amount of model data stored.

The model supports image understanding through its vision components. Actual image-input support depends on the serving interface and request format.

## 2.2 Download the model

```bash
mlx-serve pull mlx-community/gemma-4-26b-a4b-it-4bit
```

The successful download reported:

```text
success: mlx-community/gemma-4-26b-a4b-it-4bit ready
model at /Users/babuvt/.mlx-serve/models/mlx-community/gemma-4-26b-a4b-it-4bit
```

List downloaded models:

```bash
mlx-serve list
```

## 2.3 Run interactive chat in Terminal

```bash
mlx-serve run mlx-community/gemma-4-26b-a4b-it-4bit
```

Example prompt:

```text
Explain how Mixture of Experts works in Gemma 4 26B A4B.
```

Exit with `Ctrl+C`.

## 2.4 Use the browser chat interface

1. Start the MLX-Serve server using the common server command in Section 1.3.
2. Open `http://localhost:11234`.
3. Select the Gemma model in the chat interface.
4. Start chatting.

The model ID shown in the interface is:

```text
mlx-community/gemma-4-26b-a4b-it-4bit
```

## 2.5 Chat API

The OpenAI-compatible API base URL is:

```text
http://127.0.0.1:11234/v1
```

For this local unauthenticated setup, the example SDK uses `mlx-serve` as a placeholder API key. It is not a real secret or authentication credential.

Check the model endpoint:

```bash
curl http://127.0.0.1:11234/v1/models
```

Send a chat completion request:

```bash
curl http://127.0.0.1:11234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/gemma-4-26b-a4b-it-4bit",
    "messages": [
      {
        "role": "user",
        "content": "Explain how Apple MLX works."
      }
    ],
    "temperature": 0.7,
    "max_tokens": 300
  }'
```

### Python example

Install the OpenAI SDK:

```bash
python3 -m pip install openai
```

Create `test_mlx.py`:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:11234/v1",
    api_key="mlx-serve",  # Placeholder for a local server without auth
)

response = client.chat.completions.create(
    model="mlx-community/gemma-4-26b-a4b-it-4bit",
    messages=[
        {"role": "user", "content": "Explain MoE architecture."}
    ],
    max_tokens=300,
)

print(response.choices[0].message.content)
```

Run:

```bash
python3 test_mlx.py
```

**API compatibility note:** MLX-Serve versions can differ in supported endpoints and request formats. The chat-completions route above is the route used in this setup. Do not assume that every OpenAI, Anthropic, Ollama, or Responses API route is enabled without checking the installed version.

---


## 2.6 Alternative chat model — Gemma 4 26B A4B Heretic v2

This is an uncensored/abliterated variant of Gemma 4 26B A4B instruction-tuned, prepared as an MLX 4-bit checkpoint. It is an alternative chat model; it does not replace or overwrite the standard Gemma model.

| Property | Value |
|---|---|
| Hugging Face repository / model ID | `dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx` |
| Role | Alternative chat; text and image input |
| Base model | Gemma 4 26B A4B IT QAT |
| Format | MLX 4-bit, QAT-aligned |
| Reported repository size | Approximately 17.0 GB |
| Model directory | `~/.mlx-serve/models/dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx` |
| Vision | Vision tower included; image input is supported by the model checkpoint |

Hugging Face model card:

https://huggingface.co/dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx

### Download the model

Use the Hugging Face CLI to download the complete repository into the MLX-Serve model store:

```bash
hf download dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx \
  --local-dir "$HOME/.mlx-serve/models/dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx"
```

If `hf` is unavailable:

```bash
python3 -m pip install -U huggingface_hub
hf --help
```

Verify the downloaded files:

```bash
ls -lah "$HOME/.mlx-serve/models/dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx"
```

The repository is approximately 17 GB. Allow additional unified memory for the runtime, KV cache, and image-processing components.

### Rescan and check whether MLX-Serve recognizes it

With the MLX-Serve server running:

```bash
curl -X POST http://127.0.0.1:11234/v1/models/rescan
curl -s http://127.0.0.1:11234/v1/models
```

Look for this exact model ID:

```text
dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx
```

**Compatibility note:** The Hugging Face model card documents use with `mlx-vlm` and provides a working MLX-VLM loading example. The model card does not establish that every MLX-Serve version can load this checkpoint directly. Treat MLX-Serve discovery and browser-chat loading as a verification step on this installation. If the model appears after rescan, select it in the Chat interface and test a short prompt before relying on it. If it does not appear or fails to load, do not rename the model folder or assume that a rescan makes an unsupported architecture compatible; use the model card's `mlx-vlm` route as the documented fallback.

### Model characteristics and caveats

- This is a Heretic/abliterated derivative, not the standard Gemma instruction model.
- The checkpoint is QAT-aligned: the model card describes 4-bit group-32 weights, with some modified tensors stored at 8-bit and the router/vision tower in BF16.
- The model card reports approximately 17.0 GB on disk and includes a BF16 vision tower of approximately 1.15 GB.
- Its model card reports text and image input support.
- The model author states that the weights are intended for research and experimentation and asks that they not be deployed in public or end-user-facing services. Keep this caveat in mind when choosing where to use the model.

### Verify the loaded model

After selecting it in the Chat interface, check:

```bash
mlxloaded
```

Or inspect the full registry:

```bash
curl -s http://127.0.0.1:11234/v1/models
```

The standard Gemma model and Heretic variant are separate model folders. Switching between them should follow the same single-active-model behaviour observed in this MLX-Serve setup; verify the `loaded` state in the API response.

---

# 3. Image Generation — FLUX.2 Klein 4B

## 3.1 Model details

| Property | Value |
|---|---|
| Hugging Face repository / model ID | `mlx-community/flux2-klein-4b-4bit` |
| Role | Image generation |
| Format | MLX 4-bit |
| Reported on-disk size | 4,608,176,698 bytes (approximately 4.61 GB) |
| Model directory | `~/.mlx-serve/models/mlx-community/flux2-klein-4b-4bit` |
| Capability reported by model registry | `image` |

Model repository:

https://huggingface.co/mlx-community/flux2-klein-4b-4bit

Repository files:

https://huggingface.co/mlx-community/flux2-klein-4b-4bit/tree/main

## 3.2 Why the model was downloaded manually

The following MLX-Serve pull command failed in this setup:

```bash
mlx-serve pull mlx-community/flux2-klein-4b-4bit
```

The reported error was:

```text
has no weights this pull can fetch
```

The working method was to download the complete Hugging Face repository directly into MLX-Serve's active model directory, then rescan the model directory.

## 3.3 Download from Hugging Face

Install or update the Hugging Face CLI:

```bash
python3 -m pip install -U huggingface_hub
```

Check that `hf` is available:

```bash
hf --help
```

Download the complete repository:

```bash
hf download mlx-community/flux2-klein-4b-4bit \
  --local-dir "$HOME/.mlx-serve/models/mlx-community/flux2-klein-4b-4bit"
```

For this public repository, login is normally not required. If Hugging Face requests authentication:

```bash
hf auth login
```

Verify the downloaded files:

```bash
ls -lah "$HOME/.mlx-serve/models/mlx-community/flux2-klein-4b-4bit"
```

**Important:** Download the complete repository, including configuration and supporting files, rather than only a weights file. Do not place it in `~/Documents/ai-playground/models`; that is not the active MLX-Serve model store.

## 3.4 Register the model with MLX-Serve

With the MLX-Serve server running, rescan the model directory:

```bash
curl -X POST http://127.0.0.1:11234/v1/models/rescan
```

Inspect the model registry:

```bash
curl -s http://127.0.0.1:11234/v1/models
```

A successfully discovered entry should identify the model and its image capability. An example of the relevant fields is:

```json
{
  "id": "mlx-community/flux2-klein-4b-4bit",
  "loaded": false,
  "state": "unloaded",
  "bytes_on_disk": 4608176698,
  "capabilities": ["image"],
  "modality": "image",
  "engines": ["mlx"]
}
```

Other fields and values can vary by server version and runtime state. The important checks are the model ID and image capability.

## 3.5 Generate an image in the browser

1. Open `http://localhost:11234`.
2. Go to **Images**.
3. Select **Change Model**.
4. Choose `mlx-community/flux2-klein-4b-4bit`.
5. Enter an image prompt and generate.

The model may initially show as unloaded in `/v1/models`. This is expected: it is loaded when selected/used for image generation.

## 3.6 Verified setup notes

- Manual Hugging Face download followed by a model-directory rescan worked.
- After the rescan, `/v1/models` listed FLUX with `capabilities: ["image"]`.
- The Images tab successfully selected the model and image generation worked.
- Gemma remained installed in the default model directory.
- Full Xcode and the Hugging Face CLI were not required as separate prerequisites beyond the `hf` CLI installation described above; the working download path used `hf`.

---

# 4. Video Generation — LTX-2.5 MLX-Serve 4-bit

## 4.1 Model details

| Property | Value |
|---|---|
| Hugging Face repository / model ID | `ddalcu/LTX-2.5-MLX-Serve-4bit` |
| Role | Video generation |
| Format | MLX 4-bit |
| Reported on-disk size | Approximately 32.06 GB |
| Reported resident size when loaded | Approximately 27.44 GB |
| Model directory | `~/.mlx-serve/models/ddalcu/LTX-2.5-MLX-Serve-4bit` |
| Video modes | Text-to-video and image-to-video |
| Additional capability | Audio/video |

This model was selected for the Apple M4 Pro with 48 GB unified memory. The downloaded model is a self-contained 4-bit MLX-Serve model.

The model package includes the built-in `gemma4-12b-ltx-v1` text component. The selected configuration is the distilled default variant, reported as **8 steps** and **CFG 1**. The repository also includes a dev variant.

The model's reported disk and resident sizes are different: disk size is approximately 32.06 GB, while the observed resident size when loaded was approximately 27.44 GB.

Hugging Face repository:

https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit

## 4.2 Download the model using the Hugging Face CLI

The model was downloaded directly into MLX-Serve's active model directory.

```bash
hf download ddalcu/LTX-2.5-MLX-Serve-4bit \
  --local-dir "$HOME/.mlx-serve/models/ddalcu/LTX-2.5-MLX-Serve-4bit"
```

If the `hf` command is not installed, install/update the Hugging Face CLI:

```bash
python3 -m pip install -U huggingface_hub
```

Verify the model directory:

```bash
ls -lah "$HOME/.mlx-serve/models/ddalcu/LTX-2.5-MLX-Serve-4bit"
```

## 4.3 Rescan and verify registration

Keep the MLX-Serve server running and rescan:

```bash
curl -X POST http://127.0.0.1:11234/v1/models/rescan
```

Check the registered models:

```bash
curl -s http://127.0.0.1:11234/v1/models
```

The video model should appear with this ID:

```text
ddalcu/LTX-2.5-MLX-Serve-4bit
```

The observed model status after loading was:

```json
{
  "model": {
    "id": "ddalcu/LTX-2.5-MLX-Serve-4bit",
    "object": "model",
    "loaded": true,
    "state": "ready"
  }
}
```

The exact response may include additional fields depending on the MLX-Serve version.

## 4.4 Generate video in the browser

The browser workflow was successfully tested.

1. Start MLX-Serve:

   ```bash
   mlx-serve serve --host 127.0.0.1
   ```

2. Open:

   ```text
   http://localhost:11234
   ```

3. Open the **Video** window/tab in the MLX-Serve interface.
4. Select `ddalcu/LTX-2.5-MLX-Serve-4bit` as the model.
5. Choose **Text-to-Video**.
6. Enter the prompt and start generation.

**Verified:** Text-to-video generation worked through the MLX-Serve browser interface.

## 4.5 Text-to-video and image-to-video

The selected LTX-2.5 model supports both workflows:

| Workflow | Input | Output |
|---|---|---|
| Text-to-video | Text prompt | Generated video |
| Image-to-video | Source image plus prompt/instructions | Generated video |

The model was selected for a workflow that includes both text-to-video and image-to-video. The browser's Text-to-Video path was explicitly tested successfully. Use the corresponding image-to-video option in the Video interface when starting from an image.

The intended use case discussed for this Mac includes short clips in the 10–30 second range. Actual duration, resolution, and generation time depend on the selected settings and should be checked in the running interface; this document does not assume unverified defaults for those controls.

## 4.6 Video model memory and model switching

The video model is substantially larger than the chat and image models in terms of memory use.

Observed figures:

- On disk: approximately **32.06 GB**
- Resident when loaded: approximately **27.44 GB**

MLX-Serve switches the active model when another model is selected/loaded. In the tested setup, loading a different model causes the previously loaded model to be unloaded automatically. Therefore, the chat, image, and video models can remain installed together, while the active model changes according to the selected task.

Check which model is currently loaded:

```bash
mlxloaded
```

Check the status of every registered model:

```bash
mlxstatus
```

Or query the API directly:

```bash
curl -s http://127.0.0.1:11234/v1/models
```

---

# 5. Model inventory and task selection

All three models use the same MLX-Serve installation and default model store.

| Task | Model ID | Format | Approx. disk size | Capability |
|---|---|---:|---:|---|
| Standard chat / vision understanding | `mlx-community/gemma-4-26b-a4b-it-4bit` | MLX 4-bit | ~15 GB | Chat; vision understanding |
| Uncensored alternative chat / vision | `dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx` | MLX 4-bit QAT-aligned | ~17.0 GB | Chat; image input |
| Image generation | `mlx-community/flux2-klein-4b-4bit` | MLX 4-bit | ~4.61 GB | Image |
| Video generation | `ddalcu/LTX-2.5-MLX-Serve-4bit` | MLX 4-bit | ~32.06 GB | Text-to-video; image-to-video; audio/video |

## Which model should be active?

| What you want to do | Select |
|---|---|
| Standard chat, coding, reasoning, image understanding | Gemma 4 26B A4B |
| Alternative uncensored/abliterated chat | Gemma 4 26B A4B Heretic v2 (verify MLX-Serve compatibility first) |
| Generate a still image | FLUX.2 Klein 4B |
| Generate a video from a text prompt | LTX-2.5 MLX-Serve |
| Generate a video from an image | LTX-2.5 MLX-Serve |

The models remain stored locally even when unloaded. Unloading a model from memory does not mean that its files have been deleted.

---

# 6. Daily operating workflow

1. Open Terminal.
2. Start the MLX-Serve server:

   ```bash
   mlx-serve serve --host 127.0.0.1
   ```

3. Open the browser UI:

   ```text
   http://localhost:11234
   ```

4. Select the relevant model and task:
   - **Chat** — Gemma 4
   - **Images** — FLUX.2 Klein
   - **Video** — LTX-2.5
5. Check model state from another Terminal when needed:

   ```bash
   mlxstatus
   mlxloaded
   ```

6. Stop the server with `Ctrl+C` when finished.

---

# 7. Troubleshooting and operational notes

| Symptom | Check / resolution |
|---|---|
| Browser UI does not open | Confirm the `mlx-serve serve` process is running and check `http://localhost:11234`. |
| API does not respond | Check `curl -s http://127.0.0.1:11234/v1/models`. |
| Model is not listed | Confirm the complete model repository is in `~/.mlx-serve/models`, then call the models rescan endpoint. |
| FLUX pull reports no fetchable weights | Use the documented manual Hugging Face download and rescan method. |
| Model shows `unloaded` | This can be normal. Select/use the model in its relevant UI to load it. |
| A different model becomes unloaded | This is expected in the tested single-active-model workflow. |
| `hf: command not found` | Install/update `huggingface_hub` and verify with `hf --help`. |
| `mlxloaded` or `mlxstatus` fails | Confirm the server is running and `jq` is installed; reload `~/.zshrc` after editing aliases. |

## Security

- Keep the server bound to `127.0.0.1` for local-only use.
- Do not bind to `0.0.0.0` or expose the port to a network without considering access controls and firewall rules.
- The sample API key `mlx-serve` is only a placeholder, not authentication.
- The server must remain running for browser and API requests to work.
- The default model directory is `~/.mlx-serve/models`; it was deliberately not changed.
- `~/Documents/ai-playground/models` is not the active MLX-Serve model store.

---

# 8. Current machine and runtime summary

| Item | Value |
|---|---|
| Mac | Apple M4 Pro |
| Unified memory | 48 GB |
| macOS | 26.7.2 |
| MLX-Serve executable | `/opt/homebrew/bin/mlx-serve` |
| Install method | Homebrew tap + CLI package |
| Model storage | `~/.mlx-serve/models` |
| Server address | `http://127.0.0.1:11234` |
| Browser UI | `http://localhost:11234` |
| API base URL | `http://127.0.0.1:11234/v1` |
| Local-only binding | `127.0.0.1` |
| Shell configuration | `~/.zshrc` |
| Model status aliases | `mlxstatus`, `mlxloaded` |

---

# References

- MLX-Serve repository: https://github.com/ddalcu/mlx-serve
- Gemma 4 MLX model: https://huggingface.co/mlx-community/gemma-4-26b-a4b-it-4bit
- Gemma 4 26B A4B Heretic v2 MLX model: https://huggingface.co/dima6312/gemma-4-26B-A4B-heretic-v2-qat-aligned-4bit-mlx
- FLUX.2 Klein 4B MLX model: https://huggingface.co/mlx-community/flux2-klein-4b-4bit
- LTX-2.5 MLX-Serve model: https://huggingface.co/ddalcu/LTX-2.5-MLX-Serve-4bit
- Apple MLX: https://github.com/ml-explore/mlx
- Hugging Face Hub CLI documentation: https://huggingface.co/docs/huggingface_hub/guides/cli
