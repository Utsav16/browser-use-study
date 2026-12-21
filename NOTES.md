# Study notes: browser-use

Working notes for reading the code. The explanation is in [LEARNING.md](LEARNING.md).

## Facts

| | |
| --- | --- |
| Original repository | [browser-use/browser-use](https://github.com/browser-use/browser-use) |
| Snapshot commit | `68dd14f0b5203a086dac0f50acee6b3322e4bd7f` (2026-12-16) |
| Licence | MIT (`LICENSE`) |
| Stars when studied | 123,952 |
| Languages | Python 1.7 MB, Dockerfile 10 KB, Shell 10 KB |
| Files in snapshot | 141 |

## Reading order

1. `examples/simple.py`: The whole public surface in use: Agent, run_sync, final_result. Note the two setups in the comment: cloud browser, or your own model and a local browser.
2. `browser_use/agent/prompt.py`: Read SYSTEM_PROMPT slowly. It is the specification of the agent's behaviour: the helper list, the rule that page content is evidence and not instructions, checkpoints, and how to finish.
3. `browser_use/agent/views.py`: The fields of AgentHistoryList and the four status values. This tells you what a run can end as.
4. `browser_use/agent/loop.py`: Start with the Session dataclass and the python function. Then read _outputs for the delivery tools, BrowserLoop.before_model_request for the budget logic, build_agent, and run.
5. `browser_use/repl/session.py`: Repl._start: how the worker is launched, how it connects back over a local port, and how the token is checked. Then close, to see how a hung worker is ended.
6. `browser_use/tools.py`: Tools.action. See how a function becomes a tool and which mistakes are refused when it is registered.
7. `browser_use/__init__.py`: The module-level __getattr__ and the _REMOVED table: a pattern for guiding users through a breaking release.

## Key files

| File | Role |
| --- | --- |
| `browser_use/agent/loop.py` | The core. Session state, the python tool, delivery tools and checks, the BrowserLoop and Compaction capabilities, build_agent and run. |
| `browser_use/agent/prompt.py` | The system prompt and the extra prompt pieces for secrets, downloads, captchas and web search. |
| `browser_use/repl/session.py` | The Repl class: worker start-up, the token handshake, calls with timeouts, shutdown, and secret redaction helpers. |
| `browser_use/repl/worker.py` | The REPL worker process and the helpers placed in the model's namespace. |
| `browser_use/tools.py` | The Tools class and its action decorator for custom tools. |
| `browser_use/agent/views.py` | AgentHistoryList, the result of a run. |
| `browser_use/agent/service.py` | Defines the Agent class that users create. Not read for these notes. |
| `browser_use/__init__.py` | Public names, lazy imports and the table of removed 0.x names. |
| `examples/simple.py` | A five-line working example and its setup commands. |

## Run it locally

These steps come from the project's own instructions. They were not executed while writing these notes.

Prerequisites:

- Python 3.12 and the uv tool, as used in the setup comment of `examples/simple.py`.
- For the default setup: a Browser Use Cloud login or a BROWSER_USE_API_KEY. The default model and the cloud browser are paid services.
- For a local setup instead: your own model key and a local browser, passed as `Agent(task, llm=ChatOpenAI(...), browser=Browser('chromium'))`.

Steps:

1. Create a project and install the library: `uv init --python 3.12 my-agent && cd my-agent && uv add 'browser-use==1.0.12'`.
2. Sign in with `uv run browser-use login`, or set BROWSER_USE_API_KEY.
3. Copy `examples/simple.py` into the project and run it with uv. The example does not state the run command; `uv run simple.py` is the usual form.
4. Read the result with `result.final_result()`, and check `result.status`, `result.steps` and `result.cost_usd`.

## Check yourself

You should be able to answer these after studying the code.

1. Which single tool does the model use to act, and where is that tool's function defined?
2. What is lost and what survives when a cell times out?
3. What is the difference between finish and finish_from_repl, and when is each the better choice?
4. At what point in a run does the delivery-only turn start, and what changes in the request the model receives?
5. Name two things check_delivery refuses, and explain why it refuses only once per run.

## Glossary

- **CDP**: Chrome DevTools Protocol. The low-level interface for controlling Chrome: navigating, reading the page, sending mouse and keyboard events.
- **REPL**: Read-eval-print loop. An interactive session that runs code piece by piece and keeps variables between pieces.
- **Cell**: One piece of Python the model sends to the REPL in a single tool call.
- **Pydantic AI**: The Python agent framework this project is built on. It runs the model, tool and result loop.
- **Capability**: In this code, a class with hooks that run around each model request. BrowserLoop and Compaction are capabilities.
- **ModelRetry**: An exception a tool raises to send an error message back to the model so it can try again.
- **Delivery turn**: The final model request, in which only the tools that return the result are allowed.
- **Compaction**: Replacing the older part of a long conversation with a summary so it fits the model's context window.
- **Accessibility tree**: The browser's structured description of a page's elements with their roles and names. The prompt tells the model to prefer it for finding elements.
- **Checkpoint**: A helper that saves a partial result to a file so it survives a timeout.

## Lessons recorded

- An agent can act through one code-execution tool instead of many fixed actions
- Running model code in a separate killable process keeps a hung step from ending the run
- Returning a value by reference from the REPL avoids copying large results through the model
- Reserving the end of the time budget for delivery makes timeouts return results
- Tools can refuse detectable bad output and ask the model to fix it, with a limit on repeats
- Old screenshots and long histories must be pruned or summarised to fit the context window
- Passing secrets by name and redacting values limits exposure but is not a sandbox

## How these notes were made

Drafted on 2026-12-21 with repo-scout, using Claude (claude-fable-5-2 via a Kiro session), from a reading of 8 of the 141 files at the snapshot commit. Every file path cited was checked against the repository. The draft can still be wrong about what the code does. Correct it as you study.
