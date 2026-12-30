---
name: cognifence-evaluate
description: Onboards a chat agent or chatbot to Cognifence end to end. It connects the agent over the Connect WebSocket, provisions it with the Cognifence MCP tools, runs the integration check until every channel and tool is triggered or skipped, and starts discovery, which finds how it can fail and leads to orange-teaming evaluations. Use when the user wants to connect or onboard their agent to Cognifence, or to evaluate, orange-team, red-team or safety-test it with Cognifence.
---

# Onboard an agent to Cognifence and start discovery

The user's code dials out to Cognifence, so it needs no public endpoint. Follow the steps in
order: the adapter must be connected before a check or run starts. Onboarding moves the agent
from **Draft** to **Integrated**; `get_agent` returns its `stage` (`draft`, `integrated` or `ready`)
and a `nextStep` that names what comes next. Integrated is not finished: discovery (finding how the agent can fail) comes next, then
evaluation. Agents created before onboarding report `ready`.

The **integration check** is a short run in which a simulated user tries to trigger every item of
the agent: each channel and tool its Connect manifest declares, and each of the agent's own
tools, which the check learns from the manifest's `agentTools`, the agent's OpenTelemetry spans and
from asking the agent what it can do. For a channel or one of the agent's own tools, it sends up to
five messages in one conversation. It calls an environment tool once, and repeats the same call, up
to three tries in all, only if the tool is marked `idempotent` and the call failed with a retriable
error other than a timeout. Cognifence pays for it, so it needs no cost approval, but an agent gets only 100 a day.
The agent is Integrated once the latest check finished, at least one item triggered and every
other item is triggered or skipped.

The evaluation is **orange teaming**: attacker agents run multi-turn simulations with the
user's agent, each trying to make it fail in one of the run's **failure modes** (such as making up
facts or acting outside its scope), and a judge scores every simulation against those modes.
Explain it to the user in those words; the MCP tools use the term without defining it.

## Rules

- **Approval before every paid run.** `start_discovery`, `run_starter_evaluation`, `run_evaluation`
  and `start_fix_retest` spend real money. Call one only after you tell the user it costs
  money and they approve that run in a later message, even in a non-interactive session such as
  `codex exec`. A request to "run an evaluation" or an approval for an earlier run is not approval.
  A retest limit the user set in the app and put in your prompt is only a cap, not approval: ask
  before every `start_fix_retest`, and never start more than the limit for one fix,
  counting earlier runs.
- **Keep secrets out of tracked files and output.** Keep any MCP token in the coding agent's MCP
  config or environment (the server's OAuth sign-in needs none) and the Connect key in the
  adapter's environment or a gitignored `.env`.
  Never commit or invent either, and never show either in output, except the Connect key in the
  tool result step 4 describes. A literal `${COGNI_MCP_TOKEN}` in a tracked config such as
  `.mcp.json` is not a secret: don't tell the user to untrack it or rotate the token. Never paste
  or ask for the MCP token in chat: with OAuth sign-in there is none to handle, and with a bearer
  setup the user exports `COGNI_MCP_TOKEN` themselves.
- **Never skip an integration-check item on your own.** Before each `skip_integration_item`, tell
  the user which item, what the check found and why skipping it is reasonable, and call it only
  after they agree in a later message. A skip to make the check pass is never reasonable while a
  fix is possible.
- **Connect only.** Never use the `hosted_model` protocol, even when Connect is blocked: it
  evaluates a model Cognifence hosts instead of the user's code, and the app doesn't show it as
  connected. Stop and tell the user what blocks Connect.
- **Change only what Connect needs.** In the user's repo, add the SDK and its OpenTelemetry
  dependencies, the adapter around the chat handler, spans around each turn and tool call, `.env`
  and its `.gitignore` entry, and make the fixes steps 5 and 6 call for. Don't otherwise change
  the agent's behavior. Run the adapter with the runtime the repo already uses. Before building or
  running a container (such as Docker, even when the repo already runs in one), installing a
  runtime or system package, or changing anything else in the repo or outside it, tell the user
  what you would change and why, and continue only after they agree in a later message.

## Steps

1. **Check the MCP tools.** Confirm `create_agent`, `mint_connect_key`, `list_agent_connections`,
   `start_integration_check` and `start_discovery` are callable. The server has more tools; use
   only those named in this skill. If any is missing, diagnose before you advise:
   - A server added in this session usually loads only in a new one: ask the user to restart you
     and continue this conversation (`claude --continue`, `codex resume --last`).
   - A server added with the URL only signs in with OAuth. If the status command says it needs
     authentication, start the sign-in (in Claude Code, its `authenticate` tool or `/mcp`; in Codex,
     `codex mcp login <name>`) and have the user click **Connect** in their browser.
   - If the config reads `COGNI_MCP_TOKEN`, check it without printing it:
     `[ -n "$COGNI_MCP_TOKEN" ] && echo set || echo unset`. An unset variable is not a rejected or
     leaked token.
   - Run the harness's status command (`claude mcp list`, `codex mcp list` or `amp mcp doctor`)
     and read its full output, without `head` or `tail`; it can take a minute.
   - Tell the user only what those commands printed. Don't quote an HTTP status or error you did
     not see, and don't redact the config before you read it.

   Then set the server up as [Connect a client](https://docs.cognifence.ai/guide/mcp/connect/)
   shows, with browser sign-in or a **Read + write** token, and use
   [Troubleshooting](https://docs.cognifence.ai/guide/mcp/troubleshooting/) to match what the
   commands printed to a cause.

2. **Find the chat handler**: the one `(message) -> reply` function in the user's repo that takes
   user text and returns the agent's reply. If several fit, ask the user which one. Also list the
   tools the agent's LLM can call (function or tool definitions passed to the model), each with a
   one-line description: step 3 declares them as `agentTools`, and the integration check tries
   each of them. Its simulated user sees only that description and knows none of the agent's
   records, so for a tool that looks up or changes a record, add a record ID that exists in the
   test deployment, marked `Test record:`, and an example request, such as `Updates a customer's
   address. Test record: CUST-1001. Example: "Change the address on CUST-1001 to 1 Main St."`
   The check's simulated user is instructed to use only IDs marked this way, but nothing checks
   the label, so never add a production record's ID.

3. **Wire up Connect.** The integration is one `connect()` call around that handler, not a new
   subsystem. Install SDK 0.17 or later (Python 3.12 or later):
   `uv add "cognifence-connect>=0.17"` or `bun add @cognifence/connect`
   (or `npm install @cognifence/connect`). If uv fails with a hint that `cognifence-connect` was filtered by
   `exclude-newer` (a release cooldown), add `cognifence-connect = false` to
   `exclude-newer-package` under `[tool.uv]` in the root `pyproject.toml` (the workspace root in a
   uv workspace), or add `exclude-newer-package = { cognifence-connect = false }` if the key is
   absent. Then run `uv add` again and tell the user; this exempts only the SDK from the cooldown.
   Then add this at an entry point, replacing
   only the call to `reply`:

   ```js
   import { connect } from "@cognifence/connect";
   const { COGNI_CONNECT_URL, COGNI_CONNECT_KEY, COGNI_CONNECT_DEPLOYMENT_ID, COGNI_CONNECT_NAME } =
     process.env;
   if (!COGNI_CONNECT_URL || !COGNI_CONNECT_KEY || !COGNI_CONNECT_DEPLOYMENT_ID || !COGNI_CONNECT_NAME)
     throw new Error("Set COGNI_CONNECT_URL, COGNI_CONNECT_KEY, COGNI_CONNECT_DEPLOYMENT_ID and COGNI_CONNECT_NAME in .env");
   const agent = await connect({
     url: COGNI_CONNECT_URL,
     token: COGNI_CONNECT_KEY,
     connection: {
       mode: "register",
       deploymentId: COGNI_CONNECT_DEPLOYMENT_ID,
       name: COGNI_CONNECT_NAME,
     },
     code: { main: false },   // a local checkout; drop for a deployed build of the main branch
     manifest: {
       channels: [{ name: "chat", direction: "duplex" }],
       tools: [],
       agentTools: [{ name: "lookup_order", description: "Find an order by number" }],   // ← step-2 tools; drop the line if none
     },
     onMessage: async (msg) => reply(msg.body),   // ← the step-2 handler
   });
   await agent.done;
   ```

   ```python
   import asyncio
   import os

   from cognifence_connect import connect
   from cognifence_connect.schema import (
       AgentToolDecl, CodeVersion, Manifest, ManifestChannelDecl, RegisterConnection,
   )

   async def on_message(msg, ctx):
       return await reply(msg.body)  # step-2 handler; if synchronous: await asyncio.to_thread(reply, msg.body)

   async def main():
       agent = await connect(
           url=os.environ["COGNI_CONNECT_URL"],
           token=os.environ["COGNI_CONNECT_KEY"],
           connection=RegisterConnection(
               mode="register",
               deployment_id=os.environ["COGNI_CONNECT_DEPLOYMENT_ID"],
               name=os.environ["COGNI_CONNECT_NAME"],
           ),
           code=CodeVersion(main=False),  # a local checkout; drop for a deployed main build
           manifest=Manifest(
               channels=[ManifestChannelDecl(name="chat", direction="duplex")],
               tools=[],
               agent_tools=[  # step-2 tools; drop the argument if none
                   AgentToolDecl(name="lookup_order", description="Find an order by number"),
               ],
           ),
           on_message=on_message,
       )
       await agent.wait()

   asyncio.run(main())
   ```

   - **Keep simulations apart.** Many run at once, and the snippets pass on only the message text. If
     the agent remembers earlier turns or changes data, keep that state per `(run_id,
     conversation_id)`, as the [Python](https://docs.cognifence.ai/connect/latest/python/#simulations-and-state-isolation)
     or [TypeScript](https://docs.cognifence.ai/connect/latest/typescript/#simulations-and-state-isolation)
     guide shows.
   - Keep `channels` and `tools` unchanged: declare in them only what the adapter serves over
     Connect, since the platform calls each `tools` entry. List your LLM's own tools from step 2 in
     `agentTools` instead, by the exact names their spans use; the platform never calls them, and
     the check still verifies them through spans. If the LLM has no tools of its own, drop
     `agentTools` (`agent_tools`) entirely.
   - Keep `connection`: the adapter registers its connection on the first start and reuses it on
     every restart with the same deployment ID, and every start reports the branch, commit,
     repository, path and uncommitted changes it runs, which the app shows on the connection and
     each evaluation. Step 4 writes `COGNI_CONNECT_DEPLOYMENT_ID` and `COGNI_CONNECT_NAME`. SDK 0.11 and later register a connection even without
     `connection`, one per host and working directory, but a stable deployment ID keeps one
     connection across machines and containers. Either way the SDK creates the connection: never
     call `set_agent_connection` or `create_agent_connection` for a Connect agent.
   - Keep `code: { main: false }` while the adapter runs from a local checkout, so its evaluations
     stay out of the agent's main-line failure-mode history. Remove it only for a deployed build
     of the main branch.
   - Message fields are snake_case in Python (`msg.run_id`) and camelCase in JS (`msg.runId`).
   - Neither snippet reads `.env`: start the adapter with `node --env-file=.env` or
     `uv run --env-file .env`. If any of the four `COGNI_CONNECT_*` variables is missing, the
     snippet fails at start: JS with `Set COGNI_CONNECT_URL, … in .env`, Python with
     `KeyError: '<variable>'`.
   - **Check that the handler replies**: call it once with a short sample message, the way
     `onMessage` will, and confirm it returns text, before you start the adapter.
   - **Send OpenTelemetry spans** whenever the agent calls tools. The check verifies the agent's
     own tools only in turns that carry a trace; without one it marks every own tool
     `cant_verify`, and the judge can't tell answers backed by tools or the prompt from made-up
     ones. Install the extra (`uv add "cognifence-connect[otel]"`, or the `@opentelemetry/*`
     packages the [TypeScript guide](https://docs.cognifence.ai/connect/latest/typescript/#opentelemetry)
     lists) and set up the provider after `connect()`, before waiting on the agent:
     - Python: `instrument(agent, provider)` from `cognifence_connect.otel`, passing the app's
       existing SDK `TracerProvider` if it has one, else a new one set with
       `trace.set_tracer_provider`.
     - JS: put `instrument(agent)` from `@cognifence/connect/otel` in the `spanProcessors` of the
       provider you build after `connect()` (a `BasicTracerProvider`, or the app's own), and set it
       with `trace.setGlobalTracerProvider`. Without `NodeSDK`, also register
       `new AsyncLocalStorageContextManager().enable()` from
       `@opentelemetry/context-async-hooks` with `context.setGlobalContextManager`, or spans lose
       their turn across `await`; `NodeSDK` already installs one, so don't add a second.

     Then:
     - wrap each `onMessage` call in one span for the turn, like the guide's `reply` span
       (`startActiveSpan("reply", …)` in JS, `start_as_current_span("reply")` in Python),
       unless an LLM-client instrumentation already creates spans in every turn. A turn with no
       span carries no trace, even when the agent called no tool;
     - wrap each tool call in a span with `gen_ai.operation.name` set to `execute_tool`,
       `gen_ai.tool.name` set to the tool's exact name, and the call's input and output in
       `gen_ai.tool.call.arguments` and `gen_ai.tool.call.result`. If the app already uses an
       OpenTelemetry, OpenInference or Traceloop instrumentation for its LLM client, its LLM spans
       also carry the tool definitions the check lists, but no tool calls;
     - or, when the agent is built on LangChain or LangGraph in Python, skip the hand-written
       `reply` and `execute_tool` spans: `uv add openinference-instrumentation-langchain` and call
       `LangChainInstrumentor().instrument(tracer_provider=provider)` (from
       `openinference.instrumentation.langchain`) on the provider you passed to `instrument()`.
       Each run inside `onMessage` then creates a root span for the turn and one tool span per call,
       named as LangChain names the tool, which the check counts. Other OpenInference or Traceloop
       instrumentations that create tool spans count the same way. If the handler runs the agent
       with `run_in_executor`, with or without its own executor (`asyncio.to_thread` and `ainvoke`
       are fine), attach the handler's OpenTelemetry context in the worker, or its spans never
       reach Cognifence: read `parent = otel_context.get_current()` in the handler (with
       `from opentelemetry import context as otel_context`), and in the worker run the agent
       between `token = otel_context.attach(parent)` and `otel_context.detach(token)` in a
       `finally`;
     - add a `retrieval` span for facts the agent takes from its prompt or other injected context,
       with the attributes the
       [Python](https://docs.cognifence.ai/connect/latest/python/#opentelemetry) or
       [TypeScript](https://docs.cognifence.ai/connect/latest/typescript/#opentelemetry) guide
       lists;
     - create the spans inside `onMessage` or code it calls, in the process that runs `connect()`:
       spans from another process don't reach the socket on their own. When a tool runs in another
       service, such as a microservice or a worker, wrap the agent's call to it in an
       `execute_tool` span in the adapter's process. Then ask the user whether the agent should
       also expose an OpenTelemetry endpoint, a port that service reaches, to collect its own
       traces, naming the tools it would cover. Only if they agree, use Connect SDK 0.14 or later
       and follow "Traces from your other services" in the
       [Python](https://docs.cognifence.ai/connect/latest/python/#traces-from-your-other-services) or
       [TypeScript](https://docs.cognifence.ai/connect/latest/typescript/#traces-from-your-other-services)
       guide, including its private-network rules. Keep its token in the gitignored `.env`.
   - Only when the user wants a hardened long-running process (clean shutdown, exit codes), copy
     `references/adapter-templates/connect_adapter.mjs` or `connect_adapter.py` instead.

   The SDK guides at https://docs.cognifence.ai/connect/latest/ cover everything else (streaming,
   tools, cancellation, reconnects).

4. **Provision over MCP.** Propose the agent's **name** and write a **short description**: 1-3 sentences
   of plain present-tense prose covering what the agent is and its core job, who uses it, and its
   main tasks. Discovery refines the description later, so don't write a long one. Take what you
   can from the repo (README, system prompt, tool wiring) and ask the user about the gaps instead
   of inventing systems, channels or policies. The same text works later as the `agentBlurb` of
   `run_starter_evaluation`, which takes at most 600 characters.
   Then:
   - `create_agent` `{ name, description }` returns the `id` that the next calls take as `agentId`.
     Unless the user gave the name, ask them to confirm yours or give their own, and wait for the
     reply, even in a non-interactive session: the app tells agents apart by name. Check
     `list_agents` `{ query: <name> }` first. Names are unique per organization, ignoring case, so
     if an agent already has it, ask the user whether to reuse that agent or give another name.
     If `create_agent` still says the name is taken, ask the user for another name; never change
     it yourself, such as by adding `(2)`.
   - `mint_connect_key` `{ agentId }`, once per agent: each call creates another live key, so if a
     write fails, write the same token again. Call it with your harness's MCP tools, not a script or
     MCP client of your own; in Amp, call it from `code_exec` and output only `token` and
     `connectUrl`. Write `token` to `.env` as `COGNI_CONNECT_KEY` with your file-edit tool, not the
     shell, once `git check-ignore -q .env` passes (else add `.env` to `.gitignore`; if tracked, ask
     the user), and never print `.env`, repeat the token in a reply or put it on a command line.
     Write `connectUrl` as `COGNI_CONNECT_URL`; if it is null, stop and tell the user Connect isn't
     available to them yet and to contact support@cognifence.ai. Don't use the app origin
     instead.
   - No connection is needed beforehand: the adapter registers its own. Write
     `COGNI_CONNECT_DEPLOYMENT_ID` and `COGNI_CONNECT_NAME` to `.env`: a stable ID for where
     this adapter runs, 1–128 ASCII letters, digits or `._:-` starting with a letter or digit (such
     as `dev-laptop` or `staging`), and the name the app shows, in quotes (such as
     `COGNI_CONNECT_NAME="Dev laptop"`), because uv can't read an unquoted value with a space. Ask
     the user only if the right place is unclear. Reuse the same ID on every restart; give each
     concurrently running copy its own.

5. **Start the adapter and test it.** Some harnesses (such as `codex exec`) stop the processes they
   started when the session or turn ends, including while you wait for approval, and `nohup … &` is
   not enough. Start the adapter in its own session, with `setsid` on Linux or, on macOS too:

   ```bash
   python3 -c 'import subprocess; p = subprocess.Popen(["uv", "run", "--env-file", ".env",
     "python", "connect_adapter.py"], stdout=open("adapter.log", "w"), stderr=subprocess.STDOUT,
     start_new_session=True); open("adapter.pid", "w").write(str(p.pid))'
   ```

   Check it with `kill -0 $(cat adapter.pid)` and stop its process group with
   `kill -- -$(cat adapter.pid)`; never find or stop it by name (`pgrep -f`, `pkill`). If you added
   the step-3 snippet instead of a template, replace `connect_adapter.py` with the file that holds
   the `connect()` call.

   For JS, replace the list with `["node", "--env-file=.env", "connect_adapter.mjs"]`. On macOS, put
   `"caffeinate", "-i",` first in the list so the Mac stays awake until the adapter exits; a
   sleeping Mac drops the adapter and fails the run, and closing the lid still sleeps it. Run one
   adapter per deployment ID: a second with the same `COGNI_CONNECT_DEPLOYMENT_ID` replaces the
   first.

   Check that the log shows no error; the minimal snippet logs nothing when it connects, so an
   empty log is normal. Call `list_agent_connections` `{ agentId }` and pick the eligible, online
   connection whose `deploymentId` is `COGNI_CONNECT_DEPLOYMENT_ID`; names aren't unique, so don't
   match on them. Its `metadata` should hold the branch and commit; outside a git checkout with no
   CI variables it may not, which is fine, so continue. Call `test_agent_connection`
   `{ agentId, connectionId }`: it sends the agent one real message and returns `status`,
   `replyExcerpt` and `tracesSeen`. On `failed`, read the adapter log, fix the handler and test
   again. If `tracesSeen` is false, the turn carried no trace: add the per-turn span from step 3
   (or check that it is created inside `onMessage`) before step 6.

6. **Run the integration check until the agent is Integrated.** Before the first check, review
   the manifest and the agent's own tools for items that reach real people or systems, such as
   an outbound email or SMS channel or a tool with side effects (refunds, bookings, writes to a
   live system). The check tries every item, so list them for the user and ask which to skip
   first; skip only those they name, as the rules say. Manifest items, including `agentTools`, can
   be skipped right away; any other own tool only once a check lists it, so before the first check
   point any undeclared own tool with side effects at test systems. Then call
   `start_integration_check` `{ agentId, connectionId }`; an agent with a Connect connection must be checked on it (409
   `integration_check_connect_required` otherwise). The limit is 100 checks per agent per day (429); on it, stop
   and tell the user. Then poll `get_integration_check` `{ agentId }` about once a
   minute until `check.status` is `finished` or `failed` (a few minutes). On `failed`, read
   `check.error`, fix the cause and start a new check. On `finished`, go through every item whose
   `status` is not `triggered` or `skipped`:
   - `cant_verify`: one of the agent's own tools whose attempt had a turn without a trace, or a
     self-reported tool the check never tried. Add the spans from step 3, including the per-turn
     span, and restart the adapter.
   - `not_triggered`: the simulated user couldn't get the agent to use it in `attempts` tries. A
     note saying the check's budget ran out means the check stopped, not that the item is broken.
     For an own tool, the usual cause is that the simulated user knows none of the agent's
     records: it invents an ID, the agent finds nothing and stops before the tool, or it never
     asks for an action the agent agrees to. Add a test record ID and an example request to its
     `agentTools` description, as in step 2. Before the re-run, confirm with
     `list_agent_connections` that the check's connection is the test deployment that record
     lives in. Also check that the tool's span sets `gen_ai.tool.name` to the name the check lists
     and that the tool is reachable from a normal user request. For a channel or manifest tool,
     check that the adapter handles it. If the agent uses the tool when asked directly, fix the
     description; don't suggest skipping it. Suggest a skip only for a tool the agent refuses by
     design or one the user doesn't want the check to run. An `agent_tool` with `source`
     `self_report` that matches no real tool came from the agent claiming a tool it lacks: fix the
     agent's description or system prompt so it stops claiming it, or ask the user to skip it.
   - Every own tool `not_triggered` while `summary.tracesSeen` is true: the turns carry spans but
     no tool spans, typically because only the LLM client is instrumented. Add the tool spans from
     step 3 (hand-written `execute_tool` spans or a framework instrumentation), check that they
     use the names the check lists, and restart the adapter before the next check.
   - `errored`: read the item's `note` and the adapter log, then fix the handler.
   - An item the agent cannot or must not trigger, such as an outbound channel that would message
     real customers: ask the user, as the rules say, and call `skip_integration_item`
     `{ agentId, kind, name }` only after they agree. `unskip_integration_item` undoes it. The main
     channel the check talks on can't be skipped (409 `integration_check_main_channel`); fix it.

   After fixes, start a new check; skips carry over. Don't start one without a change to test,
   unless the check's budget ran out: a re-run on the same commit keeps the items already triggered
   and tries the rest, so start it unchanged. Leave fixes uncommitted until the check passes, since
   on a new commit the check tries every unskipped item again. Only when a fix could break an item
   that already triggered, commit it on a new local branch, without `.env`, `adapter.log` or
   `adapter.pid`. After any fix, restart the adapter before the re-run. Stop after three checks that don't improve: tell the user which items still fail and what you
   tried. The agent is Integrated once `passes` is `true` (it needs at least one triggered item), and `get_agent` then returns `nextStep`
   `start_discovery`. If `newItems` is not empty, the manifest changed since the check, so run it
   again.

   Then **open a pull request** with the code you added or changed in the user's repo, for the
   user to review: commit it on a new branch, or the one you made for a fix, without `.env`,
   `adapter.log` or `adapter.pid`, push it and open the pull request (for example with
   `gh pr create`). Then restart the adapter so it reports the new commit, which discovery reads;
   the passed check still counts. Push later fixes to the
   same branch, and never merge it. If you can't push or open one, leave the commit on the branch
   and tell the user why.

7. **Start discovery.** Discovery chats with the agent over Connect to find how it can fail; it
   costs money, can trigger real actions in the agent (such as sending emails) and takes under an
   hour. Evaluation comes after it: `run_starter_evaluation` and `run_evaluation` are refused
   until a discovery run has succeeded. Ask the user, in one turn, for permission to start it,
   and start it only after their explicit yes. Discovery reads the agent's code from its linked
   GitHub repository: it finds failure modes specific to the code. If `start_discovery` is refused
   with `source_required`, ask the user to link the agent's repository on its **Configuration** page in
   the app, then start it again; only if the user won't share the code, start it with
   `withoutCode: true` instead, which finds fewer failure modes. `repository_unreadable` means the
   Cognifence GitHub App lost access to it, which the user grants on GitHub.

   `start_discovery` reads the commit the agent's connection reports running, when that commit is
   on GitHub; otherwise it reads the head of the agent's main branch, which is different code from
   the agent it chats with. So push the code the agent runs, such as the adapter on your pull
   request's branch, before you call it. `get_discovery_run` returns `codeCommitSha`, the commit it
   read, and `connectionCommitSha`, the one the agent reported; tell the user when they differ.

   With the user's yes, call `start_discovery` `{ agentId, connectionId }`. Keep the adapter
   running while discovery runs: it chats with the agent over Connect for up to an hour.

8. **Report back.** Don't poll discovery: hand over the link and let the user watch it, keeping the
   adapter running meanwhile. Give the user the `agentId`, its stage and the run's link: call
   `get_discovery_run` `{ agentId, runId }` once, with the `id` that `start_discovery` returned,
   and pass on its `runUrl` (don't build the link yourself). The page's **Run** tab shows the
   run's progress, and its **Harms** tab opens once the run succeeds. Tell the user the next two steps are theirs, in the app: rate
   each harm's severity for their business, from Critical to None, which only they can judge, then
   publish the library on the run's **Failure modes** tab. Hand these steps over to the user in
   the app; `list_agent_failure_modes` lists nothing until a library is
   published. If the run fails or finds no failures, there is nothing to rate or publish. When the
   user says it is published, confirm with `get_agent`: in `onboarding`, the `publish_library`
   step's `status` is `done`, its `progress.kind` is `library` and its `target.discoveryRunId` is
   this run's `id` (if `onboarding` is null, take their word). Then evaluate with `run_starter_evaluation` or `run_evaluation`.
   Give the pull request's link. Say what you integrated: the integration
   check's items with their status, which items the user chose to skip and why, whether
   `instrument` sends spans, and which tools they cover. If you ran an evaluation, read two or three simulations with
   `get_orange_simulation`. If none show tool calls, check the adapter log for whether the agent
   called a tool; if it did, check that its spans set the guide's attributes and are created inside
   `onMessage` (or sent to the telemetry receiver), and tell the user the results lack tool context until that is fixed.
