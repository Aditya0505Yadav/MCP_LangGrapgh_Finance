# Code tour: how every file connects (plain English)

Open this file and click any link to jump to the code. Each stop has three lines:
**What it is** (plain words), **Talks to** (who it hands over to) and **The line that connects it**
(one real line of code, with a link).

## The idea in one picture

Think of the app as a small restaurant.

| Restaurant | In the app |
|---|---|
| Front desk takes the order | the web page and FastAPI |
| Manager | `AnalysisService` |
| Recipe board | LangGraph |
| Runners fetch ingredients | the two fetch steps |
| Supplier | the MCP server and Yahoo Finance |
| Calculator | `metrics.py` |
| Three writers | the three Claude agents |
| Checker | the `validate` step |
| Notebook | PostgreSQL |

**The whole chain:** `launch.py` → `config` → `runtime` builds everything. Then a request goes
`main.py` → `service.py` → `graph.py` → `nodes.py` → MCP client → MCP server → provider → Yahoo.
After that: `metrics.py` → agents → `validate` → writer. At the end `dashboard.py` and
`report_docx.py` show the result, and the database plus observability files note everything on the way.

---

## Part A: Starting up

### 1. [launch.py](../launch.py)
- **What it is:** the start button. It starts the supplier, then the front desk, then opens your browser.
- **Talks to:** the MCP server and the web app (`app/main.py`).
- **The line that connects it:** [launch.py line 52](../launch.py#L52) starts the supplier, and [line 64](../launch.py#L64) starts the web app.
  ```python
  mcp = subprocess.Popen([PY, "-m", "mcp_server.server"], env=os.environ.copy())
  ```

### 2. [app/config.py](../app/config.py)
- **What it is:** reads your `.env` file (API key, database, model name). Every other file asks this one.
- **Talks to:** nothing. It is only read by others.
- **The line that connects it:** [config.py line 27](../app/config.py#L27) holds the API key setting.
  ```python
  anthropic_api_key: str = Field(default="replace_locally")
  ```

### 3. [app/runtime.py](../app/runtime.py)
- **What it is:** at startup it builds every part once (database, agents, recipe board, manager) and joins them.
- **Talks to:** `graph.py` (builds the recipe board), `service.py` (builds the manager), the three agents, the database.
- **The line that connects it:** [runtime.py lines 59-60](../app/runtime.py#L59).
  ```python
  graph = build_graph(deps, checkpointer)
  self.service = AnalysisService(settings=..., graph=graph, ...)
  ```

### 4. [app/eventloop.py](../app/eventloop.py)
- **What it is:** a small Windows fix so the database library works. You can skip it in an interview.

---

## Part B: The front desk

### 5. [app/dashboard.py](../app/dashboard.py) (the ticker page)
- **What it is:** contains the page with the ticker box. When you click Analyze, a script sends your ticker to the app.
- **Talks to:** `app/main.py` (the receiving end).
- **The line that connects it:** [dashboard.py line 160](../app/dashboard.py#L160) (shortened here).
  ```js
  fetch('/analyses', { method: 'POST', body: JSON.stringify(body) })
  ```

### 6. [app/main.py](../app/main.py)
- **What it is:** the front desk. It receives the ticker and passes it to the manager.
- **Talks to:** `service.py`.
- **The line that connects it:** [main.py line 110](../app/main.py#L110), inside [`create_analysis`](../app/main.py#L102).
  ```python
  result = await svc.execute_run(created["run_id"])
  ```

---

## Part C: The manager

### 7. [app/service.py](../app/service.py)
- **What it is:** the manager. It writes a new entry in the notebook, then starts the workflow. It also handles retrying a failed run and stops two runs of the same job from clashing.
- **Talks to:** the database (to record the run) and LangGraph (to run it).
- **The line that connects it:** [service.py line 157](../app/service.py#L157) is where LangGraph starts.
  ```python
  result = await self.graph.ainvoke(graph_input, config)
  ```
- **Also see:** [`create_run`](../app/service.py#L67), [`execute_run`](../app/service.py#L194), [`resume_run`](../app/service.py#L203).

---

## Part D: The recipe board (LangGraph)

### 8. [app/workflow/graph.py](../app/workflow/graph.py)
- **What it is:** the drawing of the whole workflow: which step is first, which two run side by side, which one waits for both.
- **Talks to:** `nodes.py` (the steps) and the database (automatic saving).
- **The lines that connect it:** [lines 52-53](../app/workflow/graph.py#L52) start two steps at once, and [line 65](../app/workflow/graph.py#L65) turns on saving.
  ```python
  builder.add_edge("ingest", "market_fetch")
  builder.add_edge("ingest", "research_fetch")
  return builder.compile(checkpointer=checkpointer)
  ```

### 9. [app/workflow/state.py](../app/workflow/state.py)
- **What it is:** the shared clipboard the steps write their results onto. Each step writes only to its own boxes.
- **Talks to:** every step in `nodes.py`.
- **The line that connects it:** [state.py line 18](../app/workflow/state.py#L18).
  ```python
  class AnalysisState(TypedDict, total=False):
  ```

### 10. [app/workflow/deps.py](../app/workflow/deps.py)
- **What it is:** a toolbox holding everything the steps need (database, agents, MCP client). Steps use it and never create their own.
- **Talks to:** `runtime.py` fills it; `nodes.py` uses it.
- **The line that connects it:** [deps.py line 22](../app/workflow/deps.py#L22).
  ```python
  class WorkflowDeps:
  ```

### 11. [app/workflow/nodes.py](../app/workflow/nodes.py)
- **What it is:** the actual steps, one function each: [`ingest`](../app/workflow/nodes.py#L56), [`market_fetch`](../app/workflow/nodes.py#L72), [`research_fetch`](../app/workflow/nodes.py#L95), [`market_analysis`](../app/workflow/nodes.py#L119), [`research_analysis`](../app/workflow/nodes.py#L141), [`validate`](../app/workflow/nodes.py#L164), [`writer`](../app/workflow/nodes.py#L212), [`incomplete`](../app/workflow/nodes.py#L255).
- **Talks to:** the MCP client (fetch), `metrics.py` and the agents (analysis), the database (writer).
- **The lines that connect it:**
  - Fetch → supplier: [line 77](../app/workflow/nodes.py#L77) `data = await self.d.mcp_client.call_tool(`
  - Analysis → calculator and writers: [lines 128-129](../app/workflow/nodes.py#L128)
    ```python
    metrics = compute_stock_metrics(state["market_data"])
    out = await self.d.market_agent.analyze(
    ```

---

## Part E: Getting the data

### 12. [app/mcp/client.py](../app/mcp/client.py)
- **What it is:** the runner's phone to the supplier. It makes the call, handles timeouts and retries.
- **Talks to:** the MCP server over the network.
- **The line that connects it:** [client.py lines 113-116](../app/mcp/client.py#L113).
  ```python
  async with Client(self._transport(headers)) as client:
      res = await client.call_tool(tool_name, args, raise_on_error=False)
  ```

### 13. [mcp_server/server.py](../mcp_server/server.py)
- **What it is:** the supplier's counter. It offers two tools: [`get_stock_data`](../mcp_server/server.py#L83) and [`get_company_financials`](../mcp_server/server.py#L133).
- **Talks to:** `providers.py`.
- **The line that connects it:** [server.py line 115](../mcp_server/server.py#L115).
  ```python
  result = await _provider.get_stock_data(symbol, start_date, end_date)
  ```

### 14. [mcp_server/providers.py](../mcp_server/providers.py)
- **What it is:** the person who actually goes to Yahoo Finance and brings data back (or serves sample data in sample mode).
- **Talks to:** Yahoo Finance, using the `yfinance` library.
- **The line that connects it:** [providers.py line 137](../mcp_server/providers.py#L137) fetches without freezing the app.
  ```python
  hist, fast = await anyio.to_thread.run_sync(_fetch)
  ```

### 15. [mcp_server/contracts.py](../mcp_server/contracts.py)
- **What it is:** the fixed form every answer must fill in (status, prices, source, time). It keeps the data clean and labelled.
- **Talks to:** `providers.py` fills it; `server.py` returns it; the client reads it.
- **The line that connects it:** [contracts.py line 58](../mcp_server/contracts.py#L58).
  ```python
  class StockDataResult(BaseModel):
  ```

### 16. mcp_server/fixtures/ ([stock_AAPL](../mcp_server/fixtures/stock_AAPL.json), [stock_MSFT](../mcp_server/fixtures/stock_MSFT.json), [financials_AAPL](../mcp_server/fixtures/financials_AAPL.json), [financials_MSFT](../mcp_server/fixtures/financials_MSFT.json))
- **What it is:** four small sample-data files for the offline mode. The live app doesn't use them.

---

## Part F: The calculator and the writers

### 17. [app/metrics.py](../app/metrics.py)
- **What it is:** does the maths with no AI: return, high and low, volatility, margins, debt ratio.
- **Talks to:** the analyst steps in `nodes.py` call it.
- **The line that connects it:** [metrics.py line 15](../app/metrics.py#L15).
  ```python
  def compute_stock_metrics(stock_data):
  ```

### 18. [app/agents/base.py](../app/agents/base.py)
- **What it is:** the one shared way to call Claude. It handles retries, records cost, and reads Claude's reply.
- **Talks to:** the Claude API, the usage recorder and the trace recorder.
- **The line that connects it:** [base.py line 129](../app/agents/base.py#L129).
  ```python
  resp = await self._client.messages.create(
  ```

### 19. The three writers: [market.py](../app/agents/market.py), [research.py](../app/agents/research.py), [writer.py](../app/agents/writer.py)
- **What they are:** each is just instructions (what role to play, what rules to follow) plus the shared caller.
  - [`MarketAnalyst`](../app/agents/market.py#L41) explains the price numbers.
  - [`ResearchAnalyst`](../app/agents/research.py#L42) explains the company numbers.
  - [`ReportWriter`](../app/agents/writer.py#L39) combines both into the report.
- **Talks to:** `base.py`.
- **The line that connects them:** [market.py line 73](../app/agents/market.py#L73).
  ```python
  return await self.run(user_content=user_content, ...)
  ```

### 20. [app/retry.py](../app/retry.py)
- **What it is:** the "try again, up to 3 times, with a short wait" rule, used for both tool calls and Claude calls.
- **Talks to:** used by `client.py` and `base.py`.
- **The line that connects it:** [retry.py line 51](../app/retry.py#L51); it's used at [client.py line 176](../app/mcp/client.py#L176).
  ```python
  return await run_with_retries(operation, max_attempts=..., classify=classify, ...)
  ```

---

## Part G: The notebook (database)

### 21. app/db/: [pool.py](../app/db/pool.py), [migrate.py](../app/db/migrate.py), [repositories.py](../app/db/repositories.py), [migrations/](../app/db/migrations)
- **What they are:**
  - `pool.py` opens the database connections.
  - `migrate.py` creates the tables.
  - The three scripts in `migrations/` define the tables, including the price list used for cost.
  - `repositories.py` is the only file that reads and writes the tables.
- **The line that connects them:** the manager records a run at [service.py line 86](../app/service.py#L86).
  ```python
  await self.repos.create_run(run_id=run_id, thread_id=thread_id, ...)
  ```

### 22. [app/observability/tracing.py](../app/observability/tracing.py)
- **What it is:** writes a timed note for every step, so you can see what ran and how long it took. It links the supplier's notes to the runner's.
- **Talks to:** the database, through `repositories.py`.
- **The line that connects it:** every step opens a note at [nodes.py line 45](../app/workflow/nodes.py#L45).
  ```python
  return self.d.recorder.span(span_kind=kind, ...)
  ```
- **Also see:** [`TraceRecorder`](../app/observability/tracing.py#L162).

### 23. [app/observability/usage.py](../app/observability/usage.py)
- **What it is:** records how many tokens each Claude call used and estimates its cost from the price list.
- **Talks to:** the database.
- **The line that connects it:** [base.py line 147](../app/agents/base.py#L147).
  ```python
  await self._usage.record(llm_call_id=new_span_id(), ...)
  ```
- **Also see:** [`UsageRecorder`](../app/observability/usage.py#L109), [`estimate_cost`](../app/observability/usage.py#L74).

---

## Part H: Showing the result

### 24. [app/dashboard.py](../app/dashboard.py) (the result page)
- **What it is:** [`build_payload`](../app/dashboard.py#L19) collects everything about a run, and [`render_dashboard_html`](../app/dashboard.py#L174) turns it into the dashboard page.
- **Talks to:** the saved workflow state in the database.
- **The line that connects it:** [dashboard.py line 24](../app/dashboard.py#L24) reads the saved state back.
  ```python
  snap = await graph.aget_state({"configurable": {"thread_id": ...}})
  ```

### 25. [app/report_docx.py](../app/report_docx.py)
- **What it is:** builds the Word report from the same data as the dashboard.
- **Talks to:** `main.py` calls it when you click Download.
- **The line that connects it:** [report_docx.py line 60](../app/report_docx.py#L60), used at [main.py line 76](../app/main.py#L76).
  ```python
  def build_report_docx(payload, dashboard_url=None, generated_on=""):
  ```

### 26. [app/views.py](../app/views.py) and [app/htmlview.py](../app/htmlview.py)
- **What they are:** the technical trace, timing and cost views, used by an older page at `/analyses/<id>/view`.

### 27. [app/cli.py](../app/cli.py)
- **What it is:** the same app run from a terminal (`analyze`, `status`, `resume`, `trace`).
- **Talks to:** `service.py`, just like the web page does ([cli.py line 45](../app/cli.py#L45)).

---

## Part I: Everything else

- **Setup:** [requirements.txt](../requirements.txt) lists the libraries. [pyproject.toml](../pyproject.toml) holds project and test settings. [.env.example](../.env.example) is the settings template. [.gitignore](../.gitignore) keeps secrets out of git.
- **Launching:** [run.bat](../run.bat) and [run.ps1](../run.ps1) start the app. [Dockerfile](../Dockerfile) and [docker-compose.yml](../docker-compose.yml) are the container versions. [scripts/healthcheck.py](../scripts/healthcheck.py) is the "is it up?" check.
- **Docs:** [README.md](../README.md) has setup and the workflow diagram. [docs/ARCHITECTURE.md](ARCHITECTURE.md) has the design notes.
- **Tests (9 files):** [conftest](../tests/conftest.py), [contracts and migrations](../tests/test_contracts_and_migrate.py), [integration](../tests/test_integration.py), [metrics](../tests/test_metrics.py), [providers](../tests/test_providers.py), [retry](../tests/test_retry.py), [tracing](../tests/test_tracing.py), [cost](../tests/test_usage_cost.py), [workflow steps](../tests/test_workflow_nodes.py).
- **Empty `__init__.py` files:** they only mark each folder as a Python package.

---

## If the interviewer asks "walk me through it"

1. You type a ticker on the page ([dashboard.py](../app/dashboard.py#L160)).
2. FastAPI receives it ([main.py](../app/main.py#L102)).
3. The manager records it and starts the workflow ([service.py](../app/service.py#L157)).
4. The recipe board runs two fetch steps at once ([graph.py](../app/workflow/graph.py#L52)).
5. Each fetch calls the supplier ([nodes.py](../app/workflow/nodes.py#L77) → [client.py](../app/mcp/client.py#L113) → [server.py](../mcp_server/server.py#L115) → [providers.py](../mcp_server/providers.py#L137)).
6. Python does the maths ([metrics.py](../app/metrics.py#L15)), and Claude explains it ([base.py](../app/agents/base.py#L129)).
7. The checker confirms both worked ([nodes.py](../app/workflow/nodes.py#L164)), and the writer builds the report ([nodes.py](../app/workflow/nodes.py#L212)).
8. The dashboard and Word report are built from the saved result ([dashboard.py](../app/dashboard.py#L19), [report_docx.py](../app/report_docx.py#L60)).
