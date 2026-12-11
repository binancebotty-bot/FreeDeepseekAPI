# Graph Report - FreeDeepseekAPI  (2026-12-11)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1412 nodes · 2881 edges · 69 communities (67 shown, 2 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 228 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `badb404d`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 49
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 68

## God Nodes (most connected - your core abstractions)
1. `server` - 79 edges
2. `paintDetail()` - 33 edges
3. `t()` - 31 edges
4. `handleAgentsRequest()` - 20 edges
5. `pick()` - 19 edges
6. `main()` - 18 edges
7. `SetupError` - 18 edges
8. `handleAdminRequest()` - 17 edges
9. `ensureChrome()` - 16 edges
10. `saveUiLang()` - 16 edges

## Surprising Connections (you probably didn't know these)
- `GET /admin/agents` --references--> `unreadable()`  [INFERRED]
  public/dashboard/API.md → scripts/setup-agents.js
- `Agents` --references--> `handleAgentsRequest()`  [INFERRED]
  public/dashboard/API.md → server.js
- `GET /admin/requests (new)` --references--> `status()`  [INFERRED]
  public/dashboard/API.md → lib/updater.js
- `GET /admin/usage (new)` --references--> `series()`  [INFERRED]
  public/dashboard/API.md → scripts/render-stars-chart.js
- `Icons` --references--> `reload()`  [INFERRED]
  public/dashboard/MEDIA.md → public/dashboard/accounts.js

## Import Cycles
- None detected.

## Communities (69 total, 2 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.03
Nodes (81): RFC-7233, ACCOUNT_LOCK_WAIT_MS, accountLocks, accounts, acquireAccountChatLock(), ADMIN_ACCOUNT_ACTIONS, ADMIN_COLLECTION_ACTIONS, AGENT_ERROR_STATUS (+73 more)

### Community 1 - "Community 1"
Cohesion: 0.07
Nodes (78): actions(), apply(), applyBlock(), backupNames(), backupRow(), bigPath(), cfgSection(), codeSkeleton() (+70 more)

### Community 2 - "Community 2"
Cohesion: 0.07
Nodes (78): actions(), addFiles(), allConversations(), answerParts(), assistantTurn(), buildMessages(), chatAccountLabel(), commitEdit() (+70 more)

### Community 3 - "Community 3"
Cohesion: 0.08
Nodes (43): brewInstall(), CDP, checkedRows(), {
    CHROME_DOWNLOAD_URL,
    locateChrome,
    findBrew,
    brewInstallCommand,
}, chromeInstallHelp(), ChromeMissingError, devtoolsReady(), displayPath() (+35 more)

### Community 4 - "Community 4"
Cohesion: 0.06
Nodes (47): applyResponsePatchOperations(), buildRecoveryHistoryPrefix(), canonicalizeModelId(), classifyRecoveryFailure(), createSession(), dashboardEntry(), emptyResponseNudge(), getOrCreateAgentSession() (+39 more)

### Community 5 - "Community 5"
Cohesion: 0.06
Nodes (36): askDeepSeek(), BASE_HEADERS, CONFIG, fs, main(), os, path, readStdin() (+28 more)

### Community 6 - "Community 6"
Cohesion: 0.06
Nodes (38): anthropicBase(), applyPlan(), claudeSettings(), containerOf(), crypto, escapeRe(), FILE_TABLE, FORMAT_EXT (+30 more)

### Community 7 - "Community 7"
Cohesion: 0.08
Nodes (22): Backups and restore, Dashboard: Agents page, Images in coding agents, One-click agent setup, What OpenCode setup changes globally, Auth, Pool (2–3 accounts), Models (+14 more)

### Community 8 - "Community 8"
Cohesion: 0.11
Nodes (33): accountSlug(), adminArchiveAccount(), adminError(), AdminHttpError, adminImportAccount(), adminJson(), adminPatchAccount(), adminReloadAccounts() (+25 more)

### Community 9 - "Community 9"
Cohesion: 0.14
Nodes (28): action(), actions(), buildRow(), confirmRemove(), emptyPool(), fact(), inspectAuth(), inspectorParts() (+20 more)

### Community 10 - "Community 10"
Cohesion: 0.08
Nodes (12): ApiError, append(), clock(), close(), mergeRequests(), ms(), pollRequests(), run() (+4 more)

### Community 11 - "Community 11"
Cohesion: 0.08
Nodes (22): A, applyCtx(), assert, crypto, ctxFor(), doApply(), fs, HERMES_BLOCK (+14 more)

### Community 12 - "Community 12"
Cohesion: 0.16
Nodes (27): authStatus(), confirmRemove(), fs, { importFromFile, chooseImportPath, DEFAULT_OUT }, loadAuth(), main(), menu(), panel() (+19 more)

### Community 13 - "Community 13"
Cohesion: 0.07
Nodes (27): bin, free-deepseek-api, free-deepseek-client, description, engines, node, keywords, license (+19 more)

### Community 14 - "Community 14"
Cohesion: 0.07
Nodes (26): Check that it works, Coding agents, Contents, Diagnostics / doctor, Documentation, Endpoints, Environment, Errors (+18 more)

### Community 15 - "Community 15"
Cohesion: 0.07
Nodes (26): Diagnostics / doctor, Endpoints, Linux / Chromium, Open WebUI, Rootless Podman, Session reuse, VPS / headless, Windows (+18 more)

### Community 16 - "Community 16"
Cohesion: 0.07
Nodes (26): Diagnostics / doctor, Endpoints, Linux / Chromium, Open WebUI, Rootless Podman, Star, VPS / 无界面, Windows (+18 more)

### Community 17 - "Community 17"
Cohesion: 0.09
Nodes (18): ACCOUNT_VIEW_KEYS, acct(), adminFixture(), assert, chat(), fs, HISTORY_MESSAGES, http (+10 more)

### Community 18 - "Community 18"
Cohesion: 0.19
Nodes (24): askText(), cellWidth(), centered(), cycleLang(), disableInteractive(), enableInteractive(), { execFileSync }, GLYPH (+16 more)

### Community 19 - "Community 19"
Cohesion: 0.18
Nodes (23): apply(), applyAll(), checkUpdate(), get(), installUpdate(), loadHealth(), loadUpdate(), manualSteps() (+15 more)

### Community 20 - "Community 20"
Cohesion: 0.12
Nodes (19): CHANNELS, createUpdater(), check(), install(), requireChannel(), status(), { execFile }, fs (+11 more)

### Community 21 - "Community 21"
Cohesion: 0.16
Nodes (24): absorbJsonToolPayload(), buildToolCall(), canonicalizeToolMarkupTag(), coerceToolCallObject(), collectAgentToolCalls(), collectJsonToolCalls(), decodeDsmlParameterValue(), decodeDsmlValue() (+16 more)

### Community 22 - "Community 22"
Cohesion: 0.09
Nodes (22): action, default_icon, default_popup, default_title, background, service_worker, content_scripts, 128 (+14 more)

### Community 23 - "Community 23"
Cohesion: 0.15
Nodes (19): choose(), closeChatsSheet(), get(), mark(), openAccountMenu(), openAddAccount(), openChatsSheet(), openChatsSheetIfNeeded() (+11 more)

### Community 24 - "Community 24"
Cohesion: 0.22
Nodes (22): applyPlans(), atomicWrite(), backupSalt(), backupsRoot(), createdFromId(), displayPath(), legacyReason(), listBackups() (+14 more)

### Community 25 - "Community 25"
Cohesion: 0.17
Nodes (19): argValue(), chooseImportPath(), cookieArrayToHeader(), fs, hasArg(), importCandidates(), importFromFile(), main() (+11 more)

### Community 26 - "Community 26"
Cohesion: 0.11
Nodes (19): Agents, Chat: existing routes, no change, Common rules, Dashboard API contract, DELETE /admin/accounts/:id (new), Gates (in this order), GET /admin/accounts, GET /admin/agents (+11 more)

### Community 27 - "Community 27"
Cohesion: 0.19
Nodes (19): argSpan(), forEachLine(), isSecretKey(), jsonSecretSpans(), keyOnLine(), listSpans(), maskSecrets(), maskValue() (+11 more)

### Community 28 - "Community 28"
Cohesion: 0.16
Nodes (19): accountCanServe(), accountHasCredentials(), accountStatus(), adminAccountStatus(), adminAccountView(), adminPoolSummary(), applyAccountsList(), buildAccountsList() (+11 more)

### Community 29 - "Community 29"
Cohesion: 0.33
Nodes (18): accountRateLimitError(), askDeepSeekStream(), clipText(), countAccountFailure(), createDeepSeekPowHeader(), createUpstreamHttpError(), deepSeekJsonMessage(), dsFetch() (+10 more)

### Community 30 - "Community 30"
Cohesion: 0.28
Nodes (15): accountLink(), apiHref(), load(), metricText(), metricValue(), modeToggle(), mount(), nameForId() (+7 more)

### Community 31 - "Community 31"
Cohesion: 0.31
Nodes (13): changed(), errRowEl(), matches(), mount(), onKey(), openInspector(), render(), renderHero() (+5 more)

### Community 32 - "Community 32"
Cohesion: 0.19
Nodes (16): assertPublicImageUrl(), clientInputError(), downloadPinnedImage(), extractImageInputs(), fetchPublicImage(), imageExtension(), imageUrlFromPart(), isPrivateNetworkAddress() (+8 more)

### Community 33 - "Community 33"
Cohesion: 0.21
Nodes (12): GET /admin/usage (new), dayKey(), fail(), fs, githubJson(), main(), OUT_SVG, path (+4 more)

### Community 34 - "Community 34"
Cohesion: 0.28
Nodes (13): drawLanes(), errorTable(), hero(), laneTable(), mount(), playHero(), readout(), render() (+5 more)

### Community 35 - "Community 35"
Cohesion: 0.17
Nodes (15): adaptHarnessWebAccess(), adaptOpenCodeSystemPrompt(), adaptUpstreamMessageContent(), compactToolSchema(), continuationMessages(), fingerprintPrompt(), formatMessages(), formatToolDefinitions() (+7 more)

### Community 36 - "Community 36"
Cohesion: 0.15
Nodes (9): assert, { createUpdater, CHANNELS, RESTART_EXIT_CODE }, fakeGit(), fs, os, path, ROOT, { spawnSync } (+1 more)

### Community 37 - "Community 37"
Cohesion: 0.21
Nodes (14): addUsage(), addUsageToMinute(), AdminQueryError, adminRequestsList(), adminRequestView(), adminUsageSummary(), apiForPath(), clearRequestStats() (+6 more)

### Community 38 - "Community 38"
Cohesion: 0.14
Nodes (9): assert, collectIconPaths(), fs, os, path, ROOT, { spawnSync }, test (+1 more)

### Community 39 - "Community 39"
Cohesion: 0.15
Nodes (12): Admin API, Agents API, Completions, Concurrency and account pool, Endpoints, Env, Errors, HTTP API (+4 more)

### Community 40 - "Community 40"
Cohesion: 0.27
Nodes (13): agentNotFound(), cursorTexts(), detectTool(), diskMeta(), filesFor(), inspectTarget(), isKnownModel(), normalizeModel() (+5 more)

### Community 41 - "Community 41"
Cohesion: 0.21
Nodes (13): argValue(), backupStamp(), cliSentences(), defaultBaseUrl(), die(), ensureDir(), fileReader(), hasArg() (+5 more)

### Community 42 - "Community 42"
Cohesion: 0.29
Nodes (9): buildAuthJson(), cookieCount(), els, inExtension(), loadAuth(), render(), send(), setValue() (+1 more)

### Community 43 - "Community 43"
Cohesion: 0.17
Nodes (12): attachment, name, reasoning, tool_call, models, name, npm, options (+4 more)

### Community 44 - "Community 44"
Cohesion: 0.33
Nodes (9): collectAndStore(), collectPageStoresFn(), fieldFromStores(), normalizeToken(), parseMaybeJson(), readCookies(), readPageStores(), TOKEN_KEYS (+1 more)

### Community 45 - "Community 45"
Cohesion: 0.35
Nodes (10): blocks(), codeBlock(), findClose(), inline(), isBlockStart(), linkEl(), list(), render() (+2 more)

### Community 46 - "Community 46"
Cohesion: 0.18
Nodes (7): assert, chrome, path, ROOT, { spawnSync }, test, tui

### Community 47 - "Community 47"
Cohesion: 0.20
Nodes (9): attachment, permission, webfetch, websearch, provider, $schema, tools, webfetch (+1 more)

### Community 48 - "Community 48"
Cohesion: 0.20
Nodes (4): assert, http, request(), test

### Community 49 - "Community 49"
Cohesion: 0.22
Nodes (7): AI Is Welcome Here, AI Usage Policy, There Are Humans Here, Why, Contributors, How you get on this list, Maintainers

### Community 50 - "Community 50"
Cohesion: 0.22
Nodes (9): Anthropic Messages, Chat Completions, DeepThink, Images, Native web search, OpenAI Responses, Request examples, Streaming (+1 more)

### Community 51 - "Community 51"
Cohesion: 0.22
Nodes (9): Anthropic Messages, Chat Completions, DeepThink, OpenAI Responses, Streaming, Tool calling, Картинки, Примеры запросов (+1 more)

### Community 52 - "Community 52"
Cohesion: 0.22
Nodes (9): Anthropic Messages, Chat Completions, DeepThink, OpenAI Responses, Streaming, 图片, 工具调用, 自带网页搜索 (+1 more)

### Community 53 - "Community 53"
Cohesion: 0.31
Nodes (9): detectLocale(), languageFromLocale(), loadUiLang(), systemLocale(), hasAuthConfig(), loadDeepSeekConfig(), runAuthScript(), showStartupMenu() (+1 more)

### Community 54 - "Community 54"
Cohesion: 0.22
Nodes (4): anthropicTools, responsesTools, tests, tools

### Community 55 - "Community 55"
Cohesion: 0.25
Nodes (9): appendPromptInstruction(), buildBoundedPrompt(), buildRetryPrompt(), compactConversation(), formatToolReminder(), pinToolReminder(), splitConversationTurns(), toolFunctionNames() (+1 more)

### Community 56 - "Community 56"
Cohesion: 0.38
Nodes (3): columnFrame(), draw(), tip()

### Community 57 - "Community 57"
Cohesion: 0.29
Nodes (6): Reporting a vulnerability, Running it safely, Security policy, Supported versions, What this policy does not cover, What we want to hear about

### Community 58 - "Community 58"
Cohesion: 0.33
Nodes (7): adminAccessDecision(), agentsLocalDecision(), hostHeaderHostname(), isBrowserOriginAllowed(), isLoopbackHost(), normalizeOrigin(), PROXY_CORS_ORIGINS

### Community 59 - "Community 59"
Cohesion: 0.53
Nodes (6): limit, limit, limit, limit, context, output

### Community 60 - "Community 60"
Cohesion: 0.53
Nodes (6): modalities, modalities, modalities, modalities, input, output

### Community 61 - "Community 61"
Cohesion: 0.40
Nodes (5): image, auto_resize, max_base64_bytes, max_height, max_width

### Community 62 - "Community 62"
Cohesion: 0.40
Nodes (5): attachment, name, reasoning, tool_call, deepseek-v4-flash

### Community 63 - "Community 63"
Cohesion: 0.40
Nodes (5): attachment, name, reasoning, tool_call, deepseek-v4-flash-nosearch

### Community 64 - "Community 64"
Cohesion: 0.40
Nodes (5): attachment, name, reasoning, tool_call, deepseek-v4-flash-thinking-nosearch

### Community 65 - "Community 65"
Cohesion: 0.50
Nodes (3): OPENAI_API_KEY, OPENAI_BASE_URL, launch-cursor-deepseek.sh script

### Community 66 - "Community 66"
Cohesion: 0.50
Nodes (4): cursorSettingsSnippet(), openaiBase(), upsertYamlModelBlock(), yamlQuote()

## Knowledge Gaps
- **3 isolated node(s):** `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `RFC-7233`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 497 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `main()` connect `Community 3` to `Community 18`, `Community 12`, `Community 53`, `Community 39`?**
  _High betweenness centrality (0.127) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `t()` (e.g. with `tui-menu.js` and `account-failover.test.js`) actually correct?**
  _`t()` has 5 INFERRED edges - model-reasoned connections that need verification._
- **What connects `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `RFC-7233` to the rest of the system?**
  _3 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.025165865934568748 - nodes in this community are weakly interconnected._
- **Why does `t()` connect `Community 12` to `Community 0`, `Community 3`, `Community 6`, `Community 38`, `Community 11`, `Community 48`, `Community 17`, `Community 18`, `Community 53`, `Community 25`?**
  _High betweenness centrality (0.086) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.075 - nodes in this community are weakly interconnected._
- **Why does `opts()` connect `Community 1` to `Community 11`?**
  _High betweenness centrality (0.062) - this node is a cross-community bridge._