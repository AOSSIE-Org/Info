# Local AI Coding Setup

Hosted coding agents are powerful, but heavy use gets expensive and ties you to one vendor. This
guide sets up an agentic coding environment that runs open models on your own machine, with
**VS Code**, **Ollama** and a coding agent (**Continue** or **Opencode**), and lets you add paid
models only where they help.

## 1. VS Code

Install [VS Code](https://code.visualstudio.com/) (Windows, macOS, Linux). The agents below are
VS Code extensions.

## 2. Ollama

[Ollama](https://ollama.com/) runs open models locally on CPU or, much faster, GPU (Apple Silicon,
NVIDIA, …). It also offers cloud inference, with some limits, for models too large for your machine.

```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh    # or: brew install ollama
# Windows (PowerShell)
irm https://ollama.com/install.ps1 | iex
```

Pick a model from the [library](https://ollama.com/library) (Llama, Mistral, Gemma, Qwen, DeepSeek
Coder, …). Models are cached after the first download.

```bash
ollama pull <model>
ollama run <model>
```

## 3. A coding agent

### Continue (in the editor)

[Continue](https://continue.dev/) adds chat, inline edits and agent tasks to VS Code.

1. Install the [extension](https://marketplace.visualstudio.com/items?itemName=Continue.continue)
   and open Continue from the sidebar.
2. Go to **Settings → Models → Add Model (+)**, choose **Ollama**, leave the model on
   **Autodetect** (it finds your downloaded models), and click **Connect**.

### Opencode (in the terminal)

[Opencode](https://opencode.ai/) is a terminal agent that works with many providers (OpenAI,
Anthropic, Google, Mistral, Groq, …) as well as local Ollama models, so you can mix paid and free
models.

```bash
curl -fsSL https://opencode.ai/install | bash
# or: npm i -g opencode-ai | bun add -g opencode-ai | brew install anomalyco/tap/opencode | paru -S opencode

opencode                                    # run in a project folder
ollama launch opencode                      # use Ollama, choosing the model interactively
ollama launch opencode --model <model>      # or with a given model
```

There is also an [Opencode extension](https://marketplace.visualstudio.com/items?itemName=sst-dev.opencode)
for VS Code.

## Tips

- **Allow trusted commands.** Agents ask before running shell commands. Whitelist low-risk,
  frequent ones (e.g. `git status`, `git add`, `git commit`, `git checkout`) in the agent's
  settings to avoid constant prompts.
- **Plan with a strong model, execute with a local one.** For a non-trivial task, ask a strong
  (paid) model for a detailed plan (files to change, logic, edge cases, order of steps) and save it
  as a Markdown file in the project. Then point a local model at the plan to do the work. Local
  models follow a clear plan well, so this keeps quality high and cuts paid usage a lot.
