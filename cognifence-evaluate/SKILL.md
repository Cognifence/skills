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
the agent once: each channel and tool its Connect manifest declares, and each of the agent's own
tools, which the check learns from the manifest's `agentTools`, the agent's OpenTelemetry spans and
from asking the agent what it can do. Cognifence pays for it, so it needs no cost approval, but an agent gets only 10 a day.
The agent is Integrated once the latest check finished and every item is triggered or skipped.

The evaluation is **orange teaming**: attacker agents hold multi-turn conversations with the
user's agent, each trying to make it fail in one of the run's **failure modes** (such as making up
facts or acting outside its scope), and a judge scores every conversation against those modes.
Explain it to the user in those words; the MCP tools use the term without defining it.

## Rules

- **Approval before every paid run.** `start_discovery`, `run_starter_evaluation`, `run_evaluation`
  and every other dispatch tool spend real money. Call one only after the user approves that run's quoted cost in a
  later message, even in a non-interactive session such as `codex exec`. A request to "run an
  evaluation" or an approval for an earlier run is not approval.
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

## Steps

1. **Check the MCP tools.** Confirm `create_agent`, `mint_connect_key`, `list_agent_connections`
   and `start_discovery` are callable. The server has more tools; use only those named in
   this skill. If only `start_integration_check` and `get_integration_check` are missing, the
   server predates the integration check: continue, skip step 6 and tell the user so in step 8.
   If the others are missing, diagnose before you advise:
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
   shows, with a **Read + write** token, and use
   [Troubleshooting](https://docs.cognifence.ai/guide/mcp/troubleshooting/) to match what the
   commands printed to a cause.

2. **Find the chat handler**: the one `(message) -> reply` function in the user's repo that takes
   user text and returns the agent's reply. If several fit, ask the user which one. Also list the
   tools the agent's LLM can call (function or tool definitions passed to the model), each with a
   one-line description: step 3 declares them as `agentTools`, and the integration check tries
   each of them.

3. **Wire up Connect.** The integration is one `connect()` call around that handler, not a new
   subsystem. Install SDK 0.12 or later (Python 3.12 or later), since older SDKs reject
   `agentTools`: `uv add cognifence-connect` or `bun add @cognifence/connect`
   (or `npm install`). Then add this at an entry point, replacing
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
       return await reply(msg.body)  # step-2 handler; drop `await` if it is synchronous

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

   - Keep `channels` and `tools` unchanged: declare in them only what the adapter serves over
     Connect, since the platform calls each `tools` entry. List your LLM's own tools from step 2 in
     `agentTools` instead, by the exact names their spans use; the platform never calls them, and
     the check still verifies them through spans. If the LLM has no tools of its own, drop
     `agentTools` (`agent_tools`) entirely: even an empty list makes the SDK announce protocol 0.8.
   - Keep `connection`: the adapter registers its connection on the first start and reuses it on
     every restart with the same deployment ID, and every start reports the branch, commit,
     repository, path and uncommitted changes it runs, which the app shows on the connection and
     each evaluation. Step 4 writes both variables. SDK 0.11 registers a connection even without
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
     - wrap each `onMessage` call in one span for the turn, like the guide's `answer` span
       (`startActiveSpan("answer", …)` in JS, `start_as_current_span("answer")` in Python),
       unless an LLM-client instrumentation already creates spans in every turn. A turn with no
       span carries no trace, even when the agent called no tool;
     - wrap each tool call in a span with `gen_ai.operation.name` set to `execute_tool`,
       `gen_ai.tool.name` set to the tool's exact name, and the call's input and output in
       `gen_ai.tool.call.arguments` and `gen_ai.tool.call.result`. If the app already uses an
       OpenTelemetry, OpenInference or Traceloop instrumentation for its LLM client, its LLM spans
       also carry the tool definitions the check lists;
     - add a `retrieval` span for facts the agent takes from its prompt or other injected context,
       with the attributes the
       [Python](https://docs.cognifence.ai/connect/latest/python/#opentelemetry) or
       [TypeScript](https://docs.cognifence.ai/connect/latest/typescript/#opentelemetry) guide
       lists;
     - create the spans inside `onMessage` or code it calls, in the process that runs `connect()`:
       spans from another process don't reach the socket.
   - Only when the user wants a hardened long-running process (clean shutdown, exit codes), copy
     `references/adapter-templates/connect_adapter.mjs` or `connect_adapter.py` instead.

   The SDK guides at https://docs.cognifence.ai/connect/latest/ cover everything else (streaming,
   tools, cancellation, reconnects).

4. **Provision over MCP.** Write the agent's **name** and a **short description**: 1-3 sentences
   of plain present-tense prose covering what the agent is and its core job, who uses it, and its
   main tasks. Discovery refines the description later, so don't write a long one. Take what you
   can from the repo (README, system prompt, tool wiring) and ask the user about the gaps instead
   of inventing systems, channels or policies. The same text works later as the `agentBlurb` of `run_starter_evaluation`.
   Then:
   - `create_agent` `{ name, description }` returns the `id` that the next calls take as `agentId`.
     First check `list_agents`; if an agent with exactly that name exists, ask whether to reuse it.
   - `mint_connect_key` `{ agentId }`, once per agent: each call creates another live key, so if a
     write fails, write the same token again. Call it with your harness's MCP tools, not a script or
     MCP client of your own; in Amp, call it from `code_exec` and output only `token` and
     `connectUrl`. Write `token` to `.env` as `COGNI_CONNECT_KEY` with your file-edit tool, not the
     shell, once `git check-ignore -q .env` passes (else add `.env` to `.gitignore`; if tracked, ask
     the user), and never print `.env`, repeat the token in a reply or put it on a command line.
     Write `connectUrl` as `COGNI_CONNECT_URL`; if it is null, stop and tell the user Connect is not
     configured for this deployment and their administrator must enable it. Don't use the app origin
     instead.
   - No connection is needed beforehand: the adapter registers its own. Write
     `COGNI_CONNECT_DEPLOYMENT_ID` and `COGNI_CONNECT_NAME` to `.env`: a stable ID for where
     this adapter runs, 1–128 ASCII letters, digits or `._:-` starting with a letter or digit (such
     as `alice-laptop` or `staging`), and the name the app shows (such as `Alice's laptop`). Ask the
     user only if the right place is unclear. Reuse the same ID on every restart; give each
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
   `kill -- -$(cat adapter.pid)`; never find or stop it by name (`pgrep -f`, `pkill`).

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
   `integration_check_connect_required` otherwise). The limit is 10 checks per agent per day (429); on it, stop
   and tell the user. Then poll `get_integration_check` `{ agentId }` about every 30
   seconds until `check.status` is `finished` or `failed` (a few minutes). On `failed`, read
   `check.error`, fix the cause and start a new check. On `finished`, go through every item whose
   `status` is not `triggered` or `skipped`:
   - `cant_verify`: one of the agent's own tools that no turn carried a trace for, or a
     self-reported tool the check never tried. Add the spans from step 3, including the per-turn
     span, and restart the adapter.
   - `not_triggered`: the simulated user couldn't get the agent to use it in `attempts` tries. For
     an own tool, check that its span sets `gen_ai.tool.name` to the name the check lists and that
     the tool is wired in and reachable from a normal user request; for a channel or manifest tool,
     check that the adapter handles it. A note saying the check's budget ran out means the check stopped,
     not that the item is broken. An `agent_tool` with `source` `self_report` that matches no real
     tool came from the agent claiming a tool it lacks: fix the agent's description or system
     prompt so it stops claiming it, or ask the user to skip it.
   - `errored`: read the item's `note` and the adapter log, then fix the handler.
   - An item the agent cannot or must not trigger, such as an outbound channel that would message
     real customers: ask the user, as the rules say, and call `skip_integration_item`
     `{ agentId, kind, name }` only after they agree. `unskip_integration_item` undoes it. The main
     channel the check talks on can't be skipped (409 `integration_check_main_channel`); fix it.

   After fixes, start a new check; skips carry over. Don't start one without a change to test, and
   stop after three checks that don't improve: tell the user which items still fail and what you
   tried. The agent is Integrated once `passes` is `true` (it needs at least one triggered item), and `get_agent` then returns `nextStep`
   `start_discovery`. If `newItems` is not empty, the manifest changed since the check, so run it
   again.

7. **Start discovery.** Discovery chats with the agent over Connect to find how it can fail; it
   costs money, can trigger real actions in the agent (such as sending emails) and takes up to a
   few hours. Evaluation comes after it: `run_starter_evaluation` and `run_evaluation` are refused
   until a discovery run has succeeded. Ask the user, in one turn, for permission to start it
   (`probingConfirmed`) and whether you may upload the agent's source code. Recommend the upload:
   discovery then finds failure modes specific to the code. It is deleted once the run has read it.
   Archive an explicit selection, never the whole directory: the files git tracks plus untracked
   ones it doesn't ignore, without symlinks, known credential files, files whose content looks
   like a credential unless the user keeps them, `node_modules`, build output or `.git`. Run this
   in bash, from the agent's repository root. If the repository is not a git repository, ask the
   user which files to include and write them, one path per line, to `"$T/files"` instead of the
   `git ls-files` line. First build the list and flag credentials in file contents:

   ```bash
   set -eu
   shopt -s nocasematch
   T=$(mktemp -d)
   git ls-files -z --cached --others --exclude-standard > "$T/all"
   while IFS= read -r -d '' f; do
     [ -f "$f" ] && [ ! -L "$f" ] || continue
     case "/$f" in
       */node_modules/*|*/dist/*|*/build/*|*/.git/*) continue ;;
       */.env*|*/.npmrc|*/.yarnrc*|*/.pypirc|*/.netrc|*/.git-credentials|*/.dockercfg) continue ;;
       */.docker/config.json|*/.aws/*|*/.ssh/*) continue ;;
       *.pem|*.key|*.p12|*.pfx|*.jks|*/id_rsa*|*/id_ed25519*|*.tfvars|*.tfstate*) continue ;;
       */credentials*|*/secrets*|*/service-account*.json|*secret*|*credential*) continue ;;
       *$'\n'*) continue ;;
     esac
     printf '%s\n' "$f"
   done < "$T/all" > "$T/files"
   # grep exits 1 when nothing matches, which makes xargs exit 123
   tr '\n' '\0' < "$T/files" | xargs -0 grep -IlE \
     '_authToken|password[[:space:]]*[:=]|secret[[:space:]]*[:=]|api[_-]?key|BEGIN .*PRIVATE KEY|AKIA[0-9A-Z]{16}|ghp_|sk-|xox[bp]-' \
     > "$T/flagged" || [ $? -eq 123 ]
   echo "dir: $T"
   wc -l < "$T/files"
   cut -d/ -f1 "$T/files" | sort | uniq -c | sort -rn | head -20
   echo "flagged files:"; cat "$T/flagged"
   ```

   Show the user the file count, the top-level entries and the flagged files. Every flagged file
   is left out unless the user explicitly keeps it: delete the lines of the files they keep from
   `"$T/flagged"` with your file-edit tool. Their yes to uploading the rest is the sharing
   consent. It needs `zip` (any archiver that reads a path list works). Set `T` to the directory
   printed above; the second block drops the remaining flagged files and zips:

   ```bash
   set -eu
   T=/absolute/dir/printed/above
   grep -vxFf "$T/flagged" "$T/files" > "$T/approved" || [ $? -eq 1 ]
   zip -q -y -@ "$T/src.zip" < "$T/approved"
   wc -l < "$T/approved"
   wc -c < "$T/src.zip"   # the byte size for start_discovery_source_upload
   ```

   Call `start_discovery_source_upload` `{ agentId, sharingConfirmed: true, bytes }`. It returns
   `{ key, uploadId, partBytes, partUrls, expiresInSeconds }`: the part URLs expire after
   `expiresInSeconds` (30 minutes), so upload right away without pausing for the user. Write
   `partUrls` one per line to `"$T/urls"` with your file-edit tool. The next block may run in a
   different shell, so set `T` to the absolute directory printed above and `PART_BYTES` to
   `partBytes`. PUT part N to `partUrls[N-1]`, in order (Cognifence reads each part's ETag itself,
   so you don't pass any):

   ```sh
   set -eu
   T=/absolute/dir/printed/above
   PART_BYTES=0   # partBytes from the tool result
   split -b "$PART_BYTES" "$T/src.zip" "$T/part."
   n=$(wc -l < "$T/urls")
   [ "$(ls "$T"/part.* | wc -l)" -eq "$n" ] || { echo "part count differs from URL count" >&2; exit 1; }
   i=1
   while [ "$i" -le "$n" ]; do
     curl -sS --fail -o /dev/null -X PUT \
       --upload-file "$(ls "$T"/part.* | sed -n "${i}p")" "$(sed -n "${i}p" "$T/urls")"
     i=$((i + 1))
   done
   rm -rf "$T"
   ```

   A failed split or PUT stops the script: don't call `start_discovery` with `source` then, and
   delete `$T` yourself (the unused upload is discarded automatically). Delete it too if the user
   aborts. The directory is removed only after every part uploaded.

   Then call `start_discovery` `{ agentId, connectionId, probingConfirmed: true,
   source: { key, uploadId, sharingConfirmed: true } }`. If the user declines the upload, call
   `start_discovery` without `source`.
   `probingConfirmed` and `sharingConfirmed` are true only after the user's explicit yes. Keep the
   adapter running while discovery runs: it chats with the agent over Connect for hours.

8. **Report back.** Don't poll discovery: hand over the link and let the user watch it, keeping the
   adapter running meanwhile. Give the user the `agentId`, its stage and the link to the discovery run on the agent's
   **Discovery** page in the app. Tell them the next steps: rate the outcomes, publish the library,
   then evaluate with `run_starter_evaluation` or `run_evaluation`, which work once a discovery run
   has succeeded. Say what you integrated: the integration
   check's items with their status, which items the user chose to skip and why, whether
   `instrument` sends spans, and which tools they cover. If you ran an evaluation, read two or three conversations with
   `get_orange_conversation`. If none show tool calls, check the adapter log for whether the agent
   called a tool; if it did, check that its spans set the guide's attributes and are created inside
   `onMessage`, and tell the user the results lack tool context until that is fixed.
