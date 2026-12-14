# MLX-Serve on Apple Silicon Mac --- Setup Reference

**Machine:** Apple M4 Pro, 48 GB unified memory\
**macOS:** 26.7.2\
**Model:** `mlx-community/gemma-4-26b-a4b-it-4bit`\
**Runtime:** MLX-Serve CLI\
**Date documented:** 14 December 2026

------------------------------------------------------------------------

## 1. Overview

This setup runs Gemma 4 26B A4B in 4-bit MLX format locally on an Apple
Silicon Mac.

-   MLX-Serve is installed as a command-line tool through Homebrew.
-   The model is downloaded into MLX-Serve's default model directory.
-   MLX-Serve exposes a local browser interface and an API.
-   No macOS `.app` bundle or Homebrew cask is required.
-   The model is stored locally; no cloud inference service is required
    for normal local use.

## 2. Folder locations

The user's local AI workspace is:

``` text
~/Documents/ai-playground/
├── tools/
│   └── mlx-serve/
└── models/
```

These folders were created:

``` bash
mkdir -p ~/Documents/ai-playground/tools/mlx-serve
mkdir -p ~/Documents/ai-playground/models
```

**Important:** MLX-Serve's model directory was intentionally left at its
default location. The `ai-playground/models` folder was created for the
wider workspace but is not the active MLX-Serve model store.

Active model storage:

``` text
~/.mlx-serve/models
```

Downloaded Gemma model:

``` text
~/.mlx-serve/models/mlx-community/gemma-4-26b-a4b-it-4bit
```

Expanded path:

``` text
/Users/babuvt/.mlx-serve/models/mlx-community/gemma-4-26b-a4b-it-4bit
```

## 3. Install MLX-Serve CLI

### Add the Homebrew tap

``` bash
brew tap ddalcu/mlx-serve https://github.com/ddalcu/mlx-serve
```

What this does:

-   `brew` invokes Homebrew.
-   `tap` registers an additional package repository.
-   `ddalcu/mlx-serve` is the tap's owner/name identifier.
-   The URL points to the repository on GitHub.

A tap makes its package definitions available to Homebrew. It does not,
by itself, install MLX-Serve or download a model.

### Trust the tap and install

``` bash
brew trust ddalcu/mlx-serve
brew install mlx-serve
```

This installs the CLI package, not the macOS app/cask.

### Verify

``` bash
which mlx-serve
mlx-serve --help
```

The observed executable path was:

``` text
/opt/homebrew/bin/mlx-serve
```

The help output identified these commands:

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `mlx-serve run <model>`             Download if needed, start the
                                      model, and chat in Terminal

  `mlx-serve pull <model>`            Download a model

  `mlx-serve list`                    List downloaded models

  `mlx-serve serve`                   Start the HTTP server
  -----------------------------------------------------------------------

The CLI also printed:

``` text
[mem] MLX buffer-pool cap 3072 MB (was 46694 MB)
```

This is a memory buffer-pool setting reported by the program, not an
installation error.

## 4. Download Gemma 4 26B A4B --- 4-bit MLX

The selected Hugging Face model repository is:

``` text
mlx-community/gemma-4-26b-a4b-it-4bit
```

Download it:

``` bash
mlx-serve pull mlx-community/gemma-4-26b-a4b-it-4bit
```

The successful download reported:

``` text
success: mlx-community/gemma-4-26b-a4b-it-4bit ready
model at /Users/babuvt/.mlx-serve/models/mlx-community/gemma-4-26b-a4b-it-4bit
```

List locally downloaded models:

``` bash
mlx-serve list
```

### Model notes

-   This is the instruction-tuned (`it`) Gemma 4 26B A4B model in 4-bit
    MLX format.
-   The `A4B` designation refers to the active-parameter configuration,
    not the total amount of model data that must be stored.
-   The quantized model weights occupy approximately 15 GB; runtime
    memory use also includes the KV cache and other working memory.
-   The selected model supports image understanding through its vision
    components. Actual image-input support depends on the serving
    interface and request format.

## 5. Run the model interactively

Run:

``` bash
mlx-serve run mlx-community/gemma-4-26b-a4b-it-4bit
```

This starts the model and opens an interactive terminal chat.

Example prompt:

``` text
Explain how Mixture of Experts works in Gemma 4 26B A4B.
```

To leave the interactive session, press:

``` text
Ctrl+C
```

## 6. Start the web server

Start MLX-Serve in server mode:

``` bash
mlx-serve serve --host 127.0.0.1
```

The browser interface was accessible at:

``` text
http://localhost:11234
```

The model appeared in the interface as:

``` text
mlx-community/gemma-4-26b-a4b-it-4bit
```

The server was bound to `127.0.0.1`, making it accessible from the same
Mac rather than exposing it to the local network.

**Keep the Terminal process running** while using the browser interface
or API. Open a second Terminal window for API tests.

## 7. Consume the API

The server was configured for local API access at:

``` text
http://127.0.0.1:11234
```

The OpenAI-compatible base URL used in the example is:

``` text
http://127.0.0.1:11234/v1
```

Model ID:

``` text
mlx-community/gemma-4-26b-a4b-it-4bit
```

For a local unauthenticated setup, the example SDK uses a placeholder
API key:

``` text
mlx-serve
```

The placeholder is not a real secret or authentication credential.

### 7.1 Check the models endpoint

``` bash
curl http://127.0.0.1:11234/v1/models
```

This should return the model list if that route is enabled by the
installed server version.

### 7.2 Send a chat completion request

``` bash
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

A successful response should be JSON containing the assistant's
generated answer.

### 7.3 Use it from Python with the OpenAI SDK

Install the SDK:

``` bash
python3 -m pip install openai
```

Create a file named `test_mlx.py`:

``` python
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

``` bash
python3 test_mlx.py
```

### API compatibility note

MLX-Serve versions can differ in supported endpoints and request
formats. The examples above are the OpenAI-compatible routes discussed
during setup. If a route returns `404`, `405`, or a validation error,
check the documentation and help output for the installed version rather
than assuming every protocol or endpoint is enabled.

The following routes were discussed as possible compatibility
interfaces; verify them against the installed version before integrating
an application:

  Interface                 Example route
  ------------------------- ------------------------
  OpenAI chat completions   `/v1/chat/completions`
  OpenAI model listing      `/v1/models`
  Anthropic messages        `/v1/messages`
  Ollama chat               `/api/chat`
  OpenAI Responses          `/v1/responses`
  Health                    `/health`

## 8. Typical operating workflow

1.  Open Terminal.

2.  Start the server:

    ``` bash
    mlx-serve serve --host 127.0.0.1
    ```

3.  Open the browser UI:

    ``` text
    http://localhost:11234
    ```

4.  Send API requests from another Terminal or application.

5.  Stop the server with `Ctrl+C` when finished.

## 9. Useful commands

``` bash
# Show CLI help
mlx-serve --help

# List downloaded models
mlx-serve list

# Download the selected Gemma model
mlx-serve pull mlx-community/gemma-4-26b-a4b-it-4bit

# Run interactive terminal chat
mlx-serve run mlx-community/gemma-4-26b-a4b-it-4bit

# Start the local web/API server
mlx-serve serve --host 127.0.0.1

# Check the executable
which mlx-serve
```

## 10. Security and operational notes

-   Keep the server bound to `127.0.0.1` for local-only use.
-   Do not bind to `0.0.0.0` or expose the port to a network unless
    access controls and firewall rules have been considered.
-   The sample API key `mlx-serve` is only a placeholder. Do not treat
    it as authentication.
-   The server must remain running for browser and API requests to work.
-   The default model directory is `~/.mlx-serve/models`; it was
    deliberately not changed.
-   `~/Documents/ai-playground/models` is not being used for this
    MLX-Serve model download.

## 11. Current setup summary

  Item                   Value
  ---------------------- -----------------------------------------
  Mac                    Apple M4 Pro, 48 GB unified memory
  macOS                  26.7.2
  MLX-Serve executable   `/opt/homebrew/bin/mlx-serve`
  Install method         Homebrew tap + CLI package
  Model                  `mlx-community/gemma-4-26b-a4b-it-4bit`
  Model storage          `~/.mlx-serve/models`
  Server address         `http://127.0.0.1:11234`
  Browser UI             `http://localhost:11234`
  API base URL example   `http://127.0.0.1:11234/v1`
  Local-only binding     `127.0.0.1`

------------------------------------------------------------------------

## References

-   MLX-Serve repository: https://github.com/ddalcu/mlx-serve
-   Selected MLX model:
    https://huggingface.co/mlx-community/gemma-4-26b-a4b-it-4bit
-   Apple MLX: https://github.com/ml-explore/mlx

## 12. Add FLUX.2 Klein 4B image generation manually

Image generation was added successfully to the same MLX-Serve CLI server
without changing the default model directory or removing the existing
Gemma model.

### Model

- Hugging Face repository:
  `mlx-community/flux2-klein-4b-4bit`
- Repository files:
  https://huggingface.co/mlx-community/flux2-klein-4b-4bit/tree/main
- MLX-Serve model ID:
  `mlx-community/flux2-klein-4b-4bit`
- Reported on-disk size after registration: 4,608,176,698 bytes
  (approximately 4.61 GB).
- Modality/capability reported by `/v1/models`: `image`.

### Download from Hugging Face using the `hf` CLI

Install or update the Hugging Face CLI:

``` bash
python3 -m pip install -U huggingface_hub
```

Verify that the `hf` command is available:

``` bash
hf --help
```

Download the complete model repository directly from Hugging Face into
MLX-Serve's active model directory:

``` bash
hf download mlx-community/flux2-klein-4b-4bit \\
  --local-dir "$HOME/.mlx-serve/models/mlx-community/flux2-klein-4b-4bit"
```

For this public repository, login is normally not required. If Hugging
Face requests authentication, sign in with:

``` bash
hf auth login
```

Verify the downloaded files:

``` bash
ls -lah "$HOME/.mlx-serve/models/mlx-community/flux2-klein-4b-4bit"
```

The complete model folder should therefore be:

``` text
/Users/babuvt/.mlx-serve/models/mlx-community/flux2-klein-4b-4bit/
```

Do not put the files in `~/Documents/ai-playground/models`; that is not
the active MLX-Serve model store. Download the complete repository,
including its configuration and supporting files, rather than only a
weights file.

### Rescan the model directory

With the MLX-Serve server running on port 11234, run:

``` bash
curl -X POST http://127.0.0.1:11234/v1/models/rescan
```

Then inspect the model registry:

``` bash
curl -s http://127.0.0.1:11234/v1/models
```

A successfully discovered FLUX entry should identify:

``` json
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

Other fields and values in the live response can vary by server version
and runtime state. The key checks are the model ID and image capability.

### Select it in the MLX-Serve UI

1. Open `http://localhost:11234`.
2. Go to **Images**.
3. Select **Change Model**.
4. Choose `mlx-community/flux2-klein-4b-4bit`.
5. Generate an image.

The model may initially appear as unloaded in `/v1/models`; this is
expected. It is loaded on demand when selected/used for image generation.

### Troubleshooting and notes

- `hf: command not found` means the Hugging Face CLI is not installed.
  Browser download avoids needing to install it.
- `mlx-serve pull mlx-community/flux2-klein-4b-4bit` failed in this
  setup with `has no weights this pull can fetch`. Manual browser
  download followed by a model-directory rescan worked.
- The `GET /v1/models` response initially listed only Gemma. After the
  FLUX files were placed in the model directory and the rescan endpoint
  was called, the response listed FLUX with `capabilities: ["image"]`.
- The Images tab then successfully selected the model and image
  generation worked.
- Gemma remained installed in the default model directory. No deletion
  or change to the model directory was required.
- Full Xcode and the Hugging Face CLI were not required for this manual
  installation path.

### Final model inventory

| Model | Role | Format | Model directory |
|---|---|---|---|
| `mlx-community/gemma-4-26b-a4b-it-4bit` | Chat / vision understanding | MLX 4-bit | `~/.mlx-serve/models/mlx-community/gemma-4-26b-a4b-it-4bit` |
| `mlx-community/flux2-klein-4b-4bit` | Image generation | MLX 4-bit | `~/.mlx-serve/models/mlx-community/flux2-klein-4b-4bit` |
