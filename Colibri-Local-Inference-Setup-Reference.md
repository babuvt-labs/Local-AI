# Colibri --- Local MoE Inference Setup Reference

**Machine:** Apple M4 Pro, 48 GB unified memory\
**macOS:** 26.7.2\
**Project:** [JustVugg/colibri](https://github.com/JustVugg/colibri)\
**Document date:** 14 December 2026

------------------------------------------------------------------------

## 1. What Colibri is

Colibri is a local inference engine designed especially for large
Mixture-of-Experts (MoE) models.

Its key idea is hierarchical model placement:

-   Frequently used or selected experts can remain in faster memory.
-   Other model data can be kept in system RAM.
-   Colder model data can be streamed from NVMe storage when required.

This can make some models runnable on machines that do not have enough
RAM or VRAM to hold every model weight at once. It does **not** make a
large model equivalent in speed to one that fits entirely in memory:
disk streaming can significantly affect generation speed.

Colibri is a separate inference engine from Ollama and MLX. It is not an
MLX front end.

Official project: https://github.com/JustVugg/colibri

## 2. Machine and environment recorded during setup

The Colibri setup diagnostic reported:

  Item                        Detected value
  --------------------------- ---------------------------------------------
  Computer                    Apple M4 Pro
  CPU                         8 cores reported by Colibri (12 threads)
  Memory                      51.5 GB reported by Colibri
  Free memory at diagnostic   Approximately 34.4 GB
  Metal / Apple GPU           No GPU backend selected by that Colibri run
  macOS                       26.7.2
  Model storage free space    Approximately 217 GB at the time
  Model storage path          `~/colibri-models`

The Mac has Apple Silicon and unified memory. Do not interpret Colibri's
"GPU none found" diagnostic as meaning the Mac has no GPU; it means that
the selected Colibri engine/build was running on the CPU path in that
diagnostic.

Hardware readings and available disk space change over time. Re-run
Colibri's setup/status diagnostics before selecting a new large model.

## 3. Prerequisites and installation

The macOS instructions in the project README list:

``` bash
xcode-select --install
brew install libomp git python
```

These provide:

-   Xcode Command Line Tools: compiler and build utilities.
-   `libomp`: LLVM OpenMP runtime used by software that uses OpenMP
    parallelism.
-   Git: source checkout and updates.
-   Python: Colibri's setup/launcher tooling.

Check the tools:

``` bash
xcode-select -p
brew --version
git --version
python3 --version
brew list --versions libomp
```

Colibri's launcher requires Python 3.10 or newer.

## 4. Clone the repository

The standard project commands are:

``` bash
git clone https://github.com/JustVugg/colibri
cd colibri
./start-here.sh
```

The user's intention is to keep project files on the local Mac, not in
OneDrive.

**Important path note:** A previous `coli status` output showed an
engine path under a OneDrive directory. The user subsequently clarified
that the working project should be in local Documents. Confirm the
actual checkout path before running commands that assume a location.

To locate the launcher under Documents:

``` bash
find ~/Documents -path '*/colibri/start-here.sh' -print
```

After locating it, change into the directory containing `start-here.sh`.
For example, if the checkout is at
`~/Documents/ai-playground/tools/colibri`:

``` bash
cd ~/Documents/ai-playground/tools/colibri
```

Do not assume this example path is correct until `find` confirms it.

## 5. Python SSL certificate issue and fix

During the initial model download, Python reported:

``` text
SSL: CERTIFICATE_VERIFY_FAILED
unable to get local issuer certificate
```

At the time:

-   `curl` could reach Hugging Face successfully.
-   Python's SSL default CA path did not use the installed Certifi
    bundle.
-   Certifi was installed for the user's Python environment.

The issue was fixed in the current shell with:

``` bash
export SSL_CERT_FILE="$(python3 -m certifi)"
export REQUESTS_CA_BUNDLE="$SSL_CERT_FILE"
```

To persist this for future Terminal sessions, add the two export lines
to `~/.zshrc`:

``` bash
echo 'export SSL_CERT_FILE="$(python3 -m certifi)"' >> ~/.zshrc
echo 'export REQUESTS_CA_BUNDLE="$SSL_CERT_FILE"' >> ~/.zshrc
source ~/.zshrc
```

Only add them if they are not already present, to avoid duplicate
entries. The user confirmed that the certificate problem was fixed.

## 6. First-run setup

From the Colibri repository directory:

``` bash
./start-here.sh
```

The setup process generally:

1.  Detects the machine's CPU, RAM, available disk and GPU/backend
    options.
2.  Lists model recommendations and compatibility information.
3.  Builds or downloads the appropriate inference engine.
4.  Downloads the selected model; interrupted downloads can be resumed
    by running setup again.
5.  Starts Colibri and opens its browser interface.

Useful setup options include:

  -----------------------------------------------------------------------
  Option                              Purpose
  ----------------------------------- -----------------------------------
  `--list`                            List models and hardware fit

  `--all`                             Show the broader model catalogue
                                      (where supported by the installed
                                      version)

  `--model ID`                        Select a specific model

  `--reconfigure`                     Revisit model/backend selection

  `--yes`                             Accept the recommended choice
                                      without interactive prompts

  `--no-gpu`                          Force CPU backend

  `--backend vulkan`                  Select Vulkan where supported

  `--dir DIR`                         Choose the model storage directory

  `--model-dir DIR`                   Use an existing model directory
  -----------------------------------------------------------------------

Check the installed version's own options before using a flag:

``` bash
./start-here.sh --help
c/coli setup --help
```

The project may evolve; use the help output from the local checkout as
the authority for its exact flags.

## 7. Model storage

The default model directory recorded during this setup was:

``` text
~/colibri-models
```

The downloaded/selected model files were found under:

``` text
~/colibri-models/qwen4-35b/UD-Q4_K_XL
```

The directory size reported at the time was approximately 35 GB.

Check disk use:

``` bash
du -sh ~/colibri-models
du -sh ~/colibri-models/*
df -h ~
```

Colibri can use another model directory with `--dir DIR` during setup.
Do not change the model location unless there is a clear need and enough
free space at the destination.

## 8. Model selection and hardware observations

The following entries were shown in the user's Colibri model catalogue
at the time. These are the catalogue's reported estimates, not
guaranteed benchmark results. Speeds depend on engine version, model,
quantization, context length, memory pressure and storage.

  -------------------------------------------------------------------------------------
  Model ID / catalogue label      Approx. download      Catalogue speed Placement note
                                              size             estimate shown
  --------------------------- -------------------- -------------------- ---------------
  `qwen36-35b`                               23 GB           \~47 tok/s All weights in
                                                                        RAM

  `qwen4-35b`                                37 GB           \~44 tok/s All weights in
                                                                        RAM

  `qwen4-35b-iq3`                            38 GB         \~55.7 tok/s Catalogue
                                                                        estimate

  `qwen38-27b-iq2`                            9 GB         \~34.3 tok/s Catalogue
                                                                        estimate

  `flint`                                    25 GB         \~55.2 tok/s Catalogue
                                                                        estimate

  `flint-q3`                                 18 GB         \~58.7 tok/s Catalogue
                                                                        estimate

  `bonsai-27b`                                8 GB         \~15.6 tok/s Catalogue
                                                                        estimate

  `qwen3-coder`                              18 GB         \~62.5 tok/s Catalogue
                                                                        estimate

  `qwen3-coder-30b`                          19 GB         \~52.5 tok/s Catalogue
                                                                        estimate

  `qwen38-27b`                               18 GB         \~14.2 tok/s Catalogue
                                                                        estimate

  `qwen3-coder-q3`                           14 GB         \~71.5 tok/s Catalogue
                                                                        estimate

  `bonsai-9b`                                 3 GB           \~52 tok/s Catalogue
                                                                        estimate

  `bonsai-4b`                                 1 GB         \~97.5 tok/s Catalogue
                                                                        estimate

  `qwen38-flash-next-iq2xs`                  80 GB        \~16.79 tok/s Dense portion
                                                                        and expert
                                                                        cache in RAM;
                                                                        remaining data
                                                                        streamed from
                                                                        disk

  `qwen38-flash-next-iq3`                    88 GB        \~11.52 tok/s Dense portion
                                                                        and expert
                                                                        cache in RAM;
                                                                        remaining data
                                                                        streamed from
                                                                        disk

  `qwen38-flash-next`                       186 GB         \~2.15 tok/s Significant
                                                                        disk streaming

  `deepseek-v4-flash-reap`                   85 GB         \~1.58 tok/s Disk-streamed
                                                                        model

  `deepseek-v4-flash`                       167 GB         \~0.91 tok/s Disk-streamed
                                                                        model

  `mimo-v2.6-flash`                         172 GB         \~0.68 tok/s Disk-streamed
                                                                        model
  -------------------------------------------------------------------------------------

The list above is a historical snapshot from the user's setup. Model
IDs, sizes, estimates and availability can change. Always run the local
catalogue again before downloading.

### Models that were considered but not selected

The catalogue also showed very large options such as GLM-5.3, GLM-5.2,
Inkling, Mimo Pro and Kimi K3 variants. Some required substantially more
disk or RAM than the machine had available at the time. Do not use old
estimates as a current compatibility guarantee.

## 9. Qwen3.8 Flash Next download attempt

The user selected:

``` bash
./start-here.sh --model qwen38-flash-next-iq2xs
```

Colibri began downloading:

``` text
unsloth/Qwen3.8-Flash-Next-GGUF
```

Observed download progress at the time:

-   Expected size: approximately 80 GB.
-   Progress snapshot: approximately 2.1 GB downloaded (about 2.6%).
-   Transfer rate at that moment: approximately 22.6 MB/s.
-   Estimated remaining time shown: approximately 58 minutes.

The user subsequently asked how to stop Colibri. The stop command was:

``` bash
c/coli stop
```

Run it from the Colibri repository directory, or use the full path to
the `c/coli` launcher if running it elsewhere.

**Download state:** The conversation confirms the download was started
and Colibri was stopped. It does not conclusively establish whether the
partial download was later resumed, completed or deleted. Check the
model directory before assuming its state.

Check:

``` bash
du -sh ~/colibri-models
find ~/colibri-models -maxdepth 3 -type d -print
```

Colibri's setup documentation says interrupted downloads can be resumed
by rerunning the same setup/model selection command.

## 10. Start, stop and inspect Colibri

From the repository directory:

``` bash
# Start or repeat the normal setup/start flow
./start-here.sh

# Inspect status
c/coli status

# Stop the running service
c/coli stop
```

If Colibri was started in the foreground, `Ctrl+C` in that Terminal
window also stops it.

Useful logs:

``` bash
c/coli logs -n 50
c/coli logs --install
```

The exact commands may vary with the installed checkout; check:

``` bash
c/coli --help
```

## 11. Browser interface and API

The current upstream project README describes these default local
addresses when Colibri starts:

  Service                             Address
  ----------------------------------- ----------------------------
  Browser dashboard                   `http://127.0.0.1:8000/`
  OpenAI-compatible API base URL      `http://127.0.0.1:8000/v1`
  Anthropic-compatible API base URL   `http://127.0.0.1:8000`

The setup prints the actual addresses at startup. Prefer the values
printed by the installed version if they differ.

### Example OpenAI-compatible request

If the running version exposes the documented OpenAI-compatible API, a
request follows this pattern:

``` bash
curl http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID_FROM_COLIBRI",
    "messages": [
      {
        "role": "user",
        "content": "Explain mixture-of-experts inference."
      }
    ],
    "max_tokens": 300
  }'
```

Replace `MODEL_ID_FROM_COLIBRI` with the model identifier reported by
the running service. Check the dashboard or API's model listing for the
exact identifier.

Do not assume the API is protected by authentication. Keep it bound to
localhost unless you have deliberately configured network access and
appropriate security controls.

## 12. Troubleshooting notes

  -----------------------------------------------------------------------
  Symptom                             Suggested check
  ----------------------------------- -----------------------------------
  Hugging Face SSL certificate error  Set `SSL_CERT_FILE` and
                                      `REQUESTS_CA_BUNDLE` to the Certifi
                                      bundle as described above

  Download interrupted                Rerun the same setup/model
                                      selection; the project documents
                                      resumable downloads

  Not enough disk space               Check `df -h ~`; consider a
                                      different disk using the documented
                                      `--dir` option

  GPU backend unavailable             Read the setup's suggested
                                      dependency command; rerun setup
                                      after installing the required
                                      package

  Engine build fails                  Inspect the build error and install
                                      log; use a supported backend or CPU
                                      fallback

  Server does not respond             Run `c/coli status` and inspect
                                      `c/coli logs -n 50`

  Unsure which checkout is active     Locate `start-here.sh` under
                                      `~/Documents` and inspect the
                                      status output's engine path
  -----------------------------------------------------------------------

## 13. Current known state from the setup conversation

  -----------------------------------------------------------------------
  Item                                Recorded state
  ----------------------------------- -----------------------------------
  Colibri project                     Cloned and setup was run

  Intended project location           Local Documents folder; exact final
                                      checkout path should be confirmed

  Model directory                     `~/colibri-models`

  Existing model data                 A Qwen4-35B directory around 35 GB
                                      was observed

  Qwen3.8 Flash Next IQ2XS            Download was started; completion
                                      not confirmed

  Server                              User requested stop; do not assume
                                      it is currently running

  SSL issue                           Fixed using Certifi environment
                                      variables

  Backend during hardware diagnostic  CPU path reported; no GPU backend
                                      selected in that run
  -----------------------------------------------------------------------

## 14. Useful official references

-   Project repository and README: https://github.com/JustVugg/colibri
-   One-step launcher:
    https://github.com/JustVugg/colibri/blob/main/start-here.sh
-   Quick start:
    https://github.com/JustVugg/colibri/blob/main/docs/quickstart.md

------------------------------------------------------------------------

**Reminder:** Colibri is actively developed. Treat the local checkout's
`--help`, `c/coli status`, startup output and official README as the
source of truth for the exact version installed on this Mac.
