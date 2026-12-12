# Installation

macOS (Apple Silicon), Linux/NixOS, and Windows through NixOS-WSL. Start with [macOS](#macos), [Linux/NixOS](#linuxnixos), or [Windows](#windows).

- [macOS](#macos)
- [Linux/NixOS](#linuxnixos)
- [Windows](#windows)
- [Docker Services](#docker-services)
- [Starting the Services](#starting-the-services)
- [Transcription Engines](#transcription-engines)
  - [Local Ollama Model](#local-ollama-model)
  - [Claude Code](#claude-code)
  - [OpenAI Codex](#openai-codex)
- [Importing the Workflows](#importing-the-workflows)
- [Securing the Bare-Metal Webhook](#securing-the-bare-metal-webhook)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
  - [Docker Desktop: "WSL integration with distro unexpectedly stopped"](#docker-desktop-wsl-integration-with-distro-unexpectedly-stopped)
  - [Windows: Empty Project Folder in the Docker n8n](#windows-empty-project-folder-in-the-docker-n8n)

## macOS

1. Set up [nix-darwin](https://github.com/LnL7/nix-darwin) if you haven't already, then add this repo as a flake input:

   ```nix
   inputs.eggocado-d2v.url = "git+file:///path/to/Eggocado-D2V";
   ```

2. Import all three darwin modules in your darwin configuration:

   ```nix
   imports = with eggocado-d2v.darwinModules; [ homebrew packages services ];
   ```

3. Switch your darwin configuration:

   ```bash
   sudo darwin-rebuild switch
   ```

4. Open Docker Desktop once to accept its licence.
5. Continue with [Starting the Services](#starting-the-services).

## Linux/NixOS

1. Add this repo as a flake input:

   ```nix
   inputs.eggocado-d2v.url = "path:/path/to/Eggocado-D2V";
   ```

2. Pass the input to your modules through `specialArgs` in your system flake's `nixosSystem` call:

   ```nix
   specialArgs = { inherit eggocado-d2v; };
   ```

3. Import the packages and services modules in `configuration.nix`, passing your system username to the packages module as a curried argument:

   ```nix
   imports = [
     (eggocado-d2v.nixosModules.packages { username = "yourusername"; })
     eggocado-d2v.nixosModules.services
   ];
   ```

4. On a machine with an NVIDIA GPU, select Kokoro-FastAPI's CUDA 12.6 build, also in `configuration.nix`:

   ```nix
   eggocado-d2v.kokoro.torchVariant = "gpu";
   ```

5. Switch your configuration:

   ```bash
   sudo nixos-rebuild switch
   ```

6. Continue with [Starting the Services](#starting-the-services).

## Windows

1. Download [`.config/configuration.winget`](.config/configuration.winget) and apply it in PowerShell from the folder you saved it to, accepting the UAC prompts:

   ```powershell
   winget configure -f configuration.winget --accept-configuration-agreements
   ```

2. Restart the terminal and WSL to pick up the changes, or restart Windows if the WSL installation asks for it, which covers both on its own. If you don't restart Windows:
   - Open a new PowerShell or cmd window for the updated `PATH`.
   - Run `wsl --shutdown` if WSL was already running, to apply the new `.wslconfig`.

3. Install NixOS-WSL following its [Installation](https://nix-community.github.io/NixOS-WSL/install.html) guide.

4. Inside the distribution, clone this repo to `~/Documents/GitHub/Eggocado-D2V`, where the services run from:

   ```bash
   git clone https://github.com/otto-wretling/Eggocado-D2V.git ~/Documents/GitHub/Eggocado-D2V
   ```

5. Replace `/etc/nixos` with this repo's NixOS-WSL template:

   ```bash
   sudo mv /etc/nixos /etc/nixos.original
   sudo mkdir /etc/nixos
   cd /etc/nixos
   sudo nix --extra-experimental-features 'nix-command flakes' flake init -t ~/Documents/GitHub/Eggocado-D2V#wsl
   ```
   - The template's `/etc/nixos/configuration.nix` sets `wsl.defaultUser = "nixos";`, NixOS-WSL's default user. If your distribution uses a different username, replace `"nixos"` in that line with your username, for example `wsl.defaultUser = "alice";`.
   - On a machine with a CPU only, add `eggocado-d2v.kokoro.torchVariant = "cpu";` on its own line inside the braces of the same `/etc/nixos/configuration.nix`, below the `wsl.defaultUser` line, for a smaller Kokoro-FastAPI environment.

6. Switch to the new configuration:

   ```bash
   sudo nixos-rebuild switch --flake /etc/nixos#eggocado-d2v
   ```

7. In Docker Desktop, open **Settings > Resources > WSL Integration**, turn on the NixOS-WSL distribution, and select **Apply**. See [Docker Desktop WSL 2 backend on Windows](https://docs.docker.com/desktop/features/wsl/) for details. Once integration is on, `/usr/bin/docker` exists inside the distribution.
   - If `/usr/bin/docker` is still missing a minute later, follow [Docker Desktop: "WSL integration with distro unexpectedly stopped"](#docker-desktop-wsl-integration-with-distro-unexpectedly-stopped).

8. On Windows itself, clone this repo again to the same relative path under your Windows user profile: `C:\Users\<you>\Documents\GitHub\Eggocado-D2V`. Use this checkout to browse and edit the code; the distribution's checkout from step 4 is what the services run against.

9. Continue with [Starting the Services](#starting-the-services).

Run the commands in the rest of this guide inside the distribution. From PowerShell, address the services as `127.0.0.1`, for example, `curl.exe http://127.0.0.1:5679/healthz`.

To update D2V's NixOS configuration later, run `git pull` in `~/Documents/GitHub/Eggocado-D2V`, then run inside the distribution:

```bash
sudo nixos-rebuild switch --flake /etc/nixos#eggocado-d2v
```

## Docker Services

`d2v start`, from [Starting the Services](#starting-the-services), also starts the services defined in `docker-compose.yml`:

| Service | Port | Purpose |
|---|---|---|
| n8n | 5678 | Main orchestration workflow |
| stirling-pdf | 8080 | Converts PDF pages to PNG images |
| nemo-normalizer | 8765 | Text normalization for TTS (NeMo, built locally) |

The nemo-normalizer image is built from `./nemo-normalizer/` on first run. This takes several minutes as it installs NeMo text processing dependencies inside the container.

The n8n service's `D2V_` environment variables in `docker-compose.yml` define the settings every workflow node shares: the project directory, the `temp` and `output` folder names, the command timeouts, and the addresses and ports of bare-metal n8n and the services the status endpoint health-checks. `N8N_BLOCK_ENV_ACCESS_IN_NODE: "false"` lets workflow expressions read them through `$env`.

## Starting the Services

`darwinModules.services`, `nixosModules.services`, and `nixosModules.wsl` provide one command, `d2v`, that controls Kokoro-FastAPI, bare-metal n8n, and the [Docker services](#docker-services) together. It also controls Ollama, which listens on `http://127.0.0.1:11434` (`d2v start` starts it and `d2v stop` leaves it running):

```bash
d2v start
d2v status
d2v stop
```

On Windows, run these in PowerShell or cmd, through the `d2v` command step 1 of [Windows](#windows) installs, or inside the distribution.

`d2v start` starts the services on request, and each one then restarts itself after a failure. `d2v status` reports each service as running or stopped. `d2v stop` stops them in reverse order, including the CPU-only Kokoro instance that bare-metal n8n starts when a conversion needs it. On macOS and WSL, the Docker services start through a launcher that waits until Docker Desktop answers.

Continue with [Transcription Engines](#transcription-engines).

## Transcription Engines

Page transcription uses one of three engines, chosen at the start of each conversion. Set up at least one. Each engine's dropdown lists the models available to it. On Windows, run the Ollama command in PowerShell and the Claude Code and Codex commands inside the distribution.

### Local Ollama Model

1. Pull a vision-capable Ollama model, for example:

   ```bash
   ollama pull gemma4:31b
   ```

### Claude Code

Needs a Claude subscription or API access.

1. Install Claude Code following its [Quickstart](https://code.claude.com/docs/en/quickstart).
2. Run `claude` and complete its login prompt.

### OpenAI Codex

Needs a ChatGPT Plus/Pro/Team/Enterprise plan or API access.

1. Install Codex following [Codex CLI](https://learn.chatgpt.com/docs/codex/cli).
2. Run `codex login`.

Continue with [Importing the Workflows](#importing-the-workflows).

## Importing the Workflows

1. Open Docker n8n at `http://localhost:5678`, complete the one-time owner account setup if prompted
2. Import `d2v-workflow-main.json` and save it
3. Open bare-metal n8n at `http://localhost:5679`, complete its own one-time owner account setup
4. Import `d2v-workflow-bare-metal-services.json` and save it
5. Continue with [Securing the bare-metal webhook](#securing-the-bare-metal-webhook), which ends with publishing both workflows. n8n publishes a workflow once every node has its credential.

## Securing the Bare-Metal Webhook

The bare-metal instance runs arbitrary shell commands sent to it by the main workflow, so both sides need a shared secret before anything will work. Without it, every call from the main workflow to the bare-metal one is rejected with a 403.

1. In the **bare-metal n8n** (`localhost:5679`), go to **Credentials → Create credential → Header Auth**. Set:
   - **Name** (the header name): `X-Webhook-Secret`
   - **Value**: any long random string (generate one with `openssl rand -hex 24`)
   - Save it (call it e.g. "D2V Webhook Shared Secret")
2. Open each webhook trigger node in the bare-metal workflow (`Get Request for Assembling Clip`, `Receive Prompt`, `Receive TTS Request`, `Receive Claude Prompt`, `Receive Codex Prompt`, `Receive Ollama Models Request`, `Receive Codex Models Request`) and set **Authentication** to **Header Auth**, selecting the credential you just created.
3. In the **main n8n** (`localhost:5678`), create a **matching** Header Auth credential with the **same header name and value** as step 1.
4. Attach that credential to every node that calls the bare-metal instance: `Request Image Transcription`, `Request Clip Assembly`, `Request Final Video Assembly`, `Request TTS with Timestamps`, `Knit Images`, `Knit Transcriptions`, `Ensure Base Folders Exist`, `Ensure Document Folder Exists`, `Ensure Output Folder Exists`, `Ensure Sample Folder Exists`, `Ensure Job Folders Exist`, `Ensure Windows Shortcuts Exist`, `Fetch Ollama Models`, `Fetch Codex Models`, `Detect Video Encoder Support`, `Start CPU Text-to-Speech When Selected`, `Start CPU Text-to-Speech for Voice List`, `Stop CPU Text-to-Speech When Selected`, `Unload Ollama Model After CPU Conversion`, `Check Job State`, `Record Failure and Stop CPU Text-to-Speech`, `List Started Jobs`. Also attach it to `Check Started Job Status`, which calls the main workflow's own status endpoint. For each, set the node's **Authentication** to **Generic Credential Type → Header Auth** and pick the credential. (`Fetch Claude Models` calls `endoflife.date`'s public API directly.) Also pick it in the main workflow's two webhook triggers, `Receive Headless API Request` and `Receive Status Check Request`, which check the same header on headless API requests. The imported nodes already have their authentication set, and n8n selects the credential as you open each node when it is the only Header Auth credential.
5. Save and publish both workflows.
6. Open the main workflow's **Settings** and set **Error Workflow** to `d2v-workflow-main` itself. When a conversion fails, its `Conversion Failed` trigger marks the job as `failed` for the status endpoint and stops the CPU Kokoro-FastAPI instance. When n8n starts, its `n8n Instance Started` trigger does the same for every job that was still running when n8n stopped.

Verify it's working:

```bash
# Without the secret, should return 403
curl -X GET http://localhost:5679/webhook/clip -d '{"command":"echo test"}'

# With the secret, should return 200
curl -X GET http://localhost:5679/webhook/clip \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: <your secret value>" \
  -d '{"command":"echo test"}'
```

## Verification

Check that all services are reachable before running:

```bash
curl http://localhost:11434/api/tags          # Ollama
curl http://localhost:8080                    # Stirling PDF
curl http://localhost:8881/v1/audio/voices    # Kokoro-FastAPI
curl http://localhost:8765/health             # NeMo normalizer
curl http://localhost:5679/healthz            # Bare-metal n8n
```

## Troubleshooting

### Docker Desktop: "WSL integration with distro unexpectedly stopped"

On Windows, Docker Desktop can report that WSL integration with your NixOS-WSL distribution unexpectedly stopped, typically after Docker Desktop restarts or updates while WSL keeps running. The `docker` command is then missing inside the distribution, and Docker Desktop's log repeats `waiting 1m0s for the backend socket`. This is a known Docker Desktop issue, [docker/desktop-feedback#582](https://github.com/docker/desktop-feedback/issues/582): a Docker Desktop backend that starts while the WSL VM is still running skips publishing the sockets its WSL integration connects to.

To recover:

1. Quit Docker Desktop.
2. Run `wsl --shutdown` in PowerShell.
3. Start Docker Desktop.

### Windows: Empty Project Folder in the Docker n8n

When Docker Desktop restarts while the NixOS-WSL distribution keeps running, the `n8n` container can come back with an empty `/home/node/project`, and conversions fail to find their files. Recreate the Docker services inside the distribution:

```bash
systemctl --user restart d2v-docker-services
```
