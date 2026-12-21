# Learning notes: browser-use

Browser Use is an open-source agent that completes tasks on real websites by having a language model write Python that drives a Chrome browser.

Source: [browser-use/browser-use](https://github.com/browser-use/browser-use) at commit `68dd14f` (2026-12-16). Licence: MIT. Skills practised here: LLM agents and tool use.

Reading order, key files and setup steps are in [NOTES.md](NOTES.md).

## The problem

Many tasks people want to automate live on websites that have no API: filling forms, booking slots, collecting data from pages. Scripted automation breaks when a page changes, and a fixed set of browser actions cannot cover every page. An agent has to read the page, act, check what happened and recover from mistakes, all inside a time and cost budget, and still hand back a usable result when it runs out of either.

## How it works

The agent has one main tool, `python`. The system prompt in `browser_use/agent/prompt.py` tells the model it is a web coding agent with a persistent Python REPL in which browser helpers are already imported: open a tab, run JavaScript in the page, send raw Chrome DevTools Protocol commands, click at coordinates, take a screenshot. When you call `Agent(task).run_sync()`, `build_agent` in `browser_use/agent/loop.py` creates a Pydantic AI agent with that prompt, the `python` tool and two delivery tools. `run` then starts the conversation under an overall timeout. Each model turn usually contains one `python` call. The `python` function passes the code to `Repl.call` in `browser_use/repl/session.py`, which sends it to a separate worker process and waits for the output, any error and any screenshots. Those go back to the model as the tool result, and the model writes the next cell. Variables survive between cells, so the model can build up data step by step. A capability class, `BrowserLoop`, runs before every model request. It drops old screenshots, and when 90% of the time budget or the step limit is reached it forces a final turn in which only delivery is allowed. The model ends the task with `finish_from_repl`, which evaluates an expression in the REPL and validates the value against the requested result type, or with `finish`. `run` returns an `AgentHistoryList` holding the status, the answer, usage and cost.

## Architecture

| Component | What it does | Where |
| --- | --- | --- |
| Public API | Exposes Agent, Browser, Tools and the model classes through lazy imports. Names removed since version 0.x raise an error that names the 1.0 replacement. | `browser_use/__init__.py`, `browser_use/agent/service.py` |
| System prompt | Tells the model how to work: which browser helpers exist, how to find and click elements, how to checkpoint partial results, how to treat page content, and how to deliver. | `browser_use/agent/prompt.py` |
| Agent loop | Builds the Pydantic AI agent, defines the python tool and the delivery tools, enforces time and step budgets, retries provider errors, prunes screenshots and compacts long histories. | `browser_use/agent/loop.py` |
| REPL, parent side | Starts the worker process, authenticates its connection with a random token, sends cells to it one at a time, and kills and restarts it when a cell hangs. | `browser_use/repl/session.py` |
| REPL worker | The child process that executes the model's Python with the browser helpers in its namespace. Only its module description and function list were read for these notes. | `browser_use/repl/worker.py` |
| Custom actions | Lets a developer register plain functions as extra tools with a decorator, and rejects 0.x usage patterns when the function is registered. | `browser_use/tools.py` |
| Result object | The dataclass a run returns: status, text, structured output, steps, duration, usage, cost, partial result, error and the message transcript. | `browser_use/agent/views.py` |
| Browser | Starts or attaches to the browser the agent drives. The example names a local Chromium, the user's own Chrome and a cloud browser. This folder was not read for these notes. | `browser_use/browser` |

## Data flow

1. The caller creates `Agent(task)` and calls `run_sync()`, as in `examples/simple.py`.
2. `build_agent` creates a Pydantic AI agent with the system prompt, the `python` tool, any custom tools, the output tools `finish_from_repl` and `finish`, and a list of capabilities chosen by the kind of model.
3. `run` starts the agent under `asyncio.timeout(session.timeout_s)` with a request limit of `max_steps + 1`. A `Session` object carries the REPL and the budgets as the agent's dependencies.
4. The model replies with a `python` tool call. `python` computes how much time is left before the delivery turn and calls `repl.call('exec', code, timeout)`.
5. The worker process runs the cell and returns output, error and images. `python` returns the text and the screenshots to the model as the tool result.
6. Before each model request, `BrowserLoop.before_model_request` prunes old screenshots and checks the budgets. When the step limit or 90% of the time is reached, it marks the session as finalizing and restricts the tool choice to the delivery tools.
7. The model delivers. `finish_from_repl` evaluates an expression in the REPL and validates it. `check_delivery` and `check_split_delivery` can refuse a delivery once and ask the model to fix it.
8. `run` builds the `AgentHistoryList`. If nothing was delivered it falls back to the last saved partial result. Secret values are replaced in the text, the error and the messages.

## What this project teaches

### Code as the action space

Most agents give the model a fixed list of tools such as click, type and scroll. Here the model gets one tool that runs Python, with browser helpers and raw protocol access inside it. The model can combine several steps in one cell, write its own helper functions and process data in Python, so one model turn does more work. The cost is that the model's code runs on your machine. See `browser_use/agent/prompt.py`.

### A persistent REPL in a process you can kill

The code runs in a child process that keeps its variables between calls. The parent starts it with subprocess.Popen in its own process group, and the worker connects back to a local port and proves itself with a random token. If a cell hangs, the parent kills the worker and starts a new one. The run continues, although the variables are lost. Files and the browser survive. See `browser_use/repl/session.py`.

### Delivering a value by reference

A model that has collected 500 records in a variable would have to print them all again to return them, which is slow, costly and invites copying errors. finish_from_repl takes a Python expression, evaluates it in the REPL and validates the result against the requested type. The data never passes through the model's output. See `browser_use/agent/loop.py`.

### Budgets with a forced delivery turn

A run has a time budget, a step limit and a timeout per cell. Session.delivery_at reserves the last part of the time budget, 10% on a long run. When that point or the step limit is reached, the next model request is restricted to the delivery tools and the model is told to hand over what it has. A run that runs out of time therefore usually returns a result instead of nothing. See `browser_use/agent/loop.py`.

### Repairing bad output by asking again

When the model's delivery is wrong in a way code can detect, the tool raises ModelRetry with a message that says what is wrong. Examples in this code: an empty or placeholder answer, an answer that links to files that do not exist in the workspace, an expression that fails, a value that does not match the schema. The model sees the message and tries again. Some of these checks fire only once per run so they cannot loop. See `browser_use/agent/loop.py`.

### Keeping the context small

Screenshots are large. Once enough tool results carry images, only the most recent ones are kept and older ones are replaced by a short text marker. For long runs, the Compaction capability replaces everything before the last two exchanges with one checkpoint message containing a summary. The pruning is done in batches so the start of the conversation stays identical between prunes and the provider's prompt cache keeps working. See `browser_use/agent/loop.py`.

### Trust boundaries for an agent that reads the web

The prompt states that page content is evidence, not instructions. Secrets are passed by name: the model calls type_secret with a name and the value is typed without being printed, and values are replaced with a placeholder in output and in the final messages. The module description is open about the limit: this is not a sandbox, and model-written Python can read local files. See `browser_use/repl/session.py`.

## Design decisions and their cost

- **One Python tool instead of a set of browser actions.** Why: The prompt says there is no Playwright and no hidden selector or action engine. The model reads pages through the accessibility tree and JavaScript and acts through raw protocol commands, so it is not limited to actions someone predefined. Cost: The model's code runs with your user's rights. The authors say in `browser_use/repl/session.py` that this is not a sandbox.
- **Run the REPL as a separate process that connects back over a local socket.** Why: A hung cell can be killed without ending the run, and the same transport works on Windows, macOS and Linux because no file descriptors are inherited. Cost: A killed worker loses all variables. There is extra code for start-up, authentication, process groups and clean-up.
- **Give tools and output an effectively unlimited retry count, and bound the run by steps and time instead.** Why: Comments in `browser_use/tools.py` and `build_agent` record that small retry budgets ended paid runs after two bad calls in a row. Cost: A confused model can spend many steps on retries before the step limit or the timeout stops it.
- **Reserve the end of the time budget for a delivery-only turn.** Why: A run that hits its limit should still return what it found. Partial results saved with checkpoint are used as a fallback. Cost: Work in progress is cut off, and part of every budget cannot be used for browsing.
- **Handle each provider's quirks in the loop.** Why: The loop supports several model providers. Retry rules, forced tool choice, reasoning settings and streaming differ between them, and the comments cite specific failures that each rule fixed. Cost: `browser_use/agent/loop.py` is long and mixes delivery, retries, compaction and pricing in one module, which makes it harder to read and to change.

## Make it yours

Reading the code is the first half. Building one of these on top is what you show and explain as your own work.

### 1. An evaluation harness for runs (medium)

Write a small harness that runs a fixed list of tasks several times each and reports the completion rate, the agent's own success verdict, steps, duration and cost per task. Use the `after_tool` hook on Session to record every cell, and count how often each delivery repair fired.

Why it matters: Measuring an agent is the skill job posts ask for most after building one. You would be able to say how reliable the agent is on your tasks, with numbers.

Start in: `browser_use/agent/loop.py`, `browser_use/agent/views.py`.

### 2. A source check on the final answer (large)

Extend `check_delivery` so that web addresses cited in the final answer are compared with the addresses the session actually loaded. If the answer cites a page the browser never opened, refuse the delivery once and list the unvisited addresses. The files read for these notes do not show an existing log of loaded addresses, so recording one is part of the work.

Why it matters: It turns the prompt's rule that the agent must not invent sources into a check done by code. That is a concrete guard against made-up citations.

Start in: `browser_use/agent/loop.py`, `browser_use/repl/session.py`.

### 3. An approval step for cells that change things (medium)

Add an option that pauses before a cell runs when its code contains calls that act on the page, such as clicking, typing or raw input commands. Show the code to the user and continue only on approval. Reading cells run without a pause.

Why it matters: Agents that act on real sites need a human check for risky steps. This shows you can add a control without breaking the loop's timing.

Start in: `browser_use/agent/loop.py`.

## Explain it in an interview

### Two-minute pitch

I studied Browser Use, an open-source agent that does tasks on real websites. What makes it different is that the model does not get a list of browser actions. It gets one tool that runs Python in a persistent session, with browser helpers already loaded, so it writes code to read a page, click and collect data. I traced how a run works: the loop that passes each piece of code to a separate worker process, the rule that forces the agent to hand over a result before its time runs out, and the checks that refuse an empty or made-up answer and ask the model to fix it. On top of that I built an evaluation harness that runs a set of tasks several times and reports how often the agent finishes, how many steps it needs and what it costs. That let me see where it fails and why.

### Questions to expect

**Why give the model a Python REPL instead of tools like click and type?**

A fixed tool list limits the agent to what someone predefined, and every action costs a full model turn. With Python the model can combine reading, acting and checking in one cell, keep data in variables and write helpers. The prompt states there is no hidden selector or action engine. The cost is that model-written code runs on the user's machine, which the authors say is not a sandbox.

**What happens when the code the model wrote hangs?**

Each cell has a timeout, 120 seconds by default, capped by the time left before the delivery turn. The REPL runs in a child process in its own process group. On a timeout the parent kills that process and starts a new one. The run goes on, but variables are lost. Files in the workspace and the browser itself survive, and the prompt tells the model to save partial results with checkpoint for this reason.

**How does the agent return a large result without rewriting it?**

Through finish_from_repl. The model passes a Python expression, such as the name of a variable. The loop evaluates it in the REPL, validates the value against the requested result type with a Pydantic TypeAdapter, and returns it. If the expression fails or the value does not match, the tool raises ModelRetry with the error and the model tries again.

**How does a run end when it runs out of time?**

The loop does not wait for the hard timeout. Session.delivery_at marks a point before the end, at 90% of the budget on a long run. Before each model request, BrowserLoop checks that point and the step limit. Once either is reached it marks the session as finalizing, adds a message telling the model to deliver now, and restricts the tool choice to the two delivery tools. If nothing is delivered even then, run falls back to the last saved partial result.

**What stops the agent from returning a useless answer?**

Two checks in the delivery path. check_delivery refuses an answer that is empty or a placeholder, or a structured result with no values in it, and an answer that links to files that do not exist in the workspace. check_split_delivery refuses a delivery sent in the same response as another tool call after it. Each raises ModelRetry once per run. They catch form, not truth: an answer can pass and still be wrong.

**How is the conversation kept within the model's context window?**

Two mechanisms. Old screenshots are replaced by a text marker once enough tool results carry images, in batches so the cached start of the conversation stays unchanged. For long runs a Compaction capability replaces everything before the last two exchanges with one checkpoint message built from a summary. A context-window error from the provider forces one compaction and the same request again.

**How does it deal with secrets and with instructions hidden in web pages?**

Secrets are given to the model by name only. It calls type_secret with a name and the value is typed into the field without being printed. Values are replaced with a placeholder in cell output and in the final messages. For hidden instructions, the system prompt says page content is evidence, not instructions. That is a prompt-level defence, and the code is clear that the REPL is not a sandbox.

**What would you change in this codebase?**

The loop module is long and holds delivery, retries, compaction and cost calculation together, with many provider-specific branches. I would move provider retry rules and compaction into their own modules with tests that state each rule. I would also add a check done by code that sources cited in the answer were actually visited, since the prompt asks for that but nothing in the files I read enforces it.

## Limitations

- Model-written Python runs with the user's rights. The authors state in `browser_use/repl/session.py` that the REPL is not a sandbox and that the code can read local files.
- A cell timeout or worker exit loses all REPL variables. Recovery depends on the model having saved checkpoints.
- The delivery checks test the form of an answer, not whether it is true.
- The defence against instructions hidden in pages is a sentence in the system prompt. The files read show no check done by code.
- `browser_use/agent/loop.py` is long and contains many provider-specific rules, which raises the cost of changes.
- The default setup in `examples/simple.py` depends on the vendor's paid cloud model and cloud browser.
- Coverage of these notes: six files were read in full. `browser_use/agent/loop.py` and `browser_use/repl/session.py` were read in part. `browser_use/agent/service.py`, `browser_use/repl/worker.py`, `browser_use/agent/judge.py` and the `browser_use/browser` folder were not read beyond their outlines, so the Agent class, the judge and browser start-up are not explained here.
