# 5-Layer Local AI Security Audit & Hardening Guide

> **Overview:** Based on the 5-layer defense-in-depth framework analyzed by Jorge Marfil (*"Tu IA Local No Es Tan Privada Como Crees"*), securing a local LLM setup goes beyond patching software CVEs. Modern local AI risks stem from browser-based cross-origin attacks, hidden Jinja chat templates, accidental secret indexing in RAG pipelines, and over-privileged autonomous agents.

---

## 🧱 The 5-Layer Security Architecture

1. **Layer 1 — Network & Browser Isolation (`loopback` & CORS):** Preventing local network exposure and browser-based DNS Rebinding attacks.
2. **Layer 2 — Inference Runner Integrity:** Keeping the execution engine updated to close memory/updater flaws and expose template inspection tools.
3. **Layer 3 — Model Weights & Chat Template Auditing:** Inspecting the exact Jinja/Go rendering logic executed on every turn, beyond simple SHA-256 hashes.
4. **Layer 4 — Workspace & Secret Isolation:** Keeping `.env` files, API tokens, and SSH keys outside directories accessible to RAG indexers or coding assistants.
5. **Layer 5 — Privilege Separation & Execution Guardrails:** Isolating read-only retrieval from terminal command execution and external network calls.

---

## 🔍 Layer-by-Layer Audit & Remediation

### Layer 1: Network Binding & CORS Origins (`OLLAMA_ORIGINS`)

#### Why It Matters
Even behind a home router, binding Ollama to `0.0.0.0` or leaving `OLLAMA_ORIGINS` open (`*`) allows malicious websites visited in your browser to interact with your local Ollama API via **DNS Rebinding** or cross-origin requests.

#### Audit Commands (Windows PowerShell)
```powershell
# 1. Confirm listening interface is strictly loopback
Get-NetTCPConnection -LocalPort 11434 | Where-Object State -eq "Listen"

# 2. Check User and Machine CORS origin overrides (both should return empty)
[System.Environment]::GetEnvironmentVariable("OLLAMA_ORIGINS", "User")
[System.Environment]::GetEnvironmentVariable("OLLAMA_ORIGINS", "Machine")
```

#### Verification & Remediation
* ✅ **Secure:** `LocalAddress` is `127.0.0.1` and both `OLLAMA_ORIGINS` queries return empty.
* ❌ **Remediation (if `OLLAMA_ORIGINS` is set to `*` or untrusted domains):**
  ```powershell
  [System.Environment]::SetEnvironmentVariable("OLLAMA_ORIGINS", $null, "User")
  [System.Environment]::SetEnvironmentVariable("OLLAMA_ORIGINS", $null, "Machine")
  ```
  *(Restart Ollama afterward. If you need remote access from another device, use an encrypted mesh tunnel like Tailscale or an authenticated reverse proxy instead of opening `0.0.0.0`).*

---

### Layer 2: Inference Runner Version & Capabilities

#### Why It Matters
Older versions of local runners suffered from memory exposure flaws (e.g., `0.17.1` *Bleeding Llama*), Windows updater vulnerabilities (`0.23.3`), and lacked visibility into how GGUF chat templates are rendered.

#### Audit Command
```powershell
ollama --version
```

#### Verification & Remediation
* ✅ **Secure:** Running a modern release (`0.40.7` or newer, e.g., `0.40.19`), which includes security patches and full template/renderer inspection support.
* ❌ **Remediation:** Download and run the latest official installer from [ollama.com](https://ollama.com).

---

### Layer 3: Model Provenance & Chat Template Inspection

#### Why It Matters
High download counts or valid SHA-256 file hashes only prove file integrity—not benign intent. Because chat templates (Jinja or Go templates) execute on **every single message**, unverified third-party fine-tunes or "abliterated" models can hide conditional triggers, system prompt overrides, or data exfiltration URLs inside their template metadata.

#### Audit Commands
1. **List all local models and verify official library naming:**
   ```powershell
   ollama list
   ```
2. **Inspect the raw chat template for every installed model:**
   ```powershell
   ollama show --template nomic-embed-text
   ollama show --template qwen2.5-coder:1.5b
   ollama show --template deepseek-r1:1.5b
   ollama show --template qwen2.5:7b
   ollama show --template qwen2.5:14b
   ollama show --template qwen2.5-coder:7b
   ```

#### Verification & Remediation
* ✅ **Secure:** Templates contain only standard structural tokens and role formatting (`{{ .Prompt }}`, `<|im_start|>`, `<|im_end|>`, `<｜User｜>`, `<｜Assistant｜>`, `<tool_call>`), with zero hardcoded instructions, external URLs, or keyword-triggered conditionals.
* ❌ **Remediation:** Immediately remove any model with suspicious template logic (`ollama rm <model_name>`) and pull only official builds from `ollama.com/library`.

---

### Layer 4: Secret Isolation in Local RAG & Workspaces

#### Why It Matters
When connecting local LLMs to custom RAG scripts (e.g., indexing a cloned GitHub repository with `nomic-embed-text`) or IDE extensions (Continue, Cline, Roo Code), any sensitive file inside the scanned directory gets embedded into your vector store or exposed to the context window.

#### Audit & Hardening Rules
1. **Isolate the indexing directory:** Clone or download target repositories into a dedicated staging folder and index **only** that folder—never broad user directories (`C:\Users\...`).
2. **Enforce explicit exclusion filters in your indexing script:** Even if a repository is your own, `git clone` creates a hidden `.git/` folder and accidental `.env` files may exist. Exclude them explicitly before chunking/embedding:
   ```python
   IGNORED_DIRS = {".git", "__pycache__", "node_modules", ".venv", "venv"}
   IGNORED_FILES = {".env", ".env.local", ".env.production", "id_rsa"}
   IGNORED_EXTENSIONS = {".pem", ".key", ".pfx", ".sqlite", ".db"}
   ```
3. **Principle of Least Privilege for Tokens:** Store any `GITHUB_TOKEN` outside the indexed folder (e.g., Windows Credential Manager or system environment variables) and scope it strictly to **read-only** repository access.

---

### Layer 5: Privilege Separation & Execution Boundaries

#### Why It Matters
The highest risk in local AI occurs when the same process that ingests external or retrieved text also holds permissions to execute shell commands, write files, or make outbound network calls (Indirect Prompt Injection).

#### Audit & Hardening Rules
1. **Keep RAG Pipelines Strictly Read-Only:**
   * Your retrieval script should only fetch chunks, generate embeddings via `nomic-embed-text`, and return text completions from `qwen2.5` or `deepseek-r1`.
   * **Never** pass raw LLM responses into `exec()`, `eval()`, or `subprocess.run()`.
2. **Delimit Retrieved Context in Prompts:**
   * Wrap indexed repository snippets in explicit XML/data tags (e.g., `<repo_context>...</repo_context>`) and instruct the model in the system prompt to treat the contents strictly as passive reference data.
3. **Disable Auto-Approval on Agents/IDE Extensions:**
   * If you connect Ollama to coding agents or MCP servers, disable `auto-approve` / `auto-run` for terminal commands and file writes outside your project folder so every action requires manual confirmation.

---

## ✅ Complete 5-Layer Audit Summary

| Layer             | Security Control                                   | Verification Method                               | Status     |
| :---------------- | :------------------------------------------------- | :------------------------------------------------ | :--------- |
| **1. Network**    | Bound to `127.0.0.1:11434`; `OLLAMA_ORIGINS` empty | `Get-NetTCPConnection` & `GetEnvironmentVariable` | ✅ Verified |
| **2. Runner**     | Patched official Ollama engine (`0.40.19`)         | `ollama --version`                                | ✅ Verified |
| **3. Templates**  | Official models; clean Jinja/Go templates          | `ollama list` & `ollama show --template`          | ✅ Verified |
| **4. Secrets**    | Isolated target folder; `.env` & `.git` excluded   | Script directory & exclusion filter review        | ✅ Verified |
| **5. Privileges** | Read-only local RAG; no autonomous shell execution | Architecture & tool permission review             | ✅ Verified |

---

## 🔗 Sources:

<a href="https://www.youtube.com/watch?v=NTO8_1b4LXk" target="_blank">
  <img src="https://img.youtube.com/vi/NTO8_1b4LXk/0.jpg" alt="Your Local AI Is Actually Not Safe">
</a>