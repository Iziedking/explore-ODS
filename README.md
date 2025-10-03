# 🌌 Beginner-Friendly Guide to Testing OpenDeepSearch (ODS) on Ubuntu VPS

OpenDeepSearch (ODS) is an open-source, lightweight search tool powered by large language models (LLMs). It's designed for AI agents to perform deep web searches, handling both simple (single-hop) and complex (multi-hop) queries efficiently. It integrates well with tools like SmolAgents and uses providers like Serper or SearXNG for searching, plus rerankers for better results.

This guide prioritizes **getting you testing ODS quickly** via CLI or Web UI on your Ubuntu VPS. We'll start with the minimal steps to run tests, then cover full setup, exploration, and advanced options later. ensure Ubuntu 22.04+ and SSH access (`ssh user@your-vps-ip`). See how to set up a free Azure VPS [here](https://x.com/Iziedking/status/1974104162435481773).

**Quick Note:** You'll need API keys for full functionality (free tiers available see below). Testing takes less than 15 mins if prerequisites are met.

## Step 1: Quick Prerequisites for Testing

To jump straight into testing, ensure these basics:

- **Python 3.10+**: `python3 --version`. Install if needed:
  ```bash
  sudo apt update && sudo apt install -y python3-venv python3-pip
  ```

- **Git**: `git --version`. Install if needed:
  ```bash
  sudo apt install git
  ```
- **API Keys** (get these now for immediate testing):
  - Search: [Serper.dev](https://serper.dev) (2,500 free credits) → Copy your API key.
    <img width="1256" height="652" alt="image" src="https://github.com/user-attachments/assets/579d0de7-9352-428f-bd26-41e3443fccc5" />
  - Reranker: [Jina AI](https://jina.ai) (free tier) → Copy API key.
    <img width="1286" height="668" alt="image" src="https://github.com/user-attachments/assets/b2e0367b-e35b-4bf2-ba38-fb6f9cd5483d" />
  - LLM: [OpenRouter](https://openrouter.ai) (free credits) → Copy API key; use model like `openrouter/google/gemini-2.0-flash-001`.
    <img width="1093" height="538" alt="image" src="https://github.com/user-attachments/assets/74b799ff-fe8f-43ca-8bb6-858d37a17d40" />

- VPS Resources: At least 2GB RAM; check with `free -h` while setting up VPS from Azure.

## Step 2: Minimal Install for Testing

1. Navigate to your project folder:
   ```bash
   cd ~ || mkdir ~/test_ods && cd ~/test_ods
   ```

2. Clone the repo:
   ```bash
   git clone https://github.com/sentient-agi/OpenDeepSearch.git
   cd OpenDeepSearch
   ```

3. Create & activate virtual env:
   ```bash
   python3 -m venv ods_env
   source ods_env/bin/activate
   ```

4. Install uv (fast pip alternative):
   ```bash
   pip install uv
   ```

5. Install ODS & deps:
   ```bash
   uv pip install -e .
   uv pip install -r requirements.txt
   ```
   - Installs `opendeepsearch`, Torch, LiteLLM, Gradio, etc.
   - CPU-only fix if needed: Add `--index-url https://download.pytorch.org/whl/cpu` to the `uv pip install` commands.

6. Test install:
   ```bash
   python -c "from opendeepsearch import OpenDeepSearchTool; print('Success')"
   ```
   (No errors = good.)

   if you see error, read the import required and then:
   ```bash
    uv pip install <the_missing_module>
   ```

## Step 3: Set Up Environment Variables (For Testing)

Run these exports in your active env (replace with your keys):

```bash
export SERPER_API_KEY='your-serper-api-key-here'
export JINA_API_KEY='your-jina-api-key-here'
export OPENROUTER_API_KEY='your-openrouter-key-here'
export LITELLM_DEFAULT_MODEL='openrouter/google/gemini-2.0-flash-001'
```

- For persistence: Add to `~/.bashrc` and `source ~/.bashrc`.
- To add to `~/.bashrc`:
- Install nano ```sudo apt install nano```
- then:
  ```bash
  nano ~/.bashrc
  ```
  - scroll down and paste the export lines.
  - Save: `Ctrl + O`, then `Enter`; Exit: `Ctrl + X`.
 
 ```
 source ~/.bashrc 
 ```

## Step 4: Test Running ODS (CLI & Web UI)

Now, test with a simple query: "What is the fastest land animal?"

### 4.1: CLI Test (Quick & Scriptable)

- In activated env:
  ```bash
  python
  ```

- Run this Python code:
  ```python
  from opendeepsearch import OpenDeepSearchTool

  search_agent = OpenDeepSearchTool(
      model_name="openrouter/google/gemini-2.0-flash-001",
      reranker="jina"
  )
  
  if not search_agent.is_initialized:
      search_agent.setup()
  
  result = search_agent.forward("Fastest land animal?")
  print(result)

  ```

  you can store this code in a file. here is how
  ```bash
   nano quick_test.py
  ```

  ```bash
   python quick_test.py
  ```
expected result:
<img width="794" height="273" alt="image" src="https://github.com/user-attachments/assets/ed85571c-4233-454a-b090-c4b4c8169c50" />

- **Expected Output:** Search summary with sources. If errors, check keys/internet:
  ```bash
  ping google.com
  ```

### 4.2: Web UI Test (Interactive Gradio Demo)

- From repo root (activated env):
  ```bash
  python gradio_demo.py --search-provider serper --reranker jina --model-name openrouter/google/gemini-2.0-flash-001
  ```


- Public access: Allow port if UFW enabled:
- also check security group inbound rules on Azure
    ```bash
    sudo apt install ufw
    sudo ufw allow 7860
    ```
    Then visit `http://your-vps-ip:7860`. on your browser

- **Test It:** Type "Fastest land animal?" in chat. Toggle "Pro Mode" for deep searches.
- Customize: Add `--deep-search` for always-deep mode.

**Success?** Great! ODS is running! Move to full setup below.

## Step 5: Full Setup & Exploration

With testing done, deepen your setup:

### 5.1: Advanced Environment (Optional)

- Use PDM for lockfiles:
  ```bash
  curl -sSL https://raw.githubusercontent.com/pdm-project/pdm/main/install-pdm.py | python3 -
  pdm init  # Follow prompts
  pdm install
  eval "$(pdm venv activate)"
  ```

### 5.2: Explore the Repo

- **README.md**: 
  ```bash
  cat README.md
  ```
  features, modes.

- **gradio_demo.py**:
  ```bash
  cat gradio_demo.py
  ```
  UI code.

- Core:
  ```bash
  python
  ```
  ```python
  from opendeepsearch import OpenDeepSearchTool
  help(OpenDeepSearchTool)
  exit()
  ```

- Tests:
  ```bash
  uv pip install pytest
  pytest tests/
  ```


### 5.3: Advanced Testing (Integrate with SmolAgents)

- Install:
  ```bash
  uv pip install smolagents
  ```

- Save/run `test_agent.py`
- use ```nano test_agent.py```
- 
  ```python
  from opendeepsearch import OpenDeepSearchTool
  from smolagents import CodeAgent, LiteLLMModel

  search_agent = OpenDeepSearchTool(model_name="openrouter/google/gemini-2.0-flash-001", reranker="jina")
  if not search_agent.is_initialized:
      search_agent.setup()

  model = LiteLLMModel("openrouter/google/gemini-2.0-flash-001", temperature=0.1)
  agent = CodeAgent(model=model, tools=[search_agent])
  result = agent.run("Write a Python function to find the fastest land animal using search.")
  print(result)
  ```
- run ```test_agent.py```

---

## Troubleshooting & Next Steps

- **Errors:** API keys, env activation (`source ods_env/bin/activate`), resources (`sudo apt install htop; htop`).
- **VPS Tips:** Use `tmux` (`sudo apt install tmux`) for background runs; monitor firewall (`sudo ufw status`).
