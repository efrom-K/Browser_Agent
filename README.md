<h1 align="center">Browser Agent</h1>
<p align="center"><strong>Give Chromium a task. Watch the agent work through it.</strong></p>
<p align="center">A Python browser-automation project built with Playwright and the Anthropic Messages API.</p>
<p align="center">
  <a href="#quick-start"><img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-355871?style=flat-square&amp;logo=python&amp;logoColor=white"></a>
  <a href="#how-it-works"><img alt="Playwright · Chromium" src="https://img.shields.io/badge/Playwright-Chromium-2E6049?style=flat-square"></a>
  <a href="#at-a-glance"><img alt="Text and vision modes" src="https://img.shields.io/badge/Modes-Text%20%2B%20Vision-78502F?style=flat-square"></a>
  <a href="#configuration"><img alt="Anthropic Messages API" src="https://img.shields.io/badge/API-Anthropic%20Messages-724645?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/License-MIT-424B57?style=flat-square"></a>
</p>
<p align="center"><a href="#quick-start">Quick start</a> · <a href="#how-it-works">How it works</a> · <a href="#configuration">Configuration</a> · <a href="#tests">Tests</a></p>

---

Browser Agent turns a plain-English task into a sequence of actions in a visible Chromium window. Instead of relying on selectors written for one site, it assigns short-lived numbers to the controls it can see. The model picks an action, Playwright performs it, and the agent observes the updated page before deciding what to do next. The terminal prints the action and its result so you can follow the run.

## At a glance

| Capability | What it does |
| --- | --- |
| **Live page inspection** | Lists visible links, buttons, and fields by number. Numbers are assigned again after each observation. |
| **Text by default, vision when needed** | Uses the page’s structured text by default. Vision mode adds an annotated screenshot for models that accept images. |
| **Real browser interactions** | Uses Playwright for input, scrolling, and navigation, and follows newly opened tabs. |
| **Provider configuration** | Choose Anthropic, OpenRouter, or z.ai through environment variables. No source edits required. |
| **Traceable runs** | Prints tool calls and results, keeps working notes, and stops at a configured step limit. The agent can also ask a question in the terminal. |

### Try a read-only task

```text
Open https://example.com, report the page title and its main heading,
then stop. Do not click links or submit anything.
```

## Quick start

The commands below use **Python 3.13** and PowerShell on Windows. The browser runs in a visible window, so use a desktop session.

```powershell
git clone https://github.com/efrom-K/Browser_Agent.git
cd Browser_Agent
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m playwright install chromium
```

**Check the browser first.** No model API key is needed for either of these commands:

```powershell
.\.venv\Scripts\python.exe scripts/healthcheck.py
.\.venv\Scripts\python.exe scripts/demo_perception.py
```

The first saves `runs/healthcheck.png`. The second prints the detected controls and saves `runs/demo_perception.png` with numbered overlays.

**Run the agent.** Copy the example configuration, fill in one provider’s credentials in `.env`, and start the interactive CLI:

```powershell
Copy-Item .env.example .env
.\.venv\Scripts\python.exe scripts/run_agent.py
```

Enter a task at `Task>`. Type `exit` or press Ctrl+C to quit. The CLI uses a persistent `.agent_profile/` directory, separate from your regular browser profile.

## How it works

```mermaid
flowchart LR
    A["Observe the page"] --> B["Choose one action"]
    B --> C["Run it in Chromium"]
    C --> A
    B --> D["Return a result or ask a question"]
```

- **Observe:** [Page perception](agent/browser/perception.py) numbers interactive elements and can draw those numbers on a screenshot. [Observation formatting](agent/core/observation.py) prepares what the model sees.
- **Decide:** The [agent loop](agent/core/loop.py) calls the configured model with a fixed set of browser tools. [Context trimming](agent/core/context.py) replaces older page observations with placeholders to keep long runs smaller.
- **Act:** The [tool dispatcher](agent/tools/dispatcher.py) invokes browser actions. [LLM requests](agent/core/llm_client.py) have a timeout and retry on timeout.

## Configuration

Set one provider key. If several are set, the first match in this table wins:

| Priority | Provider | API key | Model | Optional base URL |
| --- | --- | --- | --- | --- |
| 1 | Anthropic | `ANTHROPIC_API_KEY` | `ANTHROPIC_MODEL` | `ANTHROPIC_BASE_URL` |
| 2 | OpenRouter | `OPENROUTER_API_KEY` | `OPENROUTER_MODEL` | `OPENROUTER_BASE_URL` |
| 3 | z.ai | `ZAI_API_KEY` | `ZAI_MODEL` | `ZAI_BASE_URL` |

| Setting | Default | Purpose |
| --- | --- | --- |
| `AGENT_VISION` | `false` | Set to `true` to send annotated screenshots to a vision-capable model. |
| `AGENT_MAX_STEPS` | `50` | Maximum steps per task. |
| `AGENT_CONTEXT_KEEP_LAST` | `3` | Recent page observations to keep in full. |
| `AGENT_LLM_TIMEOUT` | `60` | Model request timeout in seconds. |

See [`.env.example`](.env.example) for a template and [`agent/config.py`](agent/config.py) for the actual defaults.

## Use with care

Start with read-only tasks and a fresh profile. The agent sends page observations to the configured provider, including screenshots when vision is on. The CLI prints tool inputs and results, and the persistent browser profile can retain session cookies. Keep `.env`, `.agent_profile/`, and generated output out of source control and away from shared logs.

Use only pages and accounts you are authorized to work with. Don’t assume there is a separate confirmation screen for consequential actions; keep those actions manual.

## Tests

```powershell
.\.venv\Scripts\python.exe -m pytest
```

To run the local page-perception fixtures without a provider key:

```powershell
.\.venv\Scripts\python.exe -m pytest tests/integration/test_perception.py
```

Model-backed tests are skipped if no provider API key is configured.

## License

[MIT](LICENSE) · Built by [efrom-K](https://github.com/efrom-K).
