# LLMAgentic – Agentic LLM plug‑in for Unreal Engine 5.6  

A **single‑node Blueprint** (`RunAgentPrompt`) that talks to a large‑language model (OpenAI, Anthropic, or a local GGML server) and can invoke any in‑engine **tool** you expose (maps, landscape sculpting, animation, Gameplay Ability System, Level Sequencer, HUD, actor spawning, and more).  

The whole system lives inside a **normal UE plug‑in** (`LLMAgentic`). No engine source changes are required.  

---  

## 📦 Features  

| Feature | Description |
|---------|-------------|
| **One Blueprint node** (`RunAgentPrompt`) | Sends a prompt to the LLM, receives a JSON block, parses it and returns a `FAgentResult` struct. |
| **Tool‑registry** | Register any C++ class that implements `IAgentToolInterface`; the LLM can call it by name. |
| **Ready‑made tools** | *CreateMap*, *SculptLandscape*, *MoveTo*, *PlayMontage*, *ActivateAbility*, *PlaySequence*, *ShowHUDMessage*, *SpawnActor*. |
| **Remote or local inference** | Use OpenAI/Claude APIs out‑of‑the‑box, or run a **local `llama.cpp` server** with a GGML model for offline operation. |
| **Cross‑platform** | Works on Windows, macOS, Linux, iOS, Android (and consoles if you use the remote API). |
| **Extensible** | Add new tools by subclassing `UObject` and implementing `IAgentToolInterface`. No changes to the prompt template are needed – the prompt automatically lists every registered tool each turn. |
| **Safety** | Only whitelisted tools can be executed; unknown tool names are ignored and logged. |

---  

## 📋 Prerequisites  

| Platform | Required software |
|----------|-------------------|
| **All** | **Epic Games account** (to accept the UE 5.6 EULA) |
| **Windows** | Visual Studio 2022 (Desktop C++ workload) |
| **macOS** | Xcode 14+ (Command‑Line Tools) |
| **Linux** | clang ≥ 12, CMake, make |
| **iOS / Android** | Xcode / Android Studio (for packaging) |
| **Optional (offline GGML)** | `llama.cpp` (built from source) and a `.ggml` model file (e.g., Llama 3‑8B‑Instruct). |

---  

## 🚀 Quick‑Start Guide  

### 1️⃣ Create the repository (if you haven’t already)  

```bash
# 1️⃣ Create the repo on GitHub (replace <YOUR_USER> with your username)
gh repo create <YOUR_USER>/LLMAgentic-UE5.6 --public --confirm

# 2️⃣ Clone it locally
git clone https://github.com/<YOUR_USER>/LLMAgentic-UE5.6.git
cd LLMAgentic-UE5.6
