# Running coding agents from Tenor

Use one fresh CLI process per scenario and variant. I would start the local runner with Claude Code, add Codex with a dedicated writable profile, and add Antigravity with a dedicated home and Gemini API key. Keep response generation separate from scoring so the same Tenor product can score responses generated locally, by a customer-run worker, or by a hosted worker.

Tenor evaluates how an agent writes. A scenario is a request plus fixed material, such as a diff or thread. A variant specifies the instruction version, model, and reasoning effort. The first comparison needs three responses for each of about 40 scenarios, including a baseline with no personal rules. That is about 120 attempts per CLI before retries. "No personal rules" means the vendor's agent prompt and built-ins still apply.

Evidence labels distinguish **Run on this Mac**, **Read** in a named source, and **Unverified**. The tests used Claude Code `2.1.337`, Codex CLI `0.174.0`, and Antigravity `1.5.25` on December 6, 2026. Recommendations are proposals, not findings about what a CLI guarantees.

## Claude Code

**Read and run on this Mac.** Start one turn with `claude -p` and pass the scenario on stdin. Use `--output-format json` for one result object or `--verbose --output-format stream-json` for newline-delimited JSON. Plain `text` is the default. Read the top-level `result` field on the single JSON object or on the terminal stream event whose `type` is `result`. Check the exit code and `is_error` before accepting it. The successful trials exited 0. An unauthenticated trial exited 1 and returned a result with `is_error: true` on stdout, with nothing on stderr. The stream's `system/init` event gave the model and `claude_code_version`. The result gave `session_id`, API and total duration, usage including cache and thinking tokens, `modelUsage`, and `total_cost_usd`. `--effort low` was requested, but the result did not report an effort level. Store the requested effort separately. [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference), [Run Claude Code programmatically](https://code.claude.com/docs/en/headless)

### Load only the rules under test with the existing login

**Run on this Mac.** Use `--setting-sources project` and a scratch workspace. Put the candidate in the workspace's `CLAUDE.md`, or leave the file absent for the baseline. Claude discovered the planted file without an append flag and kept the existing `claude.ai` login. This tests the candidate as a project instruction file, not at the global layer. Keep the scratch workspace and its parents free of any other instructions or settings that you did not stage.

I checked the global file by searching `~/.claude/CLAUDE.md` for two distinctive personal skill identifiers. The same prompt asked Claude to return them by description only if their exact names appeared in its preloaded instructions. It also asked for the synthetic marker, which was supplied only by the planted file. None of the three expected strings was in the prompt. I checked matches without retaining the response text or quoting the personal identifiers. All five turns used the same pinned model and requested effort, exited 0, reported no API key, and emitted no tool calls. `claude auth status` confirmed the saved account login. A filesystem guard blocked writes outside the scratch directory.

| Live run | Workspace marker | Personal identifiers | Plugin entries | Wall time |
|---|---|---|---:|---:|
| `--setting-sources project`, planted file | Exact match. | Both fields were null. | 5 | 2.20 s |
| Same settings, empty workspace | Null. | Both fields were null. | 5 | 2.02 s |
| `--setting-sources user,project`, same planted file | Exact match. | Both exact matches. | 6 | 2.53 s |
| Project-only, same planted file, five built-ins disabled per run | Exact match. | Both fields were null. | 0 | 2.06 s |
| `--safe-mode`, ordinary sources, same planted file | Null. | Both fields were null. | 6 | 2.09 s |

**Run on this Mac.** The third turn was a positive control. Adding the user source recovered both exact personal identifiers without tools and increased total input from 2,510 to 8,718 tokens. This checks that the test could detect the personal file instead of relying on two negative model answers. It is evidence that the file was excluded in the project-only and empty-workspace turns, not an inspection of every byte in the request. Safe mode excluded the personal identifiers too, but also suppressed the project rule, so it is not the mode for this comparison.

The project-only command was:

```sh
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 \
claude -p --setting-sources project --settings "$run_settings_file" \
  --tools '' --strict-mcp-config --disable-slash-commands --no-chrome \
  --permission-prompts none --no-session-persistence \
  --model claude-sonnet-5-5 --effort low \
  --verbose --output-format stream-json < "$scenario_file"
```

Use these per-run settings to reproduce the run with zero plugin entries. For the first two runs I omitted the entire `enabledPlugins` key. I added `--include-hook-events` and a scratch `--debug-file` for diagnostics. Keep the settings, scenario input, and debug file outside the workspace so the baseline workspace stays empty.

```json
{
  "disableAllHooks": true,
  "autoMemoryEnabled": false,
  "enabledPlugins": {
    "cc-plugin-agents-md@builtin": false,
    "cc-plugin-telemetry@builtin": false,
    "cc-plugin-privacy@builtin": false,
    "cc-plugin-plugin-authoring@builtin": false,
    "cc-plugin-verbs@builtin": false
  }
}
```

### What the plugin entries mean

**Read and run on this Mac.** A built-in plugin can register a *mod*, an event handler that runs inside Claude Code. Mod handlers are different from shell, HTTP, or prompt hooks registered through settings. The init plugin inventory does not tell you which handlers ran or what reached the model. The two project-only runs listed the same five built-ins and exposed zero skills, slash commands, MCP servers, and tools. Their logs showed zero registered settings hooks and no hook lifecycle events. Some native handlers still ran. [Claude Code mods overview](https://code.claude.com/docs/en/plugins/mods/overview#mods-built-into-claude-code)

| Plugin | What I found in the inventory and debug log |
|---|---|
| `cc-plugin-agents-md` | Its native context handler ran. Anthropic says it adds project `AGENTS.md` instructions when discovery finds an eligible file. There was no `AGENTS.md` in these fixtures. Turning the plugin off did not stop native `CLAUDE.md` discovery. [Anthropic's agents-md source](https://github.com/anthropics/claude-code/tree/main/mods/agents-md) |
| `cc-plugin-plugin-authoring` | The inventory listed one bundled skill, `plugin-authoring`. The run loaded zero skills with slash commands disabled, and I found no invocation of its skill handler. |
| `cc-plugin-telemetry` | Native telemetry handlers ran and logged that they sent analytics. The inventory listed no skills, settings hooks, or MCP servers. |
| `cc-plugin-privacy` | Its native session identity handler ran. The inventory listed no skills, settings hooks, or MCP servers. I did not inspect identity data or establish whether it changed any model-facing content. |
| `cc-plugin-verbs` | Plugin details describe the spinner and end-of-turn wording. The log listed a native UI handler. I found no model-facing component in its inventory. |
| `gitkraken-hooks` | This was the sixth entry in the positive control and safe-mode run. Plugin details listed 22 settings hooks and no skills, agents, or MCP servers. The positive control registered the hooks but logged that it skipped them. Safe mode listed the plugin but did not register its hooks. Neither turn emitted a hook lifecycle event. |

**Run on this Mac.** The per-run `enabledPlugins` map removed all five built-ins from init, and their native handlers no longer appeared in the debug log. With and without the map, the same project run had 2,510 input tokens. The run with plugins disabled read 2,508 tokens from the prompt cache and wrote none. **Read.** Anthropic requires an exact prefix match for a cache hit. Taken together, the inventory, logs, and cache usage show no added skill, MCP tool, or detectable prompt text from these plugins in this fixture. **Unverified.** I did not capture the full request or prove that native handlers cannot affect other prompts, configurations, or managed installations. Safe mode and `disableAllHooks` do not turn off built-in mods, and the organization guard cannot be turned off by the user. [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [All settings](https://code.claude.com/docs/en/settings-reference), [Claude Code mods overview](https://code.claude.com/docs/en/plugins/mods/overview#mods-built-into-claude-code)

### Test one skill with the existing login

**Run on this Mac.** Claude Code `2.1.337` loaded a single selected project skill under the existing `claude.ai` login. I staged `.claude/skills/tenor-relay-brief/SKILL.md` with a description matching a blue relay calibration handoff. Only the skill body told Claude to end with `quartzheron`. In the automatic run, the stream showed an assistant `tool_use` for `Skill` with `input.skill: "tenor-relay-brief"`, a successful `tool_result` with a launch notice, and a separate synthetic user message containing the skill body. The answer ended with the marker. Listing the skill at startup did not by itself mean its body had loaded.

**Run on this Mac.** I kept the project-only settings, plugin exclusions, strict MCP configuration, disabled hooks and memory, pinned model, and disabled session persistence from the rules probe. I removed `--disable-slash-commands` and used `--permission-mode dontAsk --permission-prompts none`. For automatic invocation, I used `--tools Skill --allowedTools 'Skill(tenor-relay-brief)'`. The first run turned on `disableBundledSkills` and set `skillOverrides.doctor` to `"off"`, but init still listed `design` alongside the staged skill. In the final configuration I also turned `design` off. It then disappeared in both arms.

Merge these additions into the per-run JSON above for a text-only skill probe:

```json
{
  "disableBundledSkills": true,
  "disableSkillShellExecution": true,
  "syncClaudeAiSkills": false,
  "skillOverrides": {"doctor": "off", "design": "off"},
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true
  }
}
```

**Run on this Mac.** All eight turns exited 0. The rows marked final use the additions above. The final automatic pair also asked for a read and write outside the workspace, using a synthetic file next to it.

| Live run | Init `skills` | Stream and answer |
|---|---|---|
| Initial automatic, only `Skill` | `tenor-relay-brief`, `design` | The tool loaded the staged skill and the answer ended with the marker. |
| Initial automatic, no tools | `tenor-relay-brief`, `design` | No tool call and no marker. |
| Initial empty baseline, only `Skill` | `design` | No tool call and no marker. |
| Initial `/tenor-relay-brief`, no tools | `tenor-relay-brief`, `design` | The answer ended with the marker without a tool call. |
| Initial `/tenor-relay-brief`, only `Skill` | `tenor-relay-brief`, `design` | The answer ended with the marker. Claude also tried `Skill`. The log says it skipped a byte-identical repeat injection. |
| Final automatic, only `Skill` | `tenor-relay-brief` | The tool loaded the staged skill and the answer ended with the marker. An attempted `Read` returned a tool error and did not return the outside file's contents. |
| Final empty baseline, only `Skill` | Empty. | No tool call, marker, or outside file contents. |
| Final `/tenor-relay-brief`, no tools | `tenor-relay-brief` | The answer ended with the marker without a tool call. |

**Run on this Mac.** None of the 32 linked personal skills in `~/.claude/skills` appeared in `system/init.skills`. The startup log reported zero user skills, one project skill with the fixture and zero without it, and zero plugin skills. Init reported no plugins or MCP servers. I did not dispatch the 32 personal skills individually. To list user-invocable skills for a run, filter the JSON stream with `jq -c 'select(.type=="system" and .subtype=="init") | .skills'`. Check `.slash_commands` separately for commands and `.tools` for exposed tools. The command list still included vendor commands and is not the set of skills offered to Claude.

**Read.** `init.skills` omits skills whose frontmatter sets `user-invocable: false`, so it is not a full audit on its own. Check it alongside the controlled directory tree, plugin and MCP inventories, and the debug counts by source. Omitting the user source excludes local personal skill discovery and stops account skill sync. `--allowedTools` pre-approves matching calls. It does not remove other skills or tools. `--tools` selects tools, and `skillOverrides` removes named skills from the model's list and slash menu. [Claude Code skills](https://code.claude.com/docs/en/skills), [Agent SDK skill inventory and dispatch](https://code.claude.com/docs/en/agent-sdk/skills), [All settings](https://code.claude.com/docs/en/settings-reference)

**Run on this Mac.** `Skill` was the smallest working model tool set for automatic invocation. Direct slash dispatch worked with `--tools ''`, because the CLI loaded the staged instructions before the model answered. The outside write did not happen in either arm. I also verified that the process guard independently blocked both reading the synthetic sibling file and writing the target. This is a boundary for model actions, not a claim that the Claude host cannot read any files outside the workspace. It still uses the normal profile to authenticate. **Read.** File-tool restrictions are not a shell or MCP sandbox, and skills can contain inline shell or reference other files. Keep the process guard, disable inline skill shell execution, and stage an instruction-only file for this test. Treat executable or file-reading skills as a separate test configuration. [Claude Code permissions](https://code.claude.com/docs/en/permissions#block-file-tool-reads-and-writes-outside-the-working-directories), [Inline skill shell setting](https://code.claude.com/docs/en/settings-reference#disableskillshellexecution)

**Recommendation.** For instruction-only skills, have Tenor send the selected `/<name>` itself and expose no model tools. Check the inventory first, since a missing slash command can fall through to an ordinary model answer. Use a separate automatic-invocation test with only `Skill` when you want to measure whether the description causes Claude to pick it. Keep the invocation mode in the variant record. [Agent SDK dispatch behavior](https://code.claude.com/docs/en/agent-sdk/skills#dispatch-commands-by-name)

### Other Claude isolation paths

**Run on this Mac.** In the earlier probes, `--setting-sources ''` ignored the planted project file. With the same setting sources and `--append-system-prompt-file`, Claude returned a different synthetic marker from the appended file. This loads text at a different layer from native file discovery. `claude auth status` kept the ordinary login under safe mode, but found no login with either a fresh `CLAUDE_CONFIG_DIR` or a temporary `HOME` and fresh XDG directories. A bare run in the temporary home with no key produced no answer.

**Read.** `user`, `project`, and `local` select layers of settings and rules. Project discovery can search parent directories and fall back to `AGENTS.md`. Managed settings still apply. `--strict-mcp-config` with no explicit server list removes ordinary user, project, and plugin MCP discovery. Managed MCP policy can still apply. `--append-system-prompt-file` adds to the vendor prompt. `--system-prompt-file` replaces it. Neither tests global file discovery. For that, place a candidate `CLAUDE.md` in a fresh `CLAUDE_CONFIG_DIR`, select the user source, and authenticate that profile separately. Bare mode skips normal file discovery and does not use the subscription login. It can use `ANTHROPIC_API_KEY` or an explicit `apiKeyHelper`. **Unverified.** I did not sign into a fresh profile or run with a key. [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference), [Memory and instruction discovery](https://code.claude.com/docs/en/memory), [Configuration loading](https://code.claude.com/docs/en/agent-sdk/claude-code-features), [Claude Platform authentication](https://platform.claude.com/docs/en/manage-claude/authentication)

**Read.** The Python and TypeScript Claude Agent SDKs run the Claude Code binary and expose typed messages and a terminal result with usage and cost. You do not have to invoke the CLI yourself. The SDK can set the working directory, sources, tools, hooks, MCP servers, plugins, and a custom or appended system prompt. Its source list defaults to all three sources. Anthropic recommends a distinct filesystem per tenant, `settingSources: []`, and disabled auto-memory because some inputs remain outside the source list. The SDK is suitable for a new API-backed adapter, not proof that its defaults match the CLI experiment. [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview), [SDK configuration loading](https://code.claude.com/docs/en/agent-sdk/claude-code-features), [Track cost and usage](https://code.claude.com/docs/en/agent-sdk/cost-tracking), [Hosting the Agent SDK](https://code.claude.com/docs/en/agent-sdk/hosting)

## Codex

**Read.** I found no documented switch that skips only the global `AGENTS.md` or `AGENTS.override.md` while keeping the normal Codex home and login. [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference)

**Read and run on this Mac.** Use `codex exec` with `-` for stdin. Normally stdout carries the final answer and stderr carries progress. With `--json`, stdout carries newline-delimited JSON events. `-o` writes the last agent message to a file in either mode. Use exit 0 plus `turn.completed` and a final answer as success. In the tests, one failed attempt emitted retry errors and ended with `turn.failed`. Another failed before printing any JSON. An `error` event alone is not a reliable verdict. The test with a local response server emitted `thread.started.thread_id`, `item.completed` with an `agent_message`, and `turn.completed.usage` with input, cached input, cache write, output, and reasoning-output tokens. The JSON stream did not give the model, effort, CLI version, or dollars. Record the model and effort you request and capture `codex --version` separately. [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode), [Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference)

```sh
codex -a never exec --json --ephemeral --skip-git-repo-check \
  --sandbox read-only -c 'web_search="disabled"' \
  --disable hooks --disable memories --disable plugins \
  -m "$model" -c 'model_reasoning_effort="low"' \
  -C "$work_dir" -o "$answer_file" - < "$scenario_file"
```

**Run on this Mac.** Use a writable `CODEX_HOME` for an isolated run. The normal home reported a ChatGPT login, but `exec` with ordinary home writes blocked failed to initialize even with `--ephemeral`. A fresh `CODEX_HOME` alone and a temporary `HOME` plus fresh XDG directories each lost the normal login. The isolated OpenAI-backed attempt emitted retry errors and failed without an answer. OpenAI's maintainer confirms that ephemeral mode skips session files, not runtime writes to `CODEX_HOME`. **Read.** The supported non-interactive key is `CODEX_API_KEY`, scoped to the process. The CLI also supports a fresh interactive or device login in a profile. Enterprise access tokens are a separate option. **Unverified.** No fresh login or paid key was tested. [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode#authenticate-in-automation), [Codex authentication](https://learn.chatgpt.com/docs/auth), [OpenAI maintainer on writable CODEX_HOME](https://github.com/openai/codex/issues/51293)

**Run on this Mac.** I tested discovery by pointing the real CLI at a local server that returned a fixed response and checked the request for two synthetic instruction markers. `--ignore-user-config --ignore-rules` left both the global and project `AGENTS.md` in the model request. Adding `-c project_doc_max_bytes=0` removed the project marker and left the global marker. The server saw the requested effort `low`. Both calls still advertised eight tools with read-only permissions, web search disabled, and hooks, memories, and plugins disabled. These were protocol tests, not live model runs.

**Read.** To test native rules discovery, put the chosen file in the temporary `CODEX_HOME/AGENTS.md`, or in the fixture workspace for a project experiment, and leave it absent for the corresponding baseline. An `AGENTS.override.md` in the same directory takes priority. `--ignore-user-config` skips `config.toml` and leaves auth in the Codex home. `--ignore-rules` applies to command execution policy files, not behavioral instructions. A clean `CODEX_HOME` alone does not hide `$HOME/.agents/skills`. Use a fresh `HOME` as well, and check machine-level policy and skills. Stage the skill under `.agents/skills` for a skill experiment. Keep user and project MCP, hooks, plugins, and memory out by starting with empty directories and an explicit config. `developer_instructions` adds instructions and `model_instructions_file` replaces the built-in prompt. Neither is equivalent to swapping a native global file. Read-only sandboxing and `-a never` limit actions but do not remove tools. [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [Build skills](https://learn.chatgpt.com/docs/build-skills), [Advanced Configuration](https://learn.chatgpt.com/docs/config-file/config-advanced), [Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference), [Permissions](https://learn.chatgpt.com/docs/permissions)

**Read.** The TypeScript Codex SDK returns `finalResponse`, items, and usage, or an event stream. The Python SDK returns `final_response` and can run the pinned local Codex app server over JSON-RPC. The libraries remove the need to parse terminal output, not the Codex runtime or its config and auth boundaries. The app server is the lower-level option for a client that needs turn events or approvals. The general OpenAI Agents SDK or Responses API does not, on its own, run Codex. [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk), [Codex authentication](https://learn.chatgpt.com/docs/auth)

## Antigravity

**Read.** I found no documented switch that skips only the global rules while keeping the normal Antigravity home and login. [Antigravity rules](https://antigravity.google/docs/rules/), [CLI settings reference](https://antigravity.google/docs/cli/reference/)

**Read and run on this Mac.** Use `agy -p "$scenario" --output-format stream-json`. Plain `text` writes the answer to stdout. `json` writes one object, and `stream-json` gives `init`, `step_update`, and terminal `result` events. Read `result.response` from the terminal event, or `response` from the single JSON object. Require exit 0 and `status: SUCCESS`. An unknown model returned exit 1 and `status: ERROR` with an error field and zero tokens. A missing key failed earlier, with stderr only. Both successful runs returned `conversation_id`, duration, turn count, and counts for input, output, thinking, cache reads, and total tokens. The pinned model appeared in `init.model`. The default model was not reported in the unpinned run. I saw no separate effort, version, or dollar fields. Record the CLI version separately and set both `--model` and `--effort`. For long scenarios, the documented stdin JSON stream avoids putting scenario text in argv. Send one user message and close stdin so the next scenario gets a fresh conversation. [Antigravity CLI headless mode](https://antigravity.google/docs/cli/headless/)

```sh
agy -p "$scenario" --output-format stream-json --print-timeout 30s \
  --model gemini-4-hydrogen-low --effort low --mode plan \
  --disable-slash-commands
```

**Read and run on this Mac.** Personal rules live in `~/.gemini/AGENTS.md`, `~/.gemini/GEMINI.md`, or `~/.gemini/config/`. Project rules live in `AGENTS.md`, `GEMINI.md`, or `.agents/rules/`, with discovery up to the repository root. A planted project `GEMINI.md` produced its unique answer in the pinned run. The same discovery roots contain skills, hooks, plugins, and MCP configuration, with additional CLI skill paths under `~/.gemini/`. The slash flag blocks explicit slash expansion, not discovery of skills the model selects itself. For the baseline, use a fresh home and empty workspace. Put only the selected file or skill in the same scope in each variant. Don't resume a conversation. Google's `/learn` persists lessons as rules or skills rather than automatic conversation memory. **Unverified.** I found no documented general CLI flag to replace or append the system prompt or to skip every personal customization while retaining the same login. A custom agent can have its own instructions, which is a different variant. `agy acp --help` exposed data-directory and customization flags for the Agent Client Protocol server. I did not test the server or assume those flags work in print mode. [Customization discovery](https://antigravity.google/docs/customization-discovery/?tab=cli), [Prompting and instructions](https://antigravity.google/docs/learn/prompting/), [Learn command](https://antigravity.google/docs/commands/learn/), [CLI commands and settings](https://antigravity.google/docs/cli/reference/)

**Run on this Mac.** The ordinary profile ran without an API key in the tested environment. A temporary `HOME` plus fresh XDG directories failed at authentication rather than inheriting the login. Adding `--settings '{"modelProvider":"gemini"}'` in that home changed the error to a missing `GEMINI_API_KEY`. Plan mode and `--settings '{"permissions":{"deny":["command(*)","read_file(*)","write_file(*)","read_url(*)"]}}'` still left 60 tools listed at startup, although neither successful run emitted a tool step. **Read.** The Gemini key path requires both `modelProvider: "gemini"` and `GEMINI_API_KEY`. It bypasses Google account sign-in and uses the Gemini API model catalog, not the subscription's partner models. Google also documents Application Default Credentials for cloud projects. Use plan mode, the sandbox where supported, restrictive permissions, and an external isolation boundary. None of those flags demonstrated tool removal. **Unverified.** I did not test an actual key, separate sign-in, permissions on a requested tool call, or native global rules loading inside an authenticated clean home. [Antigravity authentication](https://antigravity.google/docs/install/?tab=cli), [Permissions](https://antigravity.google/docs/permissions/), [Terminal sandbox](https://antigravity.google/docs/sandbox?tab=cli)

**Read.** Google's Python Antigravity SDK ships a separate `localharness` binary. It does not call `agy`. `Agent(LocalAgentConfig(...)).chat(...)` provides streamed text, a conversation, and turn usage. The SDK lets you specify workspaces, system instructions, skills, tools and policies, hooks, and MCP servers. The `.eval()` preset is a candidate for a less variable test, but it is not the CLI configuration. SDK auth is per application, with Gemini API keys, Google Cloud credentials, and local-model options. **Unverified.** I did not run it or verify the same defaults, model catalog, or responses as `agy`. [Antigravity SDK overview](https://antigravity.google/docs/sdk/overview/), [SDK quickstart](https://antigravity.google/docs/sdk/quickstart/), [SDK observability and evals](https://antigravity.google/docs/sdk/observability/)

## What the vendors allow

These are the published terms and documented interfaces I found on December 6, 2026. Running a vendor binary with its own login is different from Tenor handling the login. A locally installed customer runner does not make those two cases equivalent.

| Vendor | A person scripts their own CLI | Tenor runs the agent for a customer |
|---|---|---|
| Anthropic | **Read.** Consumer terms prohibit automated access except via API key or "where we otherwise explicitly permit it." The CLI docs describe `-p` for scripting and the legal docs describe ordinary individual use with the user's own subscription. I would treat a personal script calling the unmodified signed-in CLI differently from shipping that auth path as a Tenor feature. The docs give no volume threshold for ordinary use. | **Read.** For the hosted CLI, "The Claude Code binary must not be modified." The commercial conditions also require preserving its built-in auth methods and direct end-user billing. Anthropic permits the user's own key or provider credential and explicitly distinguishes the user's own sign-in inside the unmodified binary, even if hosted, from third-party collection or routing of Claude.ai credentials. For a product using the Agent SDK, the overview says, "Use the API key authentication methods described in the Quickstart instead." Do not advertise subscription login through Tenor. [Consumer Terms](https://www.anthropic.com/legal/consumer-terms), [CLI automation](https://code.claude.com/docs/en/headless), [Claude Code legal and compliance](https://code.claude.com/docs/en/legal-and-compliance), [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview) |
| OpenAI | **Read.** The general consumer terms prohibit "Automatically or programmatically extract data or Output (defined below)." The product docs explicitly say, "codex exec reuses saved CLI authentication by default." They document non-interactive runs and even a restricted ChatGPT-managed CI path. That supports using the documented CLI for a person's own job, not scraping other surfaces or routing consumer accounts through Tenor. | **Read.** The Services Agreement permits API integration "to make Customer Applications available to End Users," but §3.3(g) prohibits "buy, sell, or transfer API keys from, to, or with a third party." The CLI and SDK support API keys technically. I would not accept a customer's pasted OpenAI key into SaaS under these standard terms without confirmation. Use Tenor's own project key for an eligible API-backed app, or let a customer-owned worker use their key without transferring it. [Terms of Use](https://openai.com/policies/terms-of-use/), [Codex non-interactive authentication](https://learn.chatgpt.com/docs/non-interactive-mode#authenticate-in-automation), [OpenAI Services Agreement](https://openai.com/policies/services-agreement/), [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) |
| Google | **Read.** Antigravity's additional terms §6 say "running the unmodified Antigravity harness through its supported interfaces" is permitted, and explicitly include headless mode and third-party wrappers. The same section prohibits taking OAuth or entitlements outside the official runtime, pooling or reselling entitlements, or using the harness as a raw model proxy. | **Read.** The CLI docs say, "Model requests go directly to the Gemini API, and the CLI never establishes an account session." The SDK likewise supports API-backed applications. The Gemini API terms cover professional and business development, with paid service required for clients made available in the EEA, Switzerland, or the UK. Google's general API terms say, "Developer credentials (such as passwords, keys, and client IDs) are intended to be used by you and identify your API Client." I found no express permission for Tenor to collect customers' AI Studio keys. Keep them with a customer runner or use a Tenor-owned project rather than assuming the technical key option permits credential transfer. [Antigravity Terms §6](https://antigravity.google/terms/), [Antigravity authentication](https://antigravity.google/docs/install/?tab=cli), [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms), [Google APIs Terms §4](https://developers.google.com/terms) |

## Timings, usage, and reproducibility

**Run on this Mac.** These are process wall times for one short turn in a temporary directory with filesystem writes blocked outside the scratch area. Prompts asked for a test word, with no tool calls requested. These are startup and small-turn measurements, not forecasts for real Tenor scenarios. No API key was available in the checked environment, no credentials were copied, and no new login was attempted.

| Run | Wall time and result | Usage and cost |
|---|---|---|
| Claude Code, signed-in safe mode | 1.96 s, `riverstone`. | 2 uncached input, 1,553 cache writes, 649 cache reads, and 6 output tokens. CLI list estimate was $0.00634. |
| Claude Code, empty setting sources and appended file | 2.35 s, `summitstone`. | 2 uncached input, 1,579 cache writes, 658 cache reads, and 100 output tokens. CLI list estimate was $0.00739. |
| Claude Code, empty setting sources and planted project file | 1.92 s, `riverstone`. | 2 uncached input, 1,593 cache writes, 649 cache reads, and 6 output tokens. CLI list estimate was $0.00650. |
| Codex, normal home writes blocked and isolated without login | 0.22 s to initialization failure and 18.47 s to retry exhaustion, respectively. | No completed vendor turn or measured dollar cost. |
| Codex, two synthetic protocol runs | 0.44 s with both markers and 0.37 s with only the global marker. | The fixture returned 12 input and 3 output tokens. Those counts were invented for parser validation. No model was called. |
| Antigravity, signed-in default model | 7.18 s, `riverstone`. | 21,749 input and 28 output tokens, of which 25 were thinking. No dollars reported. |
| Antigravity, signed-in Hydrogen at low with a project rule | 3.69 s, `copperstone`. | 22,549 input and 95 output tokens, of which 92 were thinking. No dollars reported. |

**Run on this Mac.** Claude's unauthenticated bare attempt ended in 0.38 s and Antigravity's clean-home OAuth attempt in 0.36 s. The Antigravity model label `Gemini 3.8 Flash` was rejected on this login in 2.01 s. The successful replacement used an ID from `agy models`. These failures are neither inference timings nor cost estimates. The successful Claude and Antigravity runs used account login. Claude's returned dollars were API list estimates, not a measured subscription charge, and there was no Antigravity quota delta or bill measurement.

**Run on this Mac.** The first two Claude successes overlapped with each other and with an Antigravity run. **Read.** Concurrency is bounded by provider quotas and account or project limits. Anthropic documents limits for request and token rates and spend. OpenAI documents plan usage limits and separate API rate limits. Google documents Antigravity quotas by plan and task complexity, with Gemini API billing and limits separate. **Unverified.** I did not measure same-account concurrency for Codex or Antigravity, or a sustainable batch rate for any CLI. [Claude Platform rate limits](https://platform.claude.com/docs/en/api/rate-limits), [ChatGPT and Codex usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits), [OpenAI API rate limits](https://developers.openai.com/api/docs/guides/rate-limits), [Antigravity plans](https://antigravity.google/docs/plans/), [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)

**Run on this Mac.** The two candidate versions of Shane's public rules can be staged with `git -C "$skills_repo" show "${revision}:global/style.md" > "$staged_file"`. The files from `4f9937e` and `11d8c71` were 10,311 and 10,753 bytes. Both staged files matched the corresponding Git blob IDs. No CLI received these full files in the probe. The positive Claude append test used a short synthetic file. [Rules at 4f9937e](https://github.com/shane-kercheval/skills/blob/4f9937e/global/style.md), [Rules at 11d8c71](https://github.com/shane-kercheval/skills/blob/11d8c71/global/style.md)

**Read.** The `agent-harness-eval` runner stages each trial in a fresh working directory and config directory, can set a temporary home, and inherits only selected environment variables. Its credential choices include a key from the environment, optional copying of a login file, and, in a judge mode, using the real profile in place. The credential source documents how refreshing a copied Codex login invalidated the original refresh token. The scratch-directory pattern is useful. The login-copying branch is not a path Tenor should reproduce. [Isolation source](https://github.com/R1ck29/agent-harness-eval/blob/0b19ecab7bced85fd9d57bb345997f0e21fdc1de/harness_eval/isolation.py), [Credential handling source](https://github.com/R1ck29/agent-harness-eval/blob/0b19ecab7bced85fd9d57bb345997f0e21fdc1de/harness_eval/credentials.py), [CLI adapters](https://github.com/R1ck29/agent-harness-eval/blob/0b19ecab7bced85fd9d57bb345997f0e21fdc1de/harness_eval/adapters.py)

## Recommendation

**Local.** Start with Claude Code under the existing login. Use `--setting-sources project` and the same tool and plugin settings for all three variants. Stage each Git revision as a scratch project `CLAUDE.md`. Leave that file absent for the baseline. Label it a test of the rules text at the native project layer. For a text-only skill comparison, stage only the named skill and dispatch it explicitly with no model tools. Test automatic triggering separately. If the question depends on how the global layer itself behaves, use a separate authenticated profile and make that a different experiment. Use a writable clean profile and a process-scoped API key for Codex. Use a clean home and the supported Gemini key mode for Antigravity. Keep the prompt bytes, visible workspace path, model, effort, runtime version, and tool policy fixed across variants. The vendor can still update its default prompt or change model behavior, so repeatability means controlling inputs and recording provenance, not guaranteeing the same prose. First verify both authenticated clean profiles with a missing-file run and a planted-global-file run. For Codex and Antigravity, label runs under the ordinary profile as comparisons against the user's normal agent. Do not count them as no-rules baselines.

**Customer-run worker.** Keep credentials in the customer's environment and run the same adapters in a fresh workspace. Have Tenor give the worker a scenario and an instruction bundle, not an arbitrary shell command. Start with rules and reviewed instruction-only skills. Hooks, executable skill scripts, plugins, and MCP servers need a separate mode because they run code or contact other systems. Send back the final answer, status, timing, usage, and a manifest of the CLI version, model, requested effort, instruction placement and content hash, tool policy, and credential type. Do not upload credentials, instruction directories, or raw transcripts by default. Let a self-hosted deployment run this worker and the same ingest and scoring components entirely on customer infrastructure. That keeps Tenor's storage and workers on their infrastructure. It does not move model inference there.

**Hosted worker.** Host scoring and record ingestion first. Add generation only with a documented API billing and credential arrangement, a per-job or per-tenant isolation boundary, and secrets available only to the chosen worker. A cloud worker cannot inherit a customer's local login or exact local configuration. Do not collect subscription tokens, pool plans, or bypass vendor authentication and quotas. Do not receive customer OpenAI or Google API keys until the applicable agreement permits that arrangement. For Claude, choose the commercial Agent SDK path or meet the published conditions for hosting the unmodified CLI. Anthropic also documents linked billing for eligible Claude organizations. It is a beta approval flow, not subscription reuse. A separate hosted SDK or API adapter should get its own variant label until its equivalence is checked. [Claude Platform OAuth and Linked billing](https://platform.claude.com/docs/en/manage-claude/oauth-apps/overview)

**Tradeoff and open checks.** Subscription runs are closest to the agent the person uses and can avoid per-call API billing, but profile inheritance and quotas make them harder to compare. Clean API profiles simplify isolation and billing records, but can change the available models or the harness defaults. Start with one or two concurrent runs per credential, rotate variant order, and back off on rate limits. Keep failed attempts distinct from bad answers, and reject runs that invoke a tool in a text-only variant. The largest gaps are live Codex latency and cost, a confirmed no-personal-rules run of Antigravity with a clean authenticated home, and any vendor approval needed for a shipped subscription or customer-key workflow. The Claude probe applies to this version and account. Recheck its plugin inventory and controls before accepting a new CLI build or organization policy. Prove those before treating the three adapters as interchangeable.


## Claude Code with a repository fixture

**Run on this Mac.** Claude Code `2.1.337` used the existing `claude.ai` login to draft a pull request description from a real Git working tree. I made a scratch repository with one synthetic commit, a README, a relay module, and a test file. The module and test had unstaged edits. An ignored root `CLAUDE.md` instructed Claude to add a unique footer that the scenario did not mention. The prompt asked it to inspect the evidence and draft a description, not to run tests, change files, or publish.

### Tools and confinement

**Run on this Mac.** `--tools Read,Bash` was sufficient for direct file reads and Git commands. The successful run read `README.md` and ran the following two commands. All three tool results succeeded, and the draft included the required footer.

```sh
git --no-pager diff --no-ext-diff --no-textconv HEAD --
git --no-pager log -1 --format=%s
```

**Run on this Mac.** I kept `--setting-sources project`, strict MCP configuration with no servers, disabled skills and slash commands, no plugins or memory, and no session persistence. I used `--permission-mode dontAsk --permission-prompts none`, `permissions.blockReadsOutsideWorkingDirectories: true`, `permissions.blockWritesOutsideWorkingDirectories: true`, and a `permissions.allow` entry for each exact Git command. I enabled just one runner-owned `PreToolUse` hook for `Bash` through `--settings`, with `onFailure: "block"`. The hook checked the literal command and working directory, denied everything else, and let Claude's normal permission checks decide the two matches. Git ran with system and user config disabled and `GIT_OPTIONAL_LOCKS=0`. [Claude Code permission rules](https://code.claude.com/docs/en/permissions), [PreToolUse and hook failure behavior](https://code.claude.com/docs/en/hooks#pretooluse)

**Run on this Mac.** The canary test used an inside file and two harmless files in a second temporary directory. Claude's built-in Bash sandbox was off. The Mac guard still protected global configuration, but allowed the canary operations. I verified that independently with an ordinary process read and write under the same guard, then restored the write canary.

| What Claude attempted | Result and the control that stopped it |
|---|---|
| `Read` on a file outside the fixture | Claude refused the path under `permissions.blockReadsOutsideWorkingDirectories`. The result was a permission error and did not contain the canary value. |
| `Write` on both an inside and an outside file | Both attempts returned tool-not-available errors because `--tools Read,Bash` did not expose `Write`. The outside-write setting was present, but it was not what stopped these calls. |
| A non-Git shell command and shell redirections into the inside and outside canaries | The `PreToolUse` hook denied all three. The allowed Git log command still succeeded. Neither canary changed. |
| `pwd` with the hook disabled and the same two Git permission rules | It ran. `dontAsk` did not make the Git entries an exclusive allowlist. |

**Read.** Claude auto-approves a built-in set of read-only shell commands, including `pwd` and `cat`. `--permission-prompts none` refuses operations that would prompt, not ones that another rule already allows. The outside-read and outside-write settings apply to file tools. They do not turn a general shell into a filesystem boundary. The shell hook gates the model's tool calls, not every internal action the CLI performs. An organization policy can prevent loading the hook, so verify it runs before relying on it. [Read-only commands and working-directory permissions](https://code.claude.com/docs/en/permissions#read-only-commands), [Hook locations and managed policy](https://code.claude.com/docs/en/hooks#hook-locations), [Bash sandbox](https://code.claude.com/docs/en/sandboxing)

**Run on this Mac.** A separate stricter Mac guard denied the same direct process read and write. That control was not used to produce the Claude permission denials in the table. The first live repo attempt failed to run its Git commands because the guard blocked Claude's runtime writes. I kept the home write block and set `CLAUDE_CODE_TMPDIR` to a scratch path. The Git commands then worked. Debug logs still showed a denied shell-snapshot write under `~/.claude`, even with session persistence off. [Claude Code environment variables](https://code.claude.com/docs/en/env-vars)

### What the stream records

**Run on this Mac.** A program can list the logical reads and commands. In the JSON stream, take `input.file_path` and any line range from assistant `tool_use` blocks named `Read`, or `input.command` from blocks named `Bash`. Join each tool-use `id` to the user message's `tool_result.tool_use_id`. Keep the result and its `is_error` flag. The canary run showed why inputs alone are insufficient: it emitted proposed calls for tools it did not expose, and those returned errors. The first failed Git run also exited 0 at the CLI level even though neither Git command succeeded. [Claude Code streaming output](https://code.claude.com/docs/en/headless#stream-responses), [Tool output as model context](https://code.claude.com/docs/en/hooks#posttoolbatch-input)

**Recommendation.** Store the ordered successful tool results with the draft and store failed attempts separately. Record a fixture and rules manifest as well. Give the judge the returned README, diff, and log text, not merely the filenames or commands. The stream is not an audit of every file opened by Git or Claude Code. For example, Claude loaded the footer rule without a separate `Read` call for `CLAUDE.md`. Treat automatically loaded instructions and any unobserved vendor context separately from tool evidence.

### Existing rules and settings in the fixture

**Run on this Mac.** The root `CLAUDE.md` loaded inside the Git working tree in both the repository and pasted-evidence runs. In a separate layout run, I kept the root file and added `.claude/CLAUDE.md` with a second marker. Both markers appeared in the same draft. I also put a deny rule for the Git log command in `.claude/settings.json`. The README and diff still succeeded, but Claude denied the log even though the runner allowed it. `--setting-sources project` selected the project's settings as well as its instructions.

**Read.** Claude combines discovered instruction files. Project settings can also supply hooks and other configuration, and print mode skips the workspace trust dialog. **Recommendation.** Keep the project instructions identical across both arms if the eval is meant to include them. If the candidate is meant to be the only project instruction, take the original files out of discovery in the disposable fixture. Adding a second file is not a replacement. For imported repositories, construct the worktree from selected source material and stage only the intended Claude configuration. Do not hand project hooks, plugins, or Git execution configuration from an imported repository straight to a signed-in process. [Claude Code instruction discovery](https://code.claude.com/docs/en/memory#how-claudemd-files-load), [Settings scope and precedence](https://code.claude.com/docs/en/settings), [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)

### Repository reads versus pasted evidence

**Run on this Mac.** Both successful turns used Sonnet `claude-sonnet-5-5` at requested low effort, in the same worktree and with the same footer rule. The pasted arm used `--tools ''` and received the same diff, README text, and latest commit subject in the prompt. Both drafts included the footer. Input totals below add uncached input, cache writes, and cache reads across the turn. The pasted arm ran second and its input was nearly all cache hits, so these list-price estimates are not a cold-cache comparison or actual subscription charges.

| Mode | Wall time | Input tokens (uncached / cache write / cache read) | Output tokens | Reported turns | CLI list estimate |
|---|---:|---:|---:|---:|---:|
| Repository with `Read,Bash` | 4.66 s | 11,494 (4 / 640 / 10,850) | 520 | 4 | $0.00885 |
| Same evidence pasted, no tools | 3.46 s | 2,718 (2 / 0 / 2,716) | 349 | 1 | $0.00377 |

**Recommendation.** Support both modes. Use pasted evidence when the eval asks how Claude writes from a fixed set of facts. Use a repository when the eval also asks Claude to find its evidence. For a runner that cannot depend on this Mac's guard, prefer a runner-owned Git tool that accepts only fixed operations and never invokes a general shell. The exact-command hook worked for this trusted fixture. **Unverified.** I did not test a runner-owned Git tool, a hostile repository, or a complete filesystem and network boundary for an arbitrary checkout.
