# Getting responses from base models, skills, and custom agents

Tenor needs one response from the agent under test for each scenario and variant, and a record of what produced it. This document answers how Tenor gets that response when the agent is not a coding-agent CLI, and how existing eval products connect to their customers' agents. It covers three kinds of agent:

- **A. A base model** called through a provider's API with a system prompt.
- **B. A base model with skills,** attached through the provider's API or agent SDK, with no coding-agent CLI between.
- **C. A custom agent the customer built,** at an endpoint that is public or inside the customer's network.

The coding-agent CLIs (Claude Code, Codex CLI, Antigravity) are covered in [Running coding agents from Tenor](coding-agent-clis.md) and appear here only in the recommendation. The research was done on 2026-12-06. Tenor's plans for a hosted service and for deployment on a company's own infrastructure are newer than Shane's original brief, since removed from the repository (the brief), and the recommendation covers both.

## How claims are marked

- **(run)** means I ran a command on this machine and saw the result. No provider API key is set here (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `GOOGLE_API_KEY`, and `GOOGLE_APPLICATION_CREDENTIALS` are all unset), so I made no model calls.
- **(read: link)** means a research agent working for me read that page, package source, or issue on 2026-12-06. Source references to litellm are to version 1.112.2, which the agent downloaded into a temporary folder outside this repo.
- **(search summary)** or **(vendor announcement)** after a source means only a search-result summary or a marketing page supports the claim.
- **(unverified)** means nobody checked it.
- **(inference)** marks my own reasoning from the sourced facts.

## Summary

1. **One SDK for base models and judges.** litellm covers OpenAI's Chat Completions models and Gemini for structured output, reasoning effort, and the served model id. It does not cover Claude reliably, and it silently replaces some effort values, which would corrupt Tenor's record of what produced a response. I recommend each provider's own SDK behind a small Tenor interface. This disagrees with the brief's leaning toward litellm.
2. **Skills without a CLI.** All three providers now run a `SKILL.md` folder through an API, but each in its own request shape and its own sandbox, and none is the same harness as the provider's CLI. Anthropic's Messages API with skills is the only GA one. Pasting a skill's text into the system prompt works with any model and tests the instruction text, but not whether the model chooses to use the skill.
3. **Custom agents.** An HTTP endpoint described by a request template and a response-extraction expression is the only method that works with any custom agent. OpenAI-compatible endpoints and A2A are presets of it. No method returns the model id in a standard field, so Tenor has to record whether each provenance field was observed, reported by the agent, or declared by the user.
4. **Prior art.** Every product checked lets the customer's own code run the agent and upload the results, and that is where they have converged. When a hosted product's servers call an agent themselves, the agent usually has to look like an OpenAI-compatible model. Of the products checked, only Confident AI's servers call an arbitrary HTTP endpoint as the agent. For agents inside a private network, products either have the customer run an outbound-only relay or ship a self-hosted install. OpenAI and Anthropic both retired their hosted eval tools in 2026.
5. **The eval platform spec.** Its runner that lives where the agent is and only calls outward fits Tenor's hosted and self-hosted deployments. Its adapter protocol and ingest endpoint fit only in much smaller form: one operation that turns an input into a response, and one write that stores a response.

**Recommendation.** Four connection methods: a built-in model call, a command adapter, an HTTP endpoint with a mapping, and a push of responses produced elsewhere. A runner executes the first three wherever the agent and its credentials are, and writes through the same path as the push. Details, secrets per deployment, and tradeoffs are in [Recommendation](#recommendation).

## 1. One SDK for the base model and the judges

The question is open question 9 in the brief: does one common SDK give structured output against a JSON schema, a reasoning-effort setting, and the exact id of the model that served the call with its token usage, for current Anthropic, OpenAI, and Google models?

### Current models

- **Anthropic:** `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`. Anthropic says "Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on." (read: [Anthropic models overview](https://platform.claude.com/docs/en/about-claude/models/overview))
- **OpenAI:** `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna`. `gpt-5.5-pro` is still listed and works only on the Responses API. (read: [OpenAI models](https://developers.openai.com/api/docs/models), [gpt-5.5-pro](https://developers.openai.com/api/docs/models/gpt-5.5-pro))
- **Google:** `gemini-4-carbon`, `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-3.8-flash`, and others. Google already sends requests for `gemini-2.5-pro` to `gemini-3.8-flash`, and will send `gemini-4-argon` requests to `gemini-4-carbon` after 2026-12-15, so the id Tenor requests can differ from the model that answers. (read: [Gemini models](https://aistudio.google.com/docs/models))

The Google redirect means Tenor has to store the model id the provider returns, not the one it asked for.

### What litellm does and what each provider's SDK does

| Need | Anthropic | OpenAI | Google (Gemini API and Vertex AI) |
|---|---|---|---|
| Structured output against a JSON schema | litellm sends the schema in the top-level `output_format` field with a beta header, which Anthropic has deprecated in favor of `output_config.format` (read: litellm source `llms/anthropic/chat/transformation.py`; [Anthropic structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)). When effort is also set, litellm adds `output_config.effort`, and open [issue #44598](https://github.com/BerriAI/litellm/issues/44598) reports that Claude then ignores the schema and answers in prose (unverified: no live call). litellm moves constraints Claude rejects, such as `minLength` and `maxItems`, into the field description, and falls back to a forced tool call for a schema with an open object when no thinking is requested; forced tool use returns 400 on Opus 5.5, Sonnet 5.5, and Fable 5.2 (read: same source; [Anthropic OpenAI SDK compatibility](https://platform.claude.com/docs/en/api/openai-sdk)). The Anthropic SDK's `messages.parse()` sends `output_config.format` and validates the reply against the original schema (read: [structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)). | litellm passes `response_format` through unchanged, so OpenAI's strict `json_schema` mode applies (read: litellm source `llms/base_llm/base_utils.py`). Strict mode requires every field in `required` and `additionalProperties: false`, and rejects `allOf`, `not`, and `if`/`then`/`else` with an error (read: [OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs)). | litellm sends `responseJsonSchema` for Gemini 2 and later (read: litellm source `llms/vertex_ai/gemini/vertex_and_google_ai_studio_gemini.py`). Google says "The model ignores unsupported properties", so an unsupported keyword produces no error and no enforcement (read: [Gemini structured output](https://aistudio.google.com/docs/structured-output?generate-content=true)). |
| Reasoning effort | litellm silently sends `low` when asked for `minimal`. On Opus 5.5, Sonnet 5.5, and Fable 5.2 it sends nothing when asked for `none`, so the model runs at its default effort (read: litellm source `llms/anthropic/chat/transformation.py`). The API's `output_config.effort` accepts `low`, `medium`, `high`, `xhigh`, and `max` on all four current models (read: [Anthropic effort](https://platform.claude.com/docs/en/build-with-claude/effort)). | litellm checks the level against its model map and raises on an unsupported one, or drops it with only a log line when `drop_params=True` (read: litellm source `llms/openai/chat/gpt_reasoning_transformation.py`). `gpt-6.2-astra` and `gpt-6.2-sol` reject `none` (read: [gpt-6.2-astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra)). | litellm silently sends `minimal` or `low` when asked for `none`, sends `low` for `minimal` on every Gemini 4 model, and raises on `max` even with `drop_params` (read: litellm source, same Gemini file; [issue #46468](https://github.com/BerriAI/litellm/issues/46468)). Thinking cannot be turned off on Gemini 3 and later (read: [Gemini thinking](https://aistudio.google.com/docs/thinking)). |
| Served model id and token usage | litellm's `response.model` is the `model` field Claude returned. Thinking tokens come from `usage.output_tokens_details.thinking_tokens`, and cache reads and writes are kept. The request id is in `_hidden_params["additional_headers"]` (read: litellm source `transformation.py`, `common_utils.py`). | On Chat Completions, litellm returns OpenAI's own `model` field and usage, including reasoning and cached tokens (read: litellm source `convert_dict_to_response.py`). Whether OpenAI returns a dated snapshot when asked for an alias is unverified. | litellm's `response.model` is Google's `modelVersion`, and `thoughtsTokenCount` becomes `reasoning_tokens` (read: litellm source, same Gemini file). |
| Responses-only models | Not applicable. | `litellm.completion()` sends `gpt-5.5-pro` through a bridge to the Responses API that replaces the served model id with the name the caller requested (read: litellm source `completion_extras/litellm_responses_transformation/transformation.py`). Calling `litellm.responses()` directly keeps OpenAI's `model` field (read: litellm source `llms/openai/responses/transformation.py`). | Not applicable. |

Two other facts bear on the choice:

- **Two malicious litellm releases reached PyPI in 2026.** Versions 1.82.7 and 1.82.8 (2026-03-24) were published with stolen PyPI credentials and stole credentials from the machines that installed them (read: [litellm issue #24518](https://github.com/BerriAI/litellm/issues/24518)). Version 1.107.0 (2026-10-21) shipped a credential stealer that ran at every Python startup, and PyPI quarantined it (read: [Mend write-up](https://mend.io/blog/litellm-1-107-0-compromised); PyPI's JSON API shows no files for 1.107.0).
- **The providers' OpenAI-compatible endpoints do not fill the gap.** Anthropic's ignores `reasoning_effort`, returns empty token details, and is "not considered a long-term or production-ready solution" (read: [Anthropic OpenAI SDK compatibility](https://platform.claude.com/docs/en/api/openai-sdk)). Google's is in beta and covers only the Gemini API, not Vertex AI (read: [Gemini OpenAI compatibility](https://aistudio.google.com/docs/openai)). pydantic-ai calls each provider's own SDK, but its unified `thinking` setting also maps a level to the nearest one the model accepts (read: [pydantic-ai thinking](https://pydantic.dev/docs/ai/advanced-features/thinking/)).

### Conclusion for question 9

Use each provider's own SDK: Anthropic `messages`, OpenAI `responses`, and google-genai `generate_content`, behind one Tenor interface that takes a model id, an effort, a system prompt, the input, and an optional schema, and returns the text, the parsed object, the served model id, the request id, the effort sent, and usage (inference). Three reasons:

- Tenor's judges will send a schema and an effort in the same request to Claude, which is the case issue #44598 reports as broken, on a parameter Anthropic has deprecated.
- Tenor records the effort that produced each response, and litellm changes `none` and `minimal` on Claude and Gemini without raising. Tenor would need its own table of valid efforts per model even with litellm.
- The cost is three small adapters that Tenor updates when a provider adds a parameter. The alternative is a dependency whose PyPI releases were compromised twice this year.

If Shane keeps litellm, the litellm research agent's split is: the Anthropic SDK for Claude, `litellm.completion()` for OpenAI Chat Completions models and Gemini, `litellm.responses()` for Responses-only models, `drop_params=False`, Tenor's own effort table checked before each call, and litellm pinned by hash.

## 2. A base model with skills

A skill is a folder with a `SKILL.md` (front matter with a name and description, then instructions) and optional scripts and reference files. The format is published as an open specification at [agentskills.io](https://agentskills.io/specification), which adopted governance under LF Projects on 2026-11-04 (read: [Agent Skills governance](https://github.com/agentskills/agentskills/blob/main/GOVERNANCE.md)).

### What each provider offers

| Offering | Request shape | Where the skill's files live | Where its code runs | What returns | Status |
|---|---|---|---|---|---|
| Anthropic Messages API with skills | `POST /v1/messages` with `container.skills: [{type: "custom", skill_id, version}]` and the code execution tool in `tools`. | Uploaded with `POST /v1/skills`, shared across the workspace. No inline option. At most 20 skills per request and 30 MB per skill. | An Anthropic container with "Internet access: Completely disabled" (run: `curl` of the code execution tool page). | Text blocks, tool-use and tool-result blocks, a `container` id, and `file_id`s for files the skill wrote. | GA since 2026-08-19. |
| Claude Managed Agents | `POST /v1/agents` with `skills`, then an environment, a session, and a `user.message` event, with header `anthropic-beta: managed-agents-2026-04-01`. | Uploaded through the Skills API, or read from `.claude/skills/` in a mounted GitHub repository. | An Anthropic or self-hosted sandbox. Network is unrestricted unless the request limits it. | A server-sent event stream; the session's `usage` holds tokens and cost. | Beta since 2026-04-08. |
| Claude Agent SDK | Python or TypeScript library; skills load from `~/.claude/skills` or `.claude/skills`. | The caller's filesystem. | The caller's machine. | Messages from Claude Code. | It is "a library that runs the Claude Code binary", so it belongs with the CLIs. |
| OpenAI Responses API with the shell tool | `POST /v1/responses` with a `shell` tool whose `environment.skills` lists skill references, or local paths for a local shell. | Uploaded with `POST /v1/skills`, sent inline as a base64 zip, or on the caller's machine. One `SKILL.md` per skill, at most 25 MB uncompressed. | An OpenAI container with no outbound network by default, or the caller's machine. | `shell_call` and `shell_call_output` items, `output_text`, and a container id. | Launched 2026-02-10, with no beta or GA label. |
| OpenAI Agents API | `client.beta.agents.sessions.create`, giving "Access to the Codex harness through an OpenAI-managed API". | A plugin zip, or directories in a self-hosted sandbox. | An OpenAI-hosted or self-hosted sandbox. | Session events. | Public beta since 2026-09-10. |
| OpenAI Agents SDK | `SandboxAgent` with a `Skills` capability. | A local directory or a Git repository. | A sandbox the caller chooses: local, Docker, or a hosted provider. | Agent run results. | Released 2026-04-15. |
| Gemini API managed agents | `POST /v1beta/interactions` with `agent: "antigravity-preview-09-2026"` and skill files under `.agents/skills/<name>/SKILL.md` in `environment.sources`. | Sent inline (1 MB per file, 2 MB total), or mounted from Git or Cloud Storage. No upload registry. | A Google sandbox with unrestricted outbound network by default, or a self-hosted one. | An `Interaction` with `steps`, and `usage` on stream events. | Preview. |
| Google Agent Development Kit | `SkillToolset(skills=[load_skill_from_dir(path)])` in an agent's tools. | The caller's filesystem, code, or Google's Skill Registry (preview). | A code executor the caller configures; without one, scripts do not run. | ADK agent events. | Python supported; TypeScript and Kotlin experimental. |

Sources: [Anthropic skills guide](https://platform.claude.com/docs/en/build-with-claude/skills-guide), [Anthropic Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), [Anthropic release notes](https://platform.claude.com/docs/en/release-notes/overview), [Managed Agents quickstart](https://platform.claude.com/docs/en/managed-agents/quickstart), [Managed Agents skills](https://platform.claude.com/docs/en/managed-agents/skills), [Managed Agents environments](https://platform.claude.com/docs/en/managed-agents/environments), [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview), [Agent SDK skills](https://code.claude.com/docs/en/agent-sdk/skills), [OpenAI skills guide](https://developers.openai.com/api/docs/guides/tools-skills), [OpenAI shell tool](https://developers.openai.com/api/docs/guides/tools-shell), [OpenAI Agents API](https://developers.openai.com/api/docs/guides/agents-api/overview), [OpenAI Agents SDK sandboxes](https://developers.openai.com/api/docs/guides/agents/sandboxes), [Gemini managed agents](https://ai.google.dev/gemini-api/docs/custom-agents), [Gemini agent environment](https://ai.google.dev/gemini-api/docs/agent-environment), [ADK skills](https://adk.dev/skills/) (all read).

Provider-neutral frameworks that load a `SKILL.md` folder for any model include LangChain Deep Agents (read: [Deep Agents skills](https://docs.langchain.com/oss/python/deepagents/skills)) and Microsoft Agent Framework (read: [Agent Framework skills](https://learn.microsoft.com/en-us/agent-framework/agents/skills)).

### What a customer has to set up

- **Anthropic Messages API:** upload each skill and include the code execution tool. Skills, code execution, and the Files API are excluded from zero data retention, and container data is kept up to 30 days (read: [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)). A skill referenced as `"latest"` changes when anyone in the workspace uploads a new version, so Tenor should record the version number the request used (read: [skills guide](https://platform.claude.com/docs/en/build-with-claude/skills-guide); inference for the recording).
- **OpenAI Responses API:** upload or zip each skill. A hosted container needs an admin allowlist before it can reach the network. Whether hosted skills work under zero data retention is unverified.
- **Gemini managed agents:** use the `v1beta` API. Interactions are stored for 55 days on the paid tier unless the request sets `store=false` (read: [Interactions overview](https://ai.google.dev/gemini-api/docs/interactions-overview)).

### Fidelity to the CLI

A skill run through an API is not the same test as the same skill in a coding-agent CLI:

- Claude Code's own docs say "Claude Code-only body features, such as dynamic context injection, don't function in claude.ai chat or through the API." (run: `curl` of the [Claude Code skills page](https://code.claude.com/docs/en/skills))
- Through the Messages API, Claude reads `SKILL.md` with a shell command in the container, while Claude Code loads it through its Skill tool, and the API request has no Claude Code system prompt (read: [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)).
- OpenAI says "Skill instructions are user prompt input (not system prompt input)" in the Responses API (read: [OpenAI skills guide](https://developers.openai.com/api/docs/guides/tools-skills)).
- The managed-agent products are closer to their CLIs. Gemini's Antigravity agent "uses the same harness as the Antigravity IDE" (read: [Antigravity agent](https://ai.google.dev/gemini-api/docs/antigravity-agent)), and OpenAI's Agents API runs the Codex harness. No page says whether Claude Managed Agents runs Claude Code's harness (unverified).

Pasting the text of `SKILL.md` into the system prompt is the cheapest way to test a skill's instructions on any model. No provider documents a measured difference between that and an attached skill. The difference that follows from the docs is that pasting skips the model's decision to load the skill, gives the text system-prompt priority, and provides no scripts (inference).

### What this means for Tenor

For a writing skill, Tenor can test three things, and each is a different variant:

1. The skill's text in the system prompt, through the built-in model call. This tests whether the words produce the writing the reader wants.
2. The skill attached through a provider's skills API. This tests the skill as a product built on that API would run it. Each provider has its own request shape, upload step, and sandbox, so each is its own adapter.
3. The skill under the CLI, which is what Shane uses. The CLI research covers that.

None of the provider skill APIs is common across providers, and each needs an upload or a sandbox, so I would put kind B behind the command adapter (a short script per provider) rather than in Tenor's core (inference). The variant record for kind B needs the skill's id and version, or a hash of the folder.

## 3. Calling a custom agent

### HTTP endpoint with a request and response mapping

The customer gives a URL, a body template with variables for the scenario's input, the auth setting, and an expression that extracts the reply from the response. The agent needs no new code.

- promptfoo's HTTP provider takes a Nunjucks body template, headers, and a `transformResponse` JavaScript expression such as `json.choices[0].message.content`. Its auth options are bearer, API key, basic, OAuth client credentials, a token script, request signing, and mutual TLS (read: [promptfoo HTTP provider](https://www.promptfoo.dev/docs/providers/http/)).
- NVIDIA garak's REST generator uses a request template and a JSONPath for the reply field (read: [garak source](https://github.com/NVIDIA/garak/blob/main/garak/generators/rest.py)). Microsoft PyRIT's `HTTPTarget` uses a raw request with a `{PROMPT}` placeholder and a key path or regex for the reply (read: [PyRIT HTTP target](https://microsoft.github.io/PyRIT/latest/code/targets/http-target)).
- Confident AI's hosted service posts each test case to the customer's HTTPS endpoint and reads the output from a configured key path (read: [Confident AI connections](https://www.confident-ai.com/docs/llm-evaluation/ai-connections)).

Every eval or red-team tool checked ships this method. No metadata is standard: a model id or agent version comes back only if the agent puts it in the body or a header and the user maps it.

For a hosted Tenor, the extraction expression should be JSONPath or a similar non-executing expression, because running a customer's JavaScript on Tenor's servers is running untrusted code (inference). The eval platform spec already selects values from records by JSONPath.

### OpenAI-compatible endpoint

The agent serves `/v1/chat/completions` or `/v1/responses`. Model servers such as vLLM and Ollama all do. Among agent frameworks it is partial:

- Microsoft Agent Framework for .NET, Docker Agent, and OpenHands generate one (read: [Agent Framework OpenAI endpoints](https://learn.microsoft.com/en-us/agent-framework/integrations/openai-endpoints), [Docker Agent chat server](https://docs.docker.com/ai/docker-agent/features/chat-server/), [OpenHands OpenAI gateway](https://docs.openhands.dev/sdk/guides/agent-server/openai-gateway.md)).
- LangGraph's Agent Server, CrewAI, Mastra, and Pydantic AI expose their own APIs or A2A instead (search summary for LangGraph, Mastra, and Pydantic AI; read: [CrewAI kickoff](https://docs.crewai.com/en/api-reference/kickoff)).

Auth is a bearer key by convention. The `model` field is unreliable: Microsoft's sample puts the underlying model in it, Docker Agent puts the agent's name, and OpenHands puts a profile name, and a response does not say which convention it follows (read: the three pages above). For Tenor this is a preset of the HTTP method, with the template and extraction filled in.

### Agent protocols

| Protocol | What it is | Adoption | Auth | Metadata returned | Use for Tenor |
|---|---|---|---|---|---|
| A2A | Agent-to-agent protocol. Version 1.0.0 released 2026-03-12, 1.0.1 on 2026-05-28; methods `SendMessage`, `GetTask`, and others over JSON-RPC, REST, or gRPC. | 26.8k GitHub stars; `a2a-sdk` 3.46M PyPI downloads a week (read: GitHub API and pypistats.org). Servers ship in Amazon Bedrock AgentCore and LangSmith Agent Server. CrewAI and Strands pin protocol 0.3, so a client has to speak both versions. | The Agent Card declares API key, HTTP auth, OAuth2, OpenID Connect, or mutual TLS. | Agent Card `name`, `version`, and `provider`. No model field. | A preset of the HTTP method, once customers ask for it. |
| MCP | Protocol between an agent and its tools. Current spec version `2026-07-28`; long-running work is in a Tasks extension. | Very high for tools. Exposing a whole agent as one MCP tool is a minority pattern (LangSmith, Mastra), and OpenAI removed `codex mcp-server`. | OAuth 2.1 with Protected Resource Metadata, mostly interactive. | `serverInfo` name and version. No model field. | Not a way to call an agent under test. |
| Agent Client Protocol (Zed) | Editor-to-coding-agent protocol, like LSP for agents. | Gemini CLI, GitHub Copilot CLI, OpenCode, OpenHands, and others implement it; Claude Agent SDK and Codex connect through adapters. | None defined for remote use. | `agentInfo` name and version. | Only stdio is defined, so only a local process can use it. A possible later interface for driving several CLIs from the command adapter (inference). |

Sources: [A2A specification](https://a2a-protocol.org/latest/specification/), [A2A releases](https://github.com/a2aproject/A2A/releases), [AgentCore A2A contract](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-a2a-protocol-contract.html), [LangSmith A2A](https://docs.langchain.com/langsmith/server-a2a), [MCP 2026-07-28 changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [MCP authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), [LangSmith MCP](https://docs.langchain.com/langsmith/server-mcp), [Codex MCP server removal](https://learn.chatgpt.com/docs/mcp-server), [ACP transports](https://agentclientprotocol.com/protocol/transports), [ACP agents](https://agentclientprotocol.com/get-started/agents), [ACP initialization](https://agentclientprotocol.com/protocol/initialization) (all read). The Linux Foundation's claim of "more than 150 organizations" using A2A is a vendor announcement. IBM's Agent Communication Protocol merged into A2A in August 2025 (search summary), and its repository is archived (read: GitHub metadata).

A remote transport for the Agent Client Protocol exists only as a proposal document, which defines no auth (read: [ACP remote transport RFD](https://agentclientprotocol.com/rfds/streamable-http-websocket-transport)).

### Agents that answer later

- **Polling a job id** is the common convention: A2A's `GetTask`, MCP's `tasks/get`, OpenAI's background mode (`GET /v1/responses/{id}`), and CrewAI's `GET /status/{kickoff_id}` (read: [A2A specification](https://a2a-protocol.org/latest/specification/), [OpenAI background mode](https://developers.openai.com/api/docs/guides/background), [CrewAI kickoff](https://docs.crewai.com/en/api-reference/kickoff)).
- **Webhooks** need the caller to expose a public HTTPS URL that verifies a signature. OpenAI follows Standard Webhooks with HMAC signatures and retries for up to 72 hours (read: [OpenAI webhooks](https://developers.openai.com/api/docs/guides/webhooks)). A2A agents SHOULD refuse webhook URLs in private IP ranges and localhost (read: [A2A specification](https://a2a-protocol.org/latest/specification/)).
- **A callback to the eval tool's API** is Confident AI's async mode: the customer's endpoint returns 2xx at once, and the customer's code later posts the output to Confident AI with its API key (read: [Confident AI async responses](https://www.confident-ai.com/docs/llm-evaluation/ai-connections/async-responses)).

A local or self-hosted Tenor cannot receive a webhook from outside without a tunnel, so polling and the callback are the only mechanisms that work in all three deployments (inference).

### The customer pushes the response

The customer writes a function that takes a scenario and returns the agent's response, and runs the eval tool's SDK loop or CLI, usually in CI. Langfuse's `run_experiment`, LangSmith's `evaluate`, and Braintrust's `Eval` all work this way (read: [Langfuse experiments via SDK](https://langfuse.com/docs/evaluation/experiments/experiments-via-sdk), [LangSmith evaluate](https://docs.langchain.com/langsmith/evaluate-llm-application.md)). Auth is the tool's API key. The metadata is whatever the customer reports, which the tool cannot check. It works anywhere the customer's code has outbound HTTPS.

### Reaching an agent inside a private network

| Approach | What the customer does | Documented example |
|---|---|---|
| Public endpoint with auth and an IP allowlist | Publishes the endpoint with a public certificate and admits the service's egress IPs. | Confident AI publishes fixed egress IPs (read: [Confident AI network requirements](https://www.confident-ai.com/docs/network-requirements)); so does LangSmith (read: [LangSmith IP allowlist](https://docs.langchain.com/langsmith/cloud-ip-allowlist)). |
| Reverse tunnel | Runs a daemon that dials out, such as ngrok or Cloudflare's `cloudflared`, and protects the public name with a service token. | Hightouch has the customer hold an `ssh -R` tunnel to a server Hightouch runs (read: [Hightouch tunnels](https://docs.hightouch.com/security/tunnel)). |
| Cloud private connectivity | Creates an AWS PrivateLink endpoint service (or the GCP or Azure equivalent) and accepts the vendor's connection. | Fivetran, on its Business Critical plan (read: [Fivetran PrivateLink](https://fivetran.com/docs/connectors/databases/connection-options/aws-private-link)). |
| Outbound worker or relay | Runs a process inside the network that opens an outbound connection, receives work over it, calls the agent, and returns the result. | GitHub Actions self-hosted runners need "Only an outbound connection" (read: [GitHub runner communication](https://docs.github.com/en/enterprise-server@3.13/actions/concepts/runners/communicating-with-self-hosted-runners)); Buildkite agents and Temporal workers do the same. The Confident Agent does it for eval targets (read: [Confident Agent](https://www.confident-ai.com/docs/llm-evaluation/ai-connections/confident-agent)). |

### Summary of the methods for custom agents

| Method | Adoption now | Auth | Model and version returned | Hosted service can reach an agent in a private network |
|---|---|---|---|---|
| HTTP endpoint with a mapping | Every eval tool checked ships it. | Whatever the endpoint uses. | Only what the user maps from the body or headers. | Only through an allowlist, tunnel, PrivateLink, or worker. |
| OpenAI-compatible endpoint | Universal for model servers, partial for agent frameworks. | Bearer key. | `model`, filled three different ways. No agent version. | Same as HTTP. |
| A2A | Servers in major frameworks and AgentCore; split between protocol 0.3 and 1.0. | Declared in the Agent Card. | Agent name and version. No model. | Same as HTTP. |
| MCP | Minority pattern for whole agents. | OAuth 2.1. | Server name and version. No model. | Same as HTTP. |
| Agent Client Protocol | Many coding agents, stdio only. | Not defined remotely. | Agent name and version. | No. |
| Customer pushes | Standard in hosted eval tools. | The tool's API key. | Whatever the customer declares. | Yes, outbound only. |
| Outbound worker | Standard for CI and workflow services. | A worker token. | Whatever the worker reports. | Yes, outbound only. |

## 4. How eval products connect to a customer's agent

The three patterns:

- **P1. The product's servers call the agent,** such as an endpoint configured in the web UI.
- **P2. The customer's code runs the agent** through the product's SDK or CLI and uploads the results.
- **P3. The product grades traces** the customer sends.

| Product | P1 | P2 | P3 | Agent inside a private network | Self-hosted option |
|---|---|---|---|---|---|
| promptfoo | The hosted service never calls the target: "Your target model is always evaluated locally." In Enterprise, the web UI saves a target and generates a CLI command the customer runs. A promptfoo server the customer runs (local or container) calls the target when its own UI asks. | Yes: `promptfoo eval`, then `promptfoo share`. | Not found. | "Your machine must have access to the target." Enterprise On-Prem has "a dedicated runner component" inside the network, not documented further. | MIT single container with SQLite, "not recommended for production". Enterprise On-Prem components not documented. |
| Braintrust | Remote evals: the customer runs `Eval()` with `--dev` as a server on port 8300, and the Braintrust playground triggers it. The dev server's CORS and private-network headers indicate the user's browser makes the call (inference from source). Sandboxes run pushed code in AWS Lambda or Modal. Custom AI providers must be OpenAI-compatible; Braintrust's proxy calls them. | Yes: `Eval()`, `bt eval`. | Yes: online scoring. | Remote evals are the documented answer for "services inside your VPN"; custom providers need Braintrust's egress IPs allowlisted. | Customer runs the data plane only (API, Postgres, Redis, object storage, Brainstore); the control plane stays SaaS. Enterprise. |
| LangSmith | A LangSmith backend calls custom OpenAI-compatible model endpoints from the Playground, experiments, and online evaluators. Studio runs a dataset against an Agent Server. | Yes: `evaluate()`. | Yes: online evaluations. | Tunnels (beta, Cloud only): a connector inside the network "opens an outbound connection to LangSmith". Otherwise self-host. | Full stack on Kubernetes. Enterprise add-on. |
| Langfuse | The Langfuse server sends a signed webhook to the customer's service, which fetches the dataset, runs the agent, and uploads results. UI prompt experiments call OpenAI-compatible LLM connections. | Yes: SDK experiments. | Yes: LLM-as-a-judge on live traces, run by the worker. | Cloud blocks private addresses and that "cannot be relaxed". Self-hosters allowlist internal hosts with environment variables. | Full stack (web, worker, Postgres, ClickHouse, Redis, S3). MIT core; `ee/` features need a license key. |
| DeepEval and Confident AI | Confident AI's evaluation server posts to any HTTPS or WebSocket endpoint configured as an "AI Connection", with a template and key paths, plus an async callback mode. | Yes: `evaluate()`, `deepeval test run`, uploaded when logged in. | Yes: server-side online evals. | The Confident Agent: an outbound WebSocket relay on port 443 that forwards eval requests to internal endpoints, or calls a handler function the customer writes. | Enterprise only: Terraform plus a Helm chart (backend, frontend, eval workers, OpenTelemetry collector, ClickHouse, Redis, Postgres). DeepEval itself is Apache-2.0. |
| Arize Phoenix | Server-side Playground experiments, but only against OpenAI-compatible (or Anthropic, Gemini, Bedrock) model APIs. | Yes: `run_experiment` with a task function. | Receives traces, but grading runs in the customer's code; server evals on incoming traces are "in the future". | Self-host inside the network. Its docs warn that custom base URLs are a server-side request forgery path and recommend blocking private ranges. | Elastic License 2.0, free, no feature limits: Docker, Kubernetes, Helm, CloudFormation. |
| OpenAI Evals | Shut down 2026-11-30. Eval runs sampled OpenAI models, and could call the customer's MCP tool servers. A Chat Completions-compatible custom endpoint option existed (search summary). | Upload of outputs as `jsonl`; OpenAI now points to Promptfoo, run locally. | Stored completions and trace grading, both shut down. | Secure MCP Tunnel, for MCP servers only. | None. |
| Anthropic Console evaluation tool | Ran only Claude with a prompt. Retired with the legacy Workbench on 2026-08-17; the docs now describe evals written in code. | No hosted path. | None. Managed Agents "Outcomes" grade only Anthropic-hosted sessions. | MCP tunnels, for MCP servers only. | None for evals. |

Sources for the table (all read): [promptfoo data handling](https://www.promptfoo.dev/docs/red-team/troubleshooting/data-handling/), [promptfoo Enterprise red teams](https://www.promptfoo.dev/docs/enterprise/red-teams/), [promptfoo connecting to targets](https://www.promptfoo.dev/docs/red-team/troubleshooting/connecting-to-targets/), [promptfoo Enterprise](https://www.promptfoo.dev/docs/enterprise/), [promptfoo self-hosting](https://www.promptfoo.dev/docs/usage/self-hosting/), [Braintrust remote evals](https://docs.braintrust.dev/evaluate/remote-evals.md), [Braintrust custom providers](https://docs.braintrust.dev/integrations/ai-providers/custom.md), [Braintrust self-hosting architecture](https://docs.braintrust.dev/admin/self-hosting/architecture.md), Braintrust Python SDK source `devserver/cors.py`, [LangSmith custom endpoint](https://docs.langchain.com/langsmith/custom-endpoint.md), [LangSmith tunnels](https://docs.langchain.com/langsmith/tunnels.md), [LangSmith self-hosted](https://docs.langchain.com/langsmith/self-hosted.md), [Langfuse remote run](https://langfuse.com/docs/evaluation/dataset-runs/remote-run), [Langfuse LLM connections](https://langfuse.com/docs/administration/llm-connection), [Langfuse self-hosting](https://langfuse.com/self-hosting), [Confident AI connections](https://www.confident-ai.com/docs/llm-evaluation/ai-connections), [Confident Agent](https://www.confident-ai.com/docs/llm-evaluation/ai-connections/confident-agent), [Confident AI self-hosting](https://www.confident-ai.com/docs/self-hosting.md), [DeepEval end-to-end evals](https://deepeval.com/docs/evaluation-end-to-end-single-turn), [Phoenix experiments](https://arize.com/docs/phoenix/datasets-and-experiments/how-to-experiments/running-experiments), [Phoenix network security](https://arize.com/docs/phoenix/self-hosting/security/network-security), [Phoenix license](https://arize.com/docs/phoenix/self-hosting/license), [OpenAI eval run reference](https://developers.openai.com/api/reference/resources/evals/subresources/runs/methods/create/), [OpenAI secure MCP tunnels](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels), [Anthropic release notes](https://platform.claude.com/docs/en/release-notes/overview), [Anthropic Managed Agents outcomes](https://platform.claude.com/docs/en/managed-agents/define-outcomes).

I confirmed OpenAI's shutdown myself: the deprecations page lists "Evals API and dashboard, Datasets, prompt optimizer, and graders for eval workflows" with a notice date of 2026-06-03, a shutdown date of 2026-11-30, and Promptfoo as the replacement (run: `curl` of [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)). OpenAI announced on 2026-03-09 that it would acquire Promptfoo (vendor announcement: [OpenAI to acquire Promptfoo](https://openai.com/index/openai-to-acquire-promptfoo/)), and promptfoo's README says it "remains open source and MIT licensed" (read: [promptfoo repository](https://github.com/promptfoo/promptfoo)).

### Where secrets live in these products

- Braintrust stores project-level provider keys encrypted in the data plane and organization-level ones in the control plane (read: [Braintrust architecture](https://docs.braintrust.dev/admin/self-hosting/architecture.md)).
- Self-hosted Langfuse encrypts stored provider credentials with an `ENCRYPTION_KEY` the operator sets (read: [Langfuse encryption](https://langfuse.com/self-hosting/configuration/encryption.md)).
- Phoenix offers browser local storage, database secrets encrypted with a key derived from `PHOENIX_SECRET`, or server environment variables (read: [Phoenix secrets](https://arize.com/docs/phoenix/settings/secrets)).
- Confident AI can fetch endpoint credentials from Azure Key Vault at run time "instead of storing them directly on the platform" (read: [Confident AI authorization](https://www.confident-ai.com/docs/llm-evaluation/ai-connections/authorization)).
- promptfoo keeps keys in local environment variables, and warns that credentials pasted into its cloud forms are sent to the cloud (read: [promptfoo data handling](https://www.promptfoo.dev/docs/red-team/troubleshooting/data-handling/)).

### Where the products have converged

- **P2 is the one pattern every product supports** for a customer's own agent. Both model vendors dropped their hosted eval tools in 2026 and now point to evals in code.
- **When a run starts in a hosted web UI, execution usually goes back to the customer's side.** promptfoo generates a CLI command, Braintrust's browser calls the customer's dev server, and Langfuse sends a webhook to the customer's service, which runs the SDK loop.
- **A hosted server calls an agent directly mainly when the agent looks like an OpenAI-compatible model.** Confident AI is the exception, with general HTTP endpoints and an outbound relay for private ones.
- **For private networks there are two answers:** a self-hosted install inside the network, or an outbound-only relay the customer runs (Confident Agent, LangSmith tunnels, and the OpenAI and Anthropic MCP tunnels).
- **Server-side calls to user-configured URLs are a server-side request forgery risk.** Langfuse Cloud blocks private ranges outright, Braintrust validates each target, and Phoenix's docs tell operators to block private ranges.

## 5. What fits from the eval platform spec

Shane's eval platform spec ([Eval Platform: specification](https://github.com/shane-kercheval/eval-platform/blob/be8a1e4/docs/SPEC.md): `docs/SPEC.md` in his `eval-platform` repository, which is private, at commit `be8a1e4` on branch `spec/initial`) designs agent connection in three parts. I read sections 1, 3, 5.2, 5.3, and 5.7 (run: `git show` of the file, line ranges 1-51, 115-146, 447-568, and 918-928). Tenor's record is much smaller than the platform's: a scenario's input, one response, and what produced the response. Nothing in Tenor has to happen during a run, such as a persona's reply or a probe after the agent stops.

### A runner that lives where the agent is and calls the backend, never the reverse

The spec splits the platform into a shared backend and a runner that "lives wherever the agent has to be", which "always calls the shared half, never the reverse, so it works from any laptop or server without opening a port" (section 3).

**Fits Tenor.** It is the outbound-worker pattern that GitHub Actions, the Confident Agent, and LangSmith's tunnel connector use. Of the approaches in section 3, only it and the customer's own push work for a hosted Tenor without the customer exposing anything to inbound traffic. It is also the only place a coding-agent CLI with a user's login can run in the hosted and self-hosted deployments.

**More than Tenor needs.** Leases and their renewal, recovery processes, held environments, phases, cleanup reconciliation, and limits enforced mid-turn (sections 5.2 and 4). Tenor's runner fetches scenarios and variants, produces one response for each pair, and posts each result. A failed attempt is retried or recorded as failed. In the local deployment the runner and the rest of Tenor are one process.

### Adapters as separate programs

In the spec, an adapter is a program the runner launches, speaking one JSON object per line over standard input and output, with an eight-operation lifecycle (`start`, `setup`, `run_agent`, `resume`, `interrupt`, `run_probe`, `teardown`, `stop`), a `describe` launch, capability declarations, control lines, and file rules (section 5.2). The runner launches it with only `PATH` and `LANG` in its environment, so it inherits no credential, and an adapter "never receives a backend credential". The spec rejected in-process adapters because "two paths make one privileged".

**Fits Tenor:**

- A program in any language that the runner launches works for kind B, the CLIs, and custom agents that need code. promptfoo's exec and Python providers and Confident AI's handler mode are the same idea.
- The rule that an adapter receives only the environment variables its configuration names, and never Tenor's own token, carries over unchanged.
- Adapters registered on the runner by name, so the backend only names one and never sends a command, carries over too. The CLI research reaches the same conclusion: "Have Tenor give the worker a scenario and an instruction bundle, not an arbitrary shell command."

**More than Tenor needs:**

- Tenor needs one operation: input and variant settings in, response and provenance out. A program that reads one JSON object on standard input and writes one on standard output is enough.
- Capability declarations with complete and partial evidence fields, `producer_seq` numbering, payload files, the redaction control line, `capture_overflow`, the terminal path, and conformance runs all exist because the platform grades events and environments. Tenor grades one text.
- The argument against in-process adapters is weaker for Tenor, because Tenor's built-in methods are configuration (a model id, a URL and a mapping), not code a customer writes. What matters is that every method returns the same result object (inference).

The platform's minimal adapter, `start`, `run_agent`, and `stop`, is close to what Tenor needs. Making Tenor's command contract a subset of it would let one adapter serve both tools, at the cost of tracking a protocol that is not built yet and is still changing. I would start with Tenor's own one-shot contract, use the spec's names for its fields (`input`, `reasoning_effort`, agent version), and write a wrapper later if the platform ships (inference; a decision for Shane).

### An ingest endpoint for sessions that ran elsewhere

The spec's ingest endpoint opens a session with a producer declaration and version metadata, takes events idempotently by sequence number, and seals the session (section 5.7). The spec rejected a "runnerless use case in which a caller's system only pushes events" for driven runs, because "something must claim the run and start the agent" (section 3).

**Fits Tenor, much smaller.** Tenor needs one write per response: the scenario's id and version, the variant, the response text, and provenance, with an idempotency key so a retried push does not store two responses. Two ideas carry over:

- The producer declaration becomes a source on each provenance field: whether Tenor observed it in a provider's response, the adapter or endpoint reported it, or the person or pusher declared it. Section 3 found no agent protocol that reliably returns a model id, so most model ids for kinds B and C will be reported or declared, and a comparison should be able to show that.
- The same write serves both the runner and the customer's own code, so there is one path into storage.

**Where Tenor can differ from the spec.** For Tenor, the push without a claim is enough for driven runs too, because nothing has to happen during the run. The customer's code is the driver. The cost is that Tenor cannot check that a pushed response came from the variant it claims, which the provenance sources make visible.

**More than Tenor needs.** Sessions, event streams, sealing, the one-hour auto-seal, file upload by content hash, and backfill.

## Recommendation

### Terms used in this section

- **Local:** Tenor on one person's laptop, one process.
- **Hosted:** Tenor runs the service for many customers.
- **Self-hosted:** a company runs the same service on its own infrastructure.
- **Runner:** the part of Tenor that produces responses. It reads scenarios and variants, calls the agent through one of the first three methods below, and writes each result. Locally it is part of the Tenor process. In the other deployments it is a command (`tenor run`, say) that runs on a machine the customer controls and only calls outward.

### Four connection methods

| Method | What it does | Covers | What the customer does |
|---|---|---|---|
| 1. Model call (built in) | Calls Anthropic, OpenAI, or Google through each provider's own SDK with a system prompt and the scenario's input. Records the served model id, request id, effort sent, and usage. Tenor's judges use the same code. | Kind A. Kind B as "skill text in the system prompt". | Supplies a provider key. |
| 2. Command adapter | Runs a program named in the runner's configuration. Writes one JSON object to its standard input (the scenario's input and the variant's settings) and reads one JSON object from its standard output (the response and the provenance it can report). | Kind B through a provider's skills API or managed agent; the coding-agent CLIs; any custom agent whose call needs code. | Installs or writes the program, and configures it on the runner. Tenor ships example adapters for the CLIs and for Anthropic's skills API. |
| 3. HTTP endpoint | Sends a request built from a template, with auth from a named secret, and extracts the response, and optionally the model and agent version, with JSONPath. Presets fill the template for OpenAI-compatible endpoints, and later for A2A. | Kind C with an HTTP API. | Writes the template and the extraction paths, or picks a preset. |
| 4. Push | Accepts a response produced elsewhere, keyed by scenario version and variant, with declared provenance and an idempotency key. Locally it is a file import or a command; in the other deployments it is an HTTP endpoint and a client library. A read endpoint lists the scenarios to run. | Anything, including agents Tenor cannot reach and agents that answer later. The runner writes through it. | Writes the loop that calls the agent and pushes each response, usually in CI. |

Leave out of the first versions: A2A as its own client (it is a preset of method 3 once a customer needs it), MCP (not a way to call an agent under test), the Agent Client Protocol (local only, and a matter for the CLI adapters), and webhooks (a local or self-hosted Tenor cannot receive them). An agent that answers later is handled by a command adapter that polls, or by the customer's code pushing when the agent finishes.

### Which process calls the agent in each deployment

| Method | Local | Hosted | Self-hosted |
|---|---|---|---|
| 1. Model call | The Tenor process. | The runner by default. Tenor's servers only if the customer stores a key there so the web UI can start runs. | The Tenor service, inside the company's network, or the runner. |
| 2. Command adapter | The Tenor process. | The runner only. A multi-tenant service must not run customers' programs. | The runner only. For a CLI, on a machine that holds the login. |
| 3. HTTP endpoint | The Tenor process. | Tenor's servers for a public endpoint, with private address ranges blocked. The runner for a private one. | The Tenor service, with an allowlist for internal hosts as Langfuse's self-hosted settings do. |
| 4. Push | The customer's code writes files or calls a command. | The customer's code posts to Tenor. | The customer's code posts to the company's Tenor. |

### Where the secrets live

| Secret | Local | Hosted | Self-hosted |
|---|---|---|---|
| Provider key for Tenor's judges | An environment variable on the laptop. | On Tenor's servers: Tenor's own key, or the customer's key stored encrypted for that tenant. | The company's secret store, given to the service as environment variables. |
| Provider key for a model under test (method 1) | The same environment variable. | On the runner's machine by default. On Tenor's servers only if the customer chooses server-side runs. | The company's secret store, or the runner's machine. |
| Credentials a command adapter uses: CLI logins, skills API keys, agent tokens | The person's home folder and environment. | Only on the runner's machine. Tenor never receives them. | Only on the runner's machine. |
| Endpoint token for method 3 | An environment variable the configuration names. | On the runner's machine, or stored encrypted on Tenor's servers when Tenor's servers call a public endpoint. | The company's secret store. |
| Tenor's own token, used to push or run a runner | None. | In the runner's or CI job's environment, scoped to one project. Never passed to an adapter. | The same, against the company's Tenor. |

**A caveat on storing a customer's provider key in hosted Tenor.** Braintrust, LangSmith, Langfuse, and Phoenix all store customers' provider keys (read: the sources in section 4). The CLI research read OpenAI's Services Agreement section 3.3(g), which prohibits customers to "buy, sell, or transfer API keys from, to, or with a third party", and recommends not accepting customers' OpenAI or Google keys in a hosted service without confirming the terms allow it (read: [Running coding agents from Tenor](coding-agent-clis.md)). I did not read the agreement myself. Running model calls on the customer's runner avoids the question.

### What the design has to fix now so the hosted and self-hosted versions need no rewrite

- **One result object for every method:** the response text and each provenance field (agent, agent version, model id, effort, instruction version, usage) with its source, observed, reported, or declared.
- **The runner reads scenarios and writes results through one interface** with two implementations: local files, and the push endpoint.
- **Configurations name secrets and never hold them,** so a variant or endpoint file can be committed and shared.
- **Adapters are configured on the machine that runs them,** and the service only names them.

### Tradeoffs

- **Model call.** Provenance is observed from the provider's response, so it is the most trustworthy record. The cost is three provider adapters to maintain. In the hosted deployment, server-side calls need keys on Tenor's servers.
- **Command adapter.** It covers every agent that runs on a machine, including the CLIs. It runs only where a runner runs, and its provenance is what the program reports.
- **HTTP endpoint.** The customer writes no code, and in the hosted deployment Tenor's servers can call a public endpoint, so a person can start runs from the web UI. A private endpoint needs a runner or a tunnel, the model id comes back only if mapped, and server-side calls need protection against requests to internal addresses.
- **Push.** It works everywhere and is the least for Tenor to build, which is why every product converged on it. Tenor cannot re-run the agent, the provenance is declared, and each push has to name the scenario version so that later edits to a scenario do not mix old and new responses.

A build order that follows from this (inference): locally, methods 1 and 2 and a file import for method 4 first, then method 3 when the first custom agent appears. For the hosted service, the push endpoint and `tenor run` against it first, then server-side methods 1 and 3, then a long-running runner that polls for work so a person can start a private-network run from the web UI.

### Decisions for Shane

1. **Native SDKs or litellm** for the model call and the judges. I recommend native SDKs, against the brief's leaning.
2. **Whether hosted Tenor stores customers' provider keys,** uses Tenor's own keys and bills for them, or runs all model calls under test on customer runners. The judges' keys are a separate choice.
3. **Whether Tenor's command contract is a subset of the eval platform's adapter protocol,** or Tenor's own one-shot contract with a wrapper later. I recommend the second.

### What I am least sure of

**I am least sure that the HTTP mapping and the push cover most customers' custom agents.** I found no data on what customer-built agents expose: A2A adoption numbers mix CI installs and dependencies, the "150 organizations" figure is a press release, and the prior art shows what products offer, not what customers use.

Other points with weak evidence:

- **litellm issue #44598,** that Claude ignores the schema when effort is set, rests on one reporter. I could not make a live call because no provider key is set here. The rest of the litellm case (silent effort changes, the lost model id on bridged Responses models, the deprecated parameter) comes from the source and does not depend on it.
- **Fidelity of skill APIs to the CLIs** is inferred from the docs; nobody has measured whether a writing skill behaves the same through an API and through a CLI.
- **Braintrust's remote evals** are called by the browser according to the dev server's CORS headers, not according to Braintrust's docs.
- **These products changed often in 2026,** including OpenAI's and Anthropic's eval shutdowns and two acquisitions (Promptfoo by OpenAI, Langfuse by ClickHouse, the latter a search summary), so the prior-art table is a snapshot of 2026-12-06.
