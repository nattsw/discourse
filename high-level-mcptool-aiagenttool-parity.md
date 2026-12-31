# MCP tool and AI Agent tool parity

Each tool in Discourse's `/mcp` catalog that is useful to an AI Agent should also be in the Agent's Manage tools. Both entry points call the same Ruby operation, so they return the same records and make the same changes. A site can then use these tools without connecting an Agent to its own `/mcp` endpoint or creating an OAuth token for it.

## Starting point

Main at `30a71f7503`.

- MCP has 104 core tools in `lib/discourse_mcp/tools` and 15 plugin tools (Chat, Solved, Reactions, Topic Voting, Events, Data Explorer, Documentation).
- The four category tools are shared with Agents ([#47405](https://github.com/discourse/discourse/pull/47405)). Use them as the pattern: `McpCategoryTool` and `DiscourseMcp::Tools::Categories.read!(id, guardian:)`.
- Read, Read post, Search, List categories and List tags are Agent-only. [#47761](https://github.com/discourse/discourse/pull/47761) gave them one Guardian helper (`ForumRead#forum_guardian`), a private option and history rechecks.
- [#47884](https://github.com/discourse/discourse/pull/47884) (PR 0) adds `ConversationAudience`. Read, Read post and Search leave out PMs and whispers unless the conversation is private.
- Gaps to close:
  - Agent List tags counts topics with `CategoryTagStat`. MCP and the browser use `Tag.topic_count_column`.
  - MCP `GetTopic` shows tags without checking `can_see_tags?(topic)`. The browser and Agent Read check it.
  - Get category, Find category, Delete category and Set category permissions still use their own private-conversation checks. Move them to `ConversationAudience` in their own PR.

[#47652](https://github.com/discourse/discourse/pull/47652) (closed) has working code for most tools. Reuse parts of it after you check each caller. Do not copy its new MCP tool names.

## Who can see a result

The model gets the tool result. Everyone who can read the conversation can see the reply. Apply the strictest row that matches any record or field in the result.

| Data in the result | Allowed in |
| --- | --- |
| Public topics, posts, categories and tags | Any conversation |
| Topics, posts, categories and tags that only the requester can see | Any conversation, when the tool's private option is on |
| PMs, drafts, bookmarks, notifications, Chat | A private conversation |
| Staff-only data: whispers, staff topic counts, category settings, review queue, user admin, site admin | A private conversation, and the requester has the staff or admin permission |

- One audience rule for all Agent tools: `ConversationAudience.private?`.
- A private conversation is a PM or Chat DM that only the requester and this site's AI bots (system, Agent and LLM users) can read. Group PMs, flagged PMs, official warnings and non-DM Chat channels are shared.
- Unknown audience counts as shared.
- Interactive replies: use the requester's Guardian. It must belong to `context.user`.
- The resolver looks only at the conversation the reply goes to. A reply with no conversation, such as a Workflows AI agent node, counts as a shared conversation.
- Delegated Agent: same requester and audience as the parent.
- Each data type has its own Configure option, off by default. Reads and writes have separate options. These options take the place of MCP OAuth scopes.
- Operations take `audience:` (`:private` or `:shared`). With `:shared`, they leave out PMs and staff-only rows before paging, so page sizes and next-page flags stay correct. MCP always passes `:private`.
- Record every private read for history replay, as #47761 does for tags, categories and PMs, and as #47884 does with its `private_audience` flag.

## One tool per action

- One Agent tool for each Discourse action. If MCP has a tool for the action, the Agent tool is that tool: an `McpTool` subclass with the MCP name and schema, calling the same Ruby operation.
- This applies to every Agent. System Agents such as the Admin Assistant get no private copies.
- An existing Agent tool that does the same action becomes the MCP tool. Its old name stays as `LEGACY_NAME`.
- An Agent-only tool is allowed only when MCP cannot sensibly have it:
  - It needs an LLM inside Discourse, such as `generate_data_explorer_query`, image generation or Researcher.
  - It is Agent machinery, such as Spawn agent, Tool discovery or Load admin tools.
  - It reads data outside Discourse, such as web search or GitHub.
- A new Discourse action for Agents goes into MCP first, then is shared. No Agent-only write paths.
- Tools that only a sub-agent uses, such as `run_sql` and `submit_query` in the Data Explorer query generator, stay out of Manage tools.

## Writes

- For each write, decide whose permission allows it, whose name is on the result and who confirms it.
- Personal writes (drafts, PMs, reactions, votes, uploads): the requester acts. The bot account gets no copy.
- Keep existing attribution. Edit post and Close topic record the bot as the actor.
- Suspend and silence: the human reviewer acts under their own account.
- An approval stores the target and the audience. When it runs, recheck permission, Agent configuration, target and audience.
- A retry never repeats a completed write.

## Worked examples

### Read a page of a topic (PR 1)

Topic 42 has posts 1 to 4. Post 2 is a whisper. The request is "2 posts from post 1".

| Who asks, and where | MCP | Agent |
| --- | --- | --- |
| Regular member | 1, 3. Next page starts at 4. | 1, 3. Next page starts at 4. |
| Staff, public topic, private option on | 1, 2. Next page starts at 3. | 1, 3. Next page starts at 4. |
| Staff, private PM with the bot, private option on | 1, 2. Next page starts at 3. | 1, 2. Next page starts at 3. |

Both entry points call one new operation in PR 1:

```ruby
TopicReadQuery.call(topic_id: 42, guardian:, audience:, limit: 2, start_post_number: 1)
```

| Entry point | Path |
| --- | --- |
| MCP | `DiscourseMcp::Server#call_tool` → `DiscourseMcp::Tools::GetTopic.call(arguments:, request_context:)`. Passes `request_context.guardian` and `audience: :private`. Checks the PM scope for a PM. |
| Agent reply | `DiscourseAi::Agents::Bot#invoke_tool` → `Read#invoke`. The audience resolver gives the Guardian and the audience. |
| Workflow | The `ai_agent` node runs the full Agent with a `BotContext` for the node's runner. The `ai_tool` node calls `WorkflowTool#invoke(arguments, actor:)` for a built-in tool. Neither has a conversation, so the audience is `:shared`. |

### Approve a reply to a PM (PR 7)

A member asks the Agent, in a private PM with the bot, to reply to post 3 in a project PM.

- The private PM decides who can inspect the proposal and who gets the follow-up.
- The project PM decides who receives the reply.

1. `ReplyPrivateMessage#validation_error` checks the requester, destination access, posting permission and parent post.
2. The proposal stores the text, destination, parent, recipients and groups. Chat links to the review queue when it cannot show the full proposal.
3. `ReviewableAiToolAction#perform_approve(performed_by, args)` checks the reviewer, restores the requester's context, and rechecks the Agent and its options. Rejection ends the proposal without a post.
4. Under the posting lock, the operation rechecks membership, posting permission, the parent and the recipients. New recipients need a new proposal.
5. The result is recorded before the follow-up. `Jobs::ResumeAiToolApproval` rechecks the private PM. A failed follow-up never repeats the reply.

```ruby
PrivateMessageActions.reply!(
  guardian: requester.guardian,
  topic: destination,
  raw: proposed_text,
  reply_to_post_number: 3,
  requester_only: true,
) do |parent, current_topic|
  ensure_reply_parent!(parent, requester.guardian)
  ensure_approval_audience!(current_topic)
end
```

MCP checks `mcp:private-messages:write`, calls the same method with `request_context.guardian` and `requester_only: false`, and returns the new post IDs.

[PM operation](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/app/services/private_message_actions.rb#L61) · [Agent reply](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/plugins/discourse-ai/lib/agents/tools/reply_private_message.rb#L46) · [MCP reply](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/lib/discourse_mcp/tools/private_messages.rb#L227) (all in #47652)

## PRs

Use one PR for each tool family. A family is usually one file in `lib/discourse_mcp/tools` or one plugin. Each PR must leave something usable on main. Category tools are done. The [tool comparison](#tool-comparison) lists every tool in each PR.

| PR | MCP tools | Agent tools | Changes to approve |
| --- | --- | --- | --- |
| 0 | None | Read, Read post, Search | [#47884](https://github.com/discourse/discourse/pull/47884), a follow-up to #47761. Adds `ConversationAudience`. Read, Read post and Search leave out PMs and whispers in shared conversations. History drops them when a private conversation gains a reader. |
| 1 | `topic_reads.rb`: `read_topic`, `read_topic_posts`, `read_post`, `get_post_replies`, `list_latest_posts`, `get_topic_view_stats`, `topic_list` | Read, Read post, new tools | Paging, selection modes and post ID lookup. Tag visibility comes from `TopicView#visible_tags`, which also fixes MCP PM tags. Get topic view stats: [#47920](https://github.com/discourse/discourse/pull/47920). List latest posts: [#47974](https://github.com/discourse/discourse/pull/47974). Get post replies: [#47980](https://github.com/discourse/discourse/pull/47980). |
| 2 | `category_list`, `tag_list`, `search_tag_groups` | List categories, List tags, new tool | Agent tag counts use `Tag.topic_count_column`. Staff counts only in a private conversation. |
| 3 | `search.rb`: `search`, `search_posts`, `filter_topics` | Search, new tools | Filter topics ships without Hot for the Agent (see Decisions). |
| 4 | `users.rb` profile reads, `groups.rb` reads except membership requests | List users, new tools | Depends on the List users decision. |
| 5 | `private_messages.rb` reads, `get_draft`, `bookmark_list`, `notification_list` | New tools | Private conversation conversations only. |
| 6 | Chat reads, Events, Documentation reads | New tools | One PR for each plugin. |
| 7 | `reply_private_message` | New tool | Approval for a requester write, end to end. |
| 8 | `topic_writes.rb` | Edit post, Close topic, new tools | Keep existing attribution. |
| 9 | PM writes, draft writes, `upload_file`, `update_user`, `user_status_set` | New tools | The requester acts. |
| 10 | Chat, Solved, Reactions, Topic Voting and Documentation writes | Mark as solved, new tools | One PR for each plugin. |
| 11 | `moderation.rb`, user moderation | List reviewables, Perform reviewable action, Suspend user, Silence user, new tools | Staff-only data rules. |
| 12 | `groups.rb` writes and membership requests, `tag_groups.rb`, `list_users`, `create_user`, `manage_user_activation` | New tools | Depends on the group grants decision. |
| 13 | `site_settings.rb`, `reports.rb`, `setup_guide.rb`, `source.rb`, `authoring_guides.rb`, Data Explorer | Change site setting, Read site setting, Search settings, new tools | Admin only. Get source version: [#47890](https://github.com/discourse/discourse/pull/47890), which also adds the `McpTool` base class. Authoring guides: [#47891](https://github.com/discourse/discourse/pull/47891). Read and Search source: [#47904](https://github.com/discourse/discourse/pull/47904). Get setup guide: [#47919](https://github.com/discourse/discourse/pull/47919). |
| 14 | `themes.rb`, `theme_management.rb`, `web_hooks.rb` | Install popular theme, new tools | Record the result of background and external work. |

### Next PRs

| PR | Scope | Status |
| --- | --- | --- |
| Data Explorer tools | Get, Run, Create, Update and Delete query. Folds `create_data_explorer_query` into `discourse_create_query`. | [#47986](https://github.com/discourse/discourse/pull/47986), done |
| Webhook reads | List webhooks, Get webhook, List webhook deliveries. Admin only. Deliveries return metadata, no bodies. | [#48080](https://github.com/discourse/discourse/pull/48080), done |
| Theme reads | List themes, Get theme. Admin only. | [#48084](https://github.com/discourse/discourse/pull/48084), done |
| Tag group reads | Search tag groups (private option), List tag groups and Get tag group (staff only). | [#48085](https://github.com/discourse/discourse/pull/48085), done |
| List topics | Private option. | [#48086](https://github.com/discourse/discourse/pull/48086), done |
| Profile reads | Get user, Get user summary, List user posts. Private option. | [#48087](https://github.com/discourse/discourse/pull/48087), done |
| Group reads | List groups, Get group, List group members, List group posts. Private option. | [#48088](https://github.com/discourse/discourse/pull/48088), done |
| Review queue reads | Get review queue count, Get reviewable, Get post revision, Get user moderation summary. Review queue users only; the Agent leaves out items about PMs. | [#48089](https://github.com/discourse/discourse/pull/48089), done |
| List reports | Staff only. | [#48103](https://github.com/discourse/discourse/pull/48103), done |
| Get current user | Needs a signed-in human requester who is not an Agent's user (Discord runs as the Agent's user). Hides the name when names are off. | [#48104](https://github.com/discourse/discourse/pull/48104), done |
| List reviewable topics | Review queue users; the Agent leaves out PMs. | [#48105](https://github.com/discourse/discourse/pull/48105), done |
| List group membership requests | People who can manage the group, only in a private conversation (`McpAppSetup.private_conversation?`). Raised by Patch. | [#48107](https://github.com/discourse/discourse/pull/48107), done |
| List bookmarks, List notifications | The requester's own, only in a private conversation. The Agent gets what MCP gives without the PM and Chat scopes: no PMs, no chat thread message text. | [#48116](https://github.com/discourse/discourse/pull/48116), done |
| List events | Events plugin registers the Agent tool when Discourse AI is loaded. Private option; the Agent leaves out PM events. | [#48164](https://github.com/discourse/discourse/pull/48164), done |
| Documentation index reads | Read documentation index (private option; the Agent pages a large sidebar by token budget), List unindexed documentation topics (admin, only in a private conversation). | [#48220](https://github.com/discourse/discourse/pull/48220), done |
| Unavailable tools in Manage tools | Raised by tgx on #48220. Manage tools hides a shared tool whose MCP tool is off; an agent that has it keeps it, shown as unavailable. `Tool.available_on_site?`. | [#48302](https://github.com/discourse/discourse/pull/48302), done |
| Hidden forced tools | Raised by tgx on #48220. The Agent forces only tools in the prompt; a hidden forced tool gets a system-prompt line so the model does not call it. | [#48303](https://github.com/discourse/discourse/pull/48303), done |
| Get draft | The requester's own drafts, only in a private conversation. The Agent never gets PM drafts, and with no draft it returns not found before the PM check, so a topic key cannot show that a topic is a PM. | [#48310](https://github.com/discourse/discourse/pull/48310), done |
| Audience rule for role-checked tools | One `PrivateConversationOnly` module on every role-checked shared tool: webhooks, themes, tag groups, review queue, reports, reviewable topics, source, setup guide, authoring guides, Data Explorer Get and Run query. Bookmarks, notifications and group membership requests move to it. Data Explorer writes are left out, because approval runs with no conversation. A spec fails when a shared tool that is not a forum read is visible in a public topic. Get draft uses the module too. | [#48314](https://github.com/discourse/discourse/pull/48314), done |
| Audience rule for Agent-only staff reads | Raised by Patch on #48314. List reviewables, Read site setting and List upcoming changes get `PrivateConversationOnly`. Tools with no site data and the writes are left out. The stream reply API replies in a PM, so automation that uses it keeps these tools; Workflows nodes and LLM triage lose them. Stacked on #48314. | [#48338](https://github.com/discourse/discourse/pull/48338), done |
| Get report | Staff, private conversation. The Agent leaves out the four PM-scope reports. The model schema drops `not` and `propertyNames` (not in Gemini's tool schema); `McpTool.arguments_schema` still checks the full MCP schema. | [#48447](https://github.com/discourse/discourse/pull/48447), done |
| List site settings | Admin, private conversation. Masks secrets like MCP. Read site setting and Search settings stay. | [#48448](https://github.com/discourse/discourse/pull/48448), done |
| PM reads | List private messages and Read private message, through `PrivateConversationOnly`. `members_only: true`: own mailbox, member groups and PMs the requester takes part in, also for admins. A missing group and a hidden group give the same error. When the guard caps a batch and a PM result is over its final limit, it asks the tool to cut itself: Read drops whole posts and marks a post it has to cut with `truncated`; List returns a smaller `per_page` that reads on with no gap. If nothing whole fits, both return a short "no room" error, never a middle cut. [#48474](https://github.com/discourse/discourse/pull/48474) guessed the limit before each tool ran, which kept leaking at the edges, so it is replaced. | [#48724](https://github.com/discourse/discourse/pull/48724), done |
| Tool results under one limit | Raised by tgx on #48474. The guard owns the limit. `ToolResultGuard#cap(refit:)` asks a tool with `fit_result` to cut its own result to the final limit, with the guard's token count, and falls back to the middle cut. Done for the PM reads in [#48724](https://github.com/discourse/discourse/pull/48724). Documentation index read still uses its own 30% budget and should move to `fit_result`. | Planned for Documentation |
| Protect fitted results in a batch | Raised by tgx and Patch on #48474. On main, `ToolResultGuard#cap` shares the batch across all tools and cuts large results in the middle, so a later large result (for example Read) can shrink a PM result that was already fitted at post boundaries. Read itself has the same author-mixing risk today: a cut keeps one author's text and the next author's text without their "said:" line. With `fit_result`, the PM reads are cut cleanly to their share of the batch, so they no longer need to be kept whole. Read itself does not have `fit_result`, so it can still be cut in the middle, the same as on main. | Done in [#48724](https://github.com/discourse/discourse/pull/48724) for the PM reads |
| PMs in personal reads | Get draft, List bookmarks, List notifications, Search posts, and List reviewables still leave out PMs ("private message reads need their own decision"). Enabling PMs in these tools (including a PM search option in the Agent UI) needs private-audience PM tracking in `HistorySnapshot` first. Decide whether these tools follow the PM decision together once replay support lands. | Planned |
| Gemini tool schemas | Raised by tgx on #48447. Tools with a JSON schema go to Gemini as `parametersJsonSchema`, because `parameters` rejects `additionalProperties`. This affected every shared tool on Gemini. Parameter-list tools are unchanged. | [#48471](https://github.com/discourse/discourse/pull/48471), done |
| Chat reads | List chat channels and Get chat messages, registered by the Chat plugin when Discourse AI is loaded. `PrivateConversationOnly`, checks `can_chat?`, does not mark messages as read or update viewing state (`track_view: false`). | [#48725](https://github.com/discourse/discourse/pull/48725), done |
| Filter topics and Search posts | Filter topics (without `hot`) and Search posts, through `ForumRead`. Search posts leaves out PMs for now (`exclude_private_messages: true`) until `HistorySnapshot` tracks private-audience PM replay, and rescues `InvalidAccess` / `InvalidParameters`. Both record category IDs for history replay. | [#48726](https://github.com/discourse/discourse/pull/48726), done |
| List user accounts | Staff only, through `PrivateConversationOnly`, using `ListUsers.list!` with `AI agent user listing` audit log context for emails. Existing Agent `users` tool stays unchanged. | [#48727](https://github.com/discourse/discourse/pull/48727), done |
| List reviewables | Folds existing Agent `ListReviewables` onto `discourse_list_reviewables` through `ListReviewables.list!` with `LEGACY_NAME = "list_reviewables"`, `PrivateConversationOnly`, and `private_messages: false`. | [#48728](https://github.com/discourse/discourse/pull/48728), done |
| List categories | Folds existing Agent `ListCategories` onto `discourse_category_list` through `ListCategories.visible_categories` (shared `Category.secured` ordering, column projection, and hidden-parent masking), keeping the Agent table format and wiring `LEGACY_NAME = "categories"` through `AiToolAction`, `WorkflowTool.find`, and `Option`. | [#48731](https://github.com/discourse/discourse/pull/48731), done |
| Read post | Folds existing Agent `ReadPost` onto `discourse_read_post` through `GetPost.find_visible_post!`, adding `post_id` lookup alongside `topic_id`/`post_number`, keeping `LEGACY_NAME = "read_post"` and bounded excerpt output, hiding whispers outside private conversations, and excluding PMs until `HistorySnapshot` PM replay lands. | [#48732](https://github.com/discourse/discourse/pull/48732), done |
| Read topic and Read topic posts | Folds existing Agent `Read` onto `discourse_read_topic` through `GetTopic.read_posts!` (adding paging with fitted-post continuation, fixing MCP `can_see_tags?`, hiding whispers outside private conversations, keeping `LEGACY_NAME = "read"`), and shares `discourse_read_topic_posts` (`ReadTopicPosts`) through `ReadTopicPosts.read!`. | [#48757](https://github.com/discourse/discourse/pull/48757), done |
| Search | Folds existing Agent `Search` onto `discourse_search` through `DiscourseMcp::Tools::Search.execute`, keeping `LEGACY_NAME = "search"`, all existing Agent search parameters/options, semantic search, and `search_private` behavior. | [#48787](https://github.com/discourse/discourse/pull/48787), done |
| Source spec flake | CI on #48448. The Read source and Read authoring guide specs built a PM topic after stubbing `Rails.root`, so PrettyText could not find `pnpm-lock.yaml` when it loaded first. The topics are now fabricated before the stub. | Covered in [#48469](https://github.com/discourse/discourse/pull/48469), done. #48470 closed. |
| Requester Guardian | tgx nit on #48107: `context.user.guardian` in place of `Guardian.new(context.user)`. `invoke` can run with no user when `context.runtime_tools` is not set, and `nil.guardian` raises where `Guardian.new(nil)` refuses. Do it after the audience rule, which makes the user certain in `invoke`. Done for the 22 tools with `PrivateConversationOnly`; the Data Explorer base class keeps `Guardian.new`, because its writes have no such check. Stacked on #48314. | [#48315](https://github.com/discourse/discourse/pull/48315), done |
| User activity reads | List user actions (the Agent leaves out PM activity), List directory items. Private option. | [#48108](https://github.com/discourse/discourse/pull/48108), done |
| Tag group writes | Create, Update, and Delete tag group through `McpWriteTool`. Staff only; tagging enabled; mandatory approval. | [#48803](https://github.com/discourse/discourse/pull/48803), done |
| Webhook writes | Create, Update, Delete, Ping webhook, and Redeliver webhook event through `McpWriteTool`. Admin only; mandatory approval; hidden from moderators; masks secrets. | [#48806](https://github.com/discourse/discourse/pull/48806), done |
| User admin writes | Create user account (admin only, hidden from moderators, masks credentials) and Manage user activation (staff only) through `McpWriteTool`. | [#48807](https://github.com/discourse/discourse/pull/48807), done |
| Group writes | Create, Update, Delete group, Manage group members/owners/membership, Invite group members, and Handle group membership request through `McpWriteTool` (self-membership runs directly in a private conversation). | [#48809](https://github.com/discourse/discourse/pull/48809), done |
| Personal writes | Save draft, Delete draft, Upload file, Update user, and Set user status in private conversations. Requester acts directly; approval off by default. | [#48898](https://github.com/discourse/discourse/pull/48898), done |
| Site setting write | Folds `ChangeSiteSetting` onto `discourse_update_site_setting` through `UpdateSiteSetting.update!`. Admin only; private conversation; mandatory approval; keeps `LEGACY_NAME` and plugin vetoes. | [#48903](https://github.com/discourse/discourse/pull/48903), done |
| Theme writes | Create, Update, Delete, Install, Sync remote theme, Set theme code, Upload theme asset, Update theme setting, and Update theme translations through `McpWriteTool`. Admin only; mandatory approval. | [#48907](https://github.com/discourse/discourse/pull/48907), done |
| Perform reviewable action | Folds `PerformReviewableAction` onto `discourse_perform_reviewable_action` through `PerformReviewableAction.perform!`, keeping `LEGACY_NAME`, bot actor, automation contexts, and human-only `ReviewableAiToolAction`. | [#48909](https://github.com/discourse/discourse/pull/48909), done |
| Solved write | Folds `MarkAsSolved` onto `discourse_solved_solution_set` through `SetSolution.set!`, keeping `LEGACY_NAME = "mark_as_solved"` and excluding PMs. | [#48913](https://github.com/discourse/discourse/pull/48913), done |
| Documentation index write | Edit documentation index (`discourse_documentation_index_patch`) through `McpWriteTool`. Admin only; private conversation; mandatory approval. | [#48914](https://github.com/discourse/discourse/pull/48914), done |
| Topic moderation folds | Folds `CloseTopic` (`discourse_set_topic_closed`) and `EditPost` (`discourse_update_post`) onto shared MCP operations, keeping `LEGACY_NAME` and existing bot attribution. | [#48915](https://github.com/discourse/discourse/pull/48915), done |
| Topic and post writes | Create topic, Create post, Update topic, Pin or unpin topic, and Delete or restore post in private conversations. Requester acts; Update topic and Delete/restore post support optional approval (off by default). | [#48972](https://github.com/discourse/discourse/pull/48972), done |
| Chat write | Create Chat message (`chat_message_create`) registered by the Chat plugin. Private conversation; requester sends; preserves unrelated composer drafts. | [#48974](https://github.com/discourse/discourse/pull/48974), done |
| Reactions write | Toggle post reaction (`discourse_reactions_post_reaction_set`) registered by the Reactions plugin. Private conversation; requester acts. | [#48981](https://github.com/discourse/discourse/pull/48981), done |
| Topic voting write | Set topic vote (`discourse_topic_voting_vote_set`) registered by the Topic Voting plugin. Private conversation; requester acts. | [#48985](https://github.com/discourse/discourse/pull/48985), done |
| PM writes | Create private message, Reply private message, and Invite to private message in private conversations. Requester acts; optional approval off by default. | [#48993](https://github.com/discourse/discourse/pull/48993), done |
| User moderation lifts | Unsuspend user (`discourse_unsuspend_user`) and Unsilence user (`discourse_unsilence_user`) through `McpWriteTool`. Staff only; private conversation; mandatory approval; links `reviewable_id` on `UserHistory`. | [#48996](https://github.com/discourse/discourse/pull/48996), done |
| Agent provenance in the staff log | Shared write tools record that an Agent made the change, for example the Agent ID and the reviewable ID. Today an Agent write and an MCP write look the same, apart from the missing OAuth client ID. Decide the field once for every shared write tool. | Planned |

### Kept in view

- MCP List notifications leaves out PMs with `left_joins(:topic)`. The join applies Topic's default scope, so a notification on a trashed PM looks topic-less and passes. The reviewable path already uses `Topic.unscoped`. Raised by the panel on #48116.

- The approval card title is the tool name turned into words, such as "Discourse create query". The generic card in `ai-tool-approval.gjs` does this for every shared tool.
- The PM approval card and the review queue show raw `tool_parameters`, for example only `id 1` for a delete. Only the chat approval uses the tool's own `approval_parameters`.
- The chat approval card cuts each parameter at 5,000 characters (`Chat::Schemas::Confirmation::VALUE_MAX_LENGTH`) and keeps Approve enabled. The cut shows as "...". Raised by Patch on #47986.
- The Data Explorer query generator's internal tools (`FindQueries`, `RunSql`, `SubmitQuery`) can be selected in Manage tools for any Agent. Hide them, as the one tool per action rule says. `RunSql` checks that the requester is an admin, so this is not a privilege escalation. The risk is prompt injection: content the agent reads could make it run a query and post the result in a shared conversation.
- The Documentation plugin registers the MCP scope `discourse-doc-categories:read_index` without a label. `scope_presenter_spec` and one ListNotifications example fail on `main` when core specs run with all plugins loaded. CI runs core specs without plugins, so CI stays green.

## Checklist for each PR

Before coding

- [ ] Note the base commit.
- [ ] Write a behaviour table with tool, before, after and approved. Cover defaults, permissions, callers and saved options.
- [ ] Get each change approved.
- [ ] For each caller (Agent reply, Workflows AI agent node, delegated Agent, MCP), note who asks, whose Guardian reads and who sees the result.

Implementation

- [ ] The Agent tool name is the MCP identifier.
- [ ] The old Agent name still resolves for saved selections, history, workflows and pending approvals.
- [ ] Agent parameters come from the MCP input schema.
- [ ] One operation takes `guardian:` and `audience:`.
- [ ] MCP `call` and Agent `invoke` only parse input, check access and format output.
- [ ] Visibility rules come from core: `Post.secured`, `Category.secured`, `TopicView#visible_tags`, `Tag.topic_count_column`.
- [ ] The Agent tool uses the audience resolver.
- [ ] Private reads are recorded for history replay.
- [ ] The old Agent code is deleted.
- [ ] The PR lists every MCP and Agent difference other than format, size limit and audience.
- [ ] Core MCP works with Discourse AI disabled.

Folding an existing Agent tool

Folding changes a contract that system Agents can depend on. Fold one family per PR, after the new tools in that family.

- [ ] List every consumer of the old tool: system Agent tool lists and `required_tools`, prompts and `custom_system_message` text, other tools' descriptions, Workflows built-ins, saved Agent selections, pending approvals, old calls in conversation history, specs and evals.
- [ ] Write a before/after row for each difference: name, parameters, approval, result shape and actor.
- [ ] If the parameters change, update every prompt that names the tool in the same PR, and say what happens to pending approvals.
- [ ] Run the system Agent's end-to-end spec through the new tool.

Specs

- [ ] A parity spec runs the same fixture through MCP dispatch and Agent `invoke`, then compares IDs, order and the next-page flag.
- [ ] An audience spec shows that the strictest data type the tool returns is left out of a shared conversation.
- [ ] Each changed expectation in an existing spec matches an approved row.

Before merge

- [ ] Select the tool in Manage tools, call it from a PM and check the reply.
- [ ] Run the tool through a Workflows AI agent node.
- [ ] The PR description names its plan row and lists the approved changes.

## Decisions

| Decision | Answer | Status | Blocks |
| --- | --- | --- | --- |
| Do Agent tools follow the MCP exposure settings? | No. Manage tools controls Agents. | Decided | Done |
| What does Hot mean? | Filter topics ships without Hot for the Agent. Hot comes later in its own change. MCP is unchanged. | Decided 2026-12-23 | Done |
| Does List users match `list_directory_items` or `list_users`? | `list_directory_items`. `list_users` is staff data. | Decided | Done |
| Can the Agent read the requester's PMs? | Yes, only in a private conversation (`PrivateConversationOnly`), and only PMs the requester is a member of. An admin does not read PMs they have not joined. | Decided 2026-12-23 | Done |
| Does a conversation where every reader is an admin count as private? | No. The module stays one rule for every tool. Drafts, bookmarks, notifications and PMs are personal, a PM read by an admin in the UI is logged but an Agent reply is not, and a posted reply stays when readers change. An admin-data-only exception can come later if needed, never for PM reads. | Decided 2026-12-23 | None |
| Should Chat reads mark messages as read? | No. The Agent reads Chat messages without changing the requester's read state. The PR description and commit message say this. MCP is unchanged. | Decided 2026-12-23 | Done |
| Does List tags share the MCP operation now? | No. The Agent's counts (categories the requester can read, no unpublished shared drafts, no tags without topics) are better than MCP's. Later, move the Agent's count rule into the shared operation, which changes MCP output and needs approval. List categories gets the same review first. | Decided 2026-12-23 | PR 2 |
| Does Read post upload get an Agent tool? | No. Covered by View image (#42463), which reads post images through the vision model. The two give different outputs, so no alias. | Decided 2026-12-23 | None |
| How do Gemini models get MCP-shaped tool schemas? | As `parametersJsonSchema`, which takes JSON Schema. Covered in [#48471](https://github.com/discourse/discourse/pull/48471). | Decided 2026-12-23 | Done |
| Who confirms a personal write? | Non-admin and personal writes default off for approval so admins can turn approval on per tool if needed. Staff and admin writes keep mandatory approval through `ReviewableAiToolAction`. | Decided 2026-12-30 | Done |
| Which group changes need approval? | Admin and owner group writes keep mandatory approval; self-membership (`ManageGroupMembership`) runs directly in a private conversation. | Decided | Done |

## Appendix

### Tool comparison

One row for each MCP tool on main at `30a71f7503`. "Private option" means public by default, with an option to use the requester's access in any conversation. "Private conversation" means the rule in [Who can see a result](#who-can-see-a-result). Plugin tools need their plugin enabled.

#### PR 1: Topic and post reads

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Read topic | `discourse_read_topic`<br>`mcp:content:read` | [#48757](https://github.com/discourse/discourse/pull/48757). Shared through `GetTopic.read_posts!`. Private option; paging; whispers only in private conversations; fixes MCP `can_see_tags?`. | Done |
| Read selected topic posts | `discourse_read_topic_posts`<br>`mcp:content:read` | [#48757](https://github.com/discourse/discourse/pull/48757). Shared through `ReadTopicPosts.read!`. Private option; whispers only in private conversations; no deleted posts or PMs. | Done |
| Read post | `discourse_read_post`<br>`mcp:content:read` | [#48732](https://github.com/discourse/discourse/pull/48732). Shared through `GetPost.find_visible_post!`. Adds `post_id` lookup; private option; whispers only in private conversations; PMs left out until PM replay lands. | Done |
| Get post replies | `discourse_get_post_replies`<br>`mcp:content:read` | [#47980](https://github.com/discourse/discourse/pull/47980). Shared through `GetPostReplies.read!`. Private option, like Read. The Agent gets excerpts, not full text. | Done |
| List latest posts | `discourse_list_latest_posts`<br>`mcp:content:read` | [#47974](https://github.com/discourse/discourse/pull/47974). Shared through `ListLatestPosts.list!`. Private option, like Read. The Agent gets excerpts, not full text, because a page can exceed the model's context. | Done |
| Get topic view stats | `discourse_get_topic_view_stats`<br>`mcp:content:read` | [#47920](https://github.com/discourse/discourse/pull/47920). Shared through `GetTopicViewStats.read!`. Private option, like Read. MCP keeps its PM scope check. | Done |
| List topics | `discourse_topic_list`<br>`mcp:content:read` | [#48086](https://github.com/discourse/discourse/pull/48086). Shared through `ListTopics.list!`. Private option. | Done |

#### PR 2: Categories and tags

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List categories | `discourse_category_list`<br>`mcp:content:read` | [#48731](https://github.com/discourse/discourse/pull/48731). Shared through `ListCategories.visible_categories`. Private option; hidden parents masked; Agent keeps table format. | Done |
| List tags | `discourse_tag_list`<br>`mcp:content:read` | `read_private` (#47761). Private counts come from `CategoryTagStat`. | Not now (see Decisions). Later, move the Agent's count rule into the shared operation. |
| Read post upload | `discourse_read_post_upload`<br>`mcp:content:read` | View image (#42463) | Covered by View image (see Decisions) |
| Search tag groups | `discourse_search_tag_groups`<br>`mcp:content:read` | [#48085](https://github.com/discourse/discourse/pull/48085). Shared through `SearchTagGroups.search!`. Private option. | Done |

#### PR 3: Search

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Search topics | `discourse_search`<br>`mcp:content:read` | [#48787](https://github.com/discourse/discourse/pull/48787). Shared through `DiscourseMcp::Tools::Search.execute`. Keeps `LEGACY_NAME = "search"`, all Agent search options, and `search_private`. | Done |
| Search posts | `discourse_search_posts`<br>`mcp:content:read` | [#48726](https://github.com/discourse/discourse/pull/48726). Shared through `SearchPosts.search!`. Private option; PM results left out until `HistorySnapshot` PM replay lands. | Done |
| Filter topics | `discourse_filter_topics`<br>`mcp:content:read` | [#48726](https://github.com/discourse/discourse/pull/48726). Shared through `FilterTopics.list!`. Private option; no `hot` view for Agents. | Done |

#### PR 4: Profiles and groups

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Get user | `discourse_get_user`<br>`mcp:content:read` | [#48087](https://github.com/discourse/discourse/pull/48087). Shared through `GetUser.read!`. Private option. | Done |
| Get user summary | `discourse_get_user_summary`<br>`mcp:content:read` | [#48087](https://github.com/discourse/discourse/pull/48087). Shared through `GetUserSummary.read!`. Private option. | Done |
| List user actions | `discourse_list_user_actions`<br>`mcp:content:read` | [#48108](https://github.com/discourse/discourse/pull/48108). Shared through `ListUserActions.list!`. Private option; the Agent leaves out PM activity. | Done |
| List user posts | `discourse_list_user_posts`<br>`mcp:content:read` | [#48087](https://github.com/discourse/discourse/pull/48087). Shared through `ListUserPosts.list!`. Private option. | Done |
| List directory items | `discourse_list_directory_items`<br>`mcp:content:read` | [#48108](https://github.com/discourse/discourse/pull/48108). Shared through `ListDirectoryItems.list!`. Private option. | Done |
| List groups | `discourse_list_groups`<br>`mcp:groups:read` | [#48088](https://github.com/discourse/discourse/pull/48088). Shared through `ListGroups.list!`. Private option. | Done |
| Get group | `discourse_get_group`<br>`mcp:groups:read` | [#48088](https://github.com/discourse/discourse/pull/48088). Shared through `GetGroup.read!`. Private option. | Done |
| List group members | `discourse_list_group_members`<br>`mcp:groups:read` | [#48088](https://github.com/discourse/discourse/pull/48088). Shared through `ListGroupMembers.list!`. Private option. | Done |
| List group posts | `discourse_list_group_posts`<br>`mcp:groups:read` | [#48088](https://github.com/discourse/discourse/pull/48088). Shared through `ListGroupPosts.list!`. Private option. | Done |

#### PR 5: Personal reads

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Get current user | `discourse_current_user_get`<br>`mcp:profile:read` | [#48104](https://github.com/discourse/discourse/pull/48104). Shared through `CurrentUser.read!`. Needs a signed-in requester. | Done |
| Get draft | `discourse_get_draft`<br>`mcp:drafts:read` | [#48310](https://github.com/discourse/discourse/pull/48310). Shared through `GetDraft.read!`. Private conversation; own drafts; no PM drafts. | Done |
| List bookmarks | `discourse_bookmark_list`<br>`mcp:content:read` | [#48116](https://github.com/discourse/discourse/pull/48116). Shared through `ListBookmarks.list!`. Private conversation; no PMs. | Done |
| List notifications | `discourse_notification_list`<br>`mcp:content:read` | [#48116](https://github.com/discourse/discourse/pull/48116). Shared through `ListNotifications.list!`. Private conversation; no PMs or chat message text. | Done |
| List private messages | `discourse_list_private_messages`<br>`mcp:private-messages:read` | [#48724](https://github.com/discourse/discourse/pull/48724). Shared through `ListPrivateMessages.list!`. Private conversation; `members_only: true`; fitted paging. | Done |
| Read private message | `discourse_read_private_message`<br>`mcp:private-messages:read` | [#48724](https://github.com/discourse/discourse/pull/48724). Shared through `ReadPrivateMessage.read!`. Private conversation; `members_only: true`; fitted posts. | Done |

#### PR 6: Plugin reads

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List Chat channels | `chat_channel_list`<br>`chat:read` | [#48725](https://github.com/discourse/discourse/pull/48725). Shared through `Chat::McpTools::ListChannels.list!`. Private conversation. | Done |
| Get Chat messages | `discourse_get_chat_messages`<br>`chat:read` | [#48725](https://github.com/discourse/discourse/pull/48725). Shared through `Chat::McpTools::ListMessages.list!`. Private conversation; does not mark read. | Done |
| List events | `discourse_calendar_event_list`<br>`discourse-calendar:read` | [#48164](https://github.com/discourse/discourse/pull/48164). Shared through `ListEvents.list!`. Private option; excludes PM events. | Done |
| Read documentation index | `discourse_documentation_index_read`<br>`discourse-doc-categories:read_index` | [#48220](https://github.com/discourse/discourse/pull/48220). Shared through `ReadIndex.read!`. Private option; token-budgeted sidebar. | Done |
| List unindexed documentation topics | `discourse_documentation_index_list_unindexed_topics`<br>`discourse-doc-categories:read_index` | [#48220](https://github.com/discourse/discourse/pull/48220). Shared through `ListUnindexedTopics.list!`. Admin, private conversation. | Done |

#### PR 7: Approval with one PM reply

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Reply private message | `discourse_reply_private_message`<br>`mcp:private-messages:write` | [#48993](https://github.com/discourse/discourse/pull/48993). Shared through `ReplyPrivateMessage.reply!`. Private conversation; requester acts; optional approval off by default. | Done |

#### PR 8: Topic and post writes

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Create topic | `discourse_create_topic`<br>`mcp:content:write` | [#48972](https://github.com/discourse/discourse/pull/48972). Shared through `CreateTopic.create!`. Private conversation; requester acts directly. | Done |
| Create post | `discourse_create_post`<br>`mcp:content:write` | [#48972](https://github.com/discourse/discourse/pull/48972). Shared through `CreatePost.create!`. Private conversation; requester acts directly. | Done |
| Update topic | `discourse_update_topic`<br>`mcp:content:write` | [#48972](https://github.com/discourse/discourse/pull/48972). Shared through `UpdateTopic.update!`. Private conversation; optional approval off by default. | Done |
| Update post | `discourse_update_post`<br>`mcp:content:write` | [#48915](https://github.com/discourse/discourse/pull/48915). Folded `EditPost` onto `UpdatePost.update!`. Keeps `LEGACY_NAME = "edit_post"` and bot editor attribution. | Done |
| Close or reopen topic | `discourse_set_topic_closed`<br>`mcp:moderation:write` | [#48915](https://github.com/discourse/discourse/pull/48915). Folded `CloseTopic` onto `SetTopicClosed.set!`. Keeps `LEGACY_NAME = "close_topic"` and bot actor attribution. | Done |
| Pin or unpin topic | `discourse_set_topic_pin`<br>`mcp:moderation:write` | [#48972](https://github.com/discourse/discourse/pull/48972). Shared through `SetTopicPin.set!`. Private conversation; staff only; mandatory approval. | Done |
| Delete or restore post | `discourse_post_set_deleted`<br>`mcp:content:write` | [#48972](https://github.com/discourse/discourse/pull/48972). Shared through `SetPostDeleted.set!`. Private conversation; optional approval off by default. | Done |

#### PR 9: Personal writes

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Create private message | `discourse_create_private_message`<br>`mcp:private-messages:write` | [#48993](https://github.com/discourse/discourse/pull/48993). Shared through `CreatePrivateMessage.create!`. Private conversation; requester acts; optional approval off by default. | Done |
| Invite to private message | `discourse_invite_to_private_message`<br>`mcp:private-messages:write` | [#48993](https://github.com/discourse/discourse/pull/48993). Shared through `InviteToPrivateMessage.invite!`. Private conversation; requester acts; optional approval off by default. | Done |
| Save draft | `discourse_save_draft`<br>`mcp:drafts:write` | [#48898](https://github.com/discourse/discourse/pull/48898). Shared through `SaveDraft.save!`. Private conversation; no PM drafts; requires `sequence` to overwrite. | Done |
| Delete draft | `discourse_delete_draft`<br>`mcp:drafts:write` | [#48898](https://github.com/discourse/discourse/pull/48898). Shared through `DeleteDraft.delete!`. Private conversation; no PM drafts. | Done |
| Upload file | `discourse_upload_file`<br>`mcp:content:write` | [#48898](https://github.com/discourse/discourse/pull/48898). Shared through `UploadFile.upload!`. Private conversation. | Done |
| Update user | `discourse_update_user`<br>`mcp:profile:write` | [#48898](https://github.com/discourse/discourse/pull/48898). Shared through `UpdateUser.update!`. Private conversation; own profile only. | Done |
| Set user status | `discourse_user_status_set`<br>`mcp:content:write` | [#48898](https://github.com/discourse/discourse/pull/48898). Shared through `SetUserStatus.set!`. Private conversation; enforces `enable_user_status`. | Done |

#### PR 10: Plugin writes

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Create Chat message | `chat_message_create`<br>`chat:write` | [#48974](https://github.com/discourse/discourse/pull/48974). Shared through `Chat::McpTools::CreateMessage.create!`. Private conversation; requester sends; preserves composer drafts. | Done |
| Mark or unmark solution | `discourse_solved_solution_set`<br>`discourse-solved:write` | [#48913](https://github.com/discourse/discourse/pull/48913). Shared through `SetSolution.set!`. Keeps `LEGACY_NAME = "mark_as_solved"`, approval, and excludes PMs. | Done |
| Toggle post reaction | `discourse_reactions_post_reaction_set`<br>`discourse-reactions:write` | [#48981](https://github.com/discourse/discourse/pull/48981). Shared through `SetPostReaction.set!`. Private conversation; requester acts. | Done |
| Set topic vote | `discourse_topic_voting_vote_set`<br>`discourse-topic-voting:write` | [#48985](https://github.com/discourse/discourse/pull/48985). Shared through `SetTopicVote.set!`. Private conversation; requester acts. | Done |
| Edit documentation index | `discourse_documentation_index_patch`<br>`discourse-doc-categories:write_index` | [#48914](https://github.com/discourse/discourse/pull/48914). Shared through `PatchIndex.patch!`. Admin only; private conversation; mandatory approval. | Done |

#### PR 11: Moderation

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Get review queue count | `discourse_get_review_queue_count`<br>`mcp:moderation:read` | [#48089](https://github.com/discourse/discourse/pull/48089). Shared through `GetReviewQueueCount.count!`. Review queue users; PM items left out. | Done |
| List reviewables | `discourse_list_reviewables`<br>`mcp:moderation:read` | [#48728](https://github.com/discourse/discourse/pull/48728). Shared through `ListReviewables.list!`. Review queue users, private conversation; PM items left out. | Done |
| List reviewable topics | `discourse_list_reviewable_topics`<br>`mcp:moderation:read` | [#48105](https://github.com/discourse/discourse/pull/48105). Shared through `ListReviewableTopics.list!`. Review queue users; the Agent leaves out PMs. | Done |
| Get reviewable | `discourse_get_reviewable`<br>`mcp:moderation:read` | [#48089](https://github.com/discourse/discourse/pull/48089). Shared through `GetReviewable.read!`. Review queue users; PM items left out. | Done |
| Get user moderation summary | `discourse_get_user_moderation_summary`<br>`mcp:moderation:read` | [#48089](https://github.com/discourse/discourse/pull/48089). Shared through `GetUserModerationSummary.read!`. Staff only. | Done |
| Get post revision | `discourse_get_post_revision`<br>`mcp:moderation:read` | [#48089](https://github.com/discourse/discourse/pull/48089). Shared through `GetPostRevision.read!`. Review queue users; PM posts left out. | Done |
| Perform reviewable action | `discourse_perform_reviewable_action`<br>`mcp:moderation:write` | [#48909](https://github.com/discourse/discourse/pull/48909). Shared through `PerformReviewableAction.perform!`. Keeps `LEGACY_NAME`, bot actor, automation contexts, and human-only `ReviewableAiToolAction`. | Done |
| Suspend user | `discourse_suspend_user`<br>`mcp:moderation:write` | A human reviewer acts after approval. | No change |
| Unsuspend user | `discourse_unsuspend_user`<br>`mcp:moderation:write` | [#48996](https://github.com/discourse/discourse/pull/48996). Shared through `UnsuspendUser.unsuspend!`. Staff only; private conversation; mandatory approval; links `reviewable_id` in `UserHistory`. | Done |
| Silence user | `discourse_silence_user`<br>`mcp:moderation:write` | A human reviewer acts after approval. | No change |
| Unsilence user | `discourse_unsilence_user`<br>`mcp:moderation:write` | [#48996](https://github.com/discourse/discourse/pull/48996). Shared through `UnsilenceUser.unsilence!`. Staff only; private conversation; mandatory approval; links `reviewable_id` in `UserHistory`. | Done |

#### PR 12: Group, tag group and account administration

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List group membership requests | `discourse_list_group_membership_requests`<br>`mcp:groups:read` | [#48107](https://github.com/discourse/discourse/pull/48107). Shared through `ListGroupMembershipRequests.list!`. People who can manage the group. | Done |
| Create group | `discourse_create_group`<br>`mcp:groups:write` | [#48809](https://github.com/discourse/discourse/pull/48809). Shared through `CreateGroup.create!`. Admin only; mandatory approval; hidden from moderators. | Done |
| Update group | `discourse_update_group`<br>`mcp:groups:write` | [#48809](https://github.com/discourse/discourse/pull/48809). Shared through `UpdateGroup.update!`. Admin or staff group owner; mandatory approval. | Done |
| Delete group | `discourse_delete_group`<br>`mcp:groups:write` | [#48809](https://github.com/discourse/discourse/pull/48809). Shared through `DeleteGroup.delete!`. Admin only; mandatory approval; hidden from moderators. | Done |
| Manage group members | `discourse_manage_group_members`<br>`mcp:groups:write` | [#48809](https://github.com/discourse/discourse/pull/48809). Shared through `ManageGroupMembers.manage!`. Admin or staff group owner; mandatory approval; omits `user_emails`. | Done |
| Invite group members | `discourse_invite_group_members`<br>`mcp:groups:write` | [#48809](https://github.com/discourse/discourse/pull/48809). Shared through `InviteGroupMembers.invite!`. Requires `can_see_emails?`; mandatory approval; hidden from moderators. | Done |
| Manage group owners | `discourse_manage_group_owners`<br>`mcp:groups:write` | [#48809](https://github.com/discourse/discourse/pull/48809). Shared through `ManageGroupOwners.manage!`. Admin or staff group owner; mandatory approval; omits `user_emails`. | Done |
| Manage group membership | `discourse_manage_group_membership`<br>`mcp:groups:write` | [#48809](https://github.com/discourse/discourse/pull/48809). Shared through `ManageGroupMembership.manage!`. Private conversation; requester joins, leaves, or requests directly. | Done |
| Handle group membership request | `discourse_handle_group_membership_request`<br>`mcp:groups:write` | [#48809](https://github.com/discourse/discourse/pull/48809). Shared through `HandleGroupMembershipRequest.handle!`. Admin or staff group owner; mandatory approval. | Done |
| List tag groups | `discourse_list_tag_groups`<br>`mcp:tag-groups:read` | [#48085](https://github.com/discourse/discourse/pull/48085). Shared through `ListTagGroups.list!`. Staff only. | Done |
| Get tag group | `discourse_get_tag_group`<br>`mcp:tag-groups:read` | [#48085](https://github.com/discourse/discourse/pull/48085). Shared through `GetTagGroup.read!`. Staff only. | Done |
| Create tag group | `discourse_create_tag_group`<br>`mcp:tag-groups:write` | [#48803](https://github.com/discourse/discourse/pull/48803). Shared through `CreateTagGroup.create!`. Staff only; tagging enabled; mandatory approval. | Done |
| Update tag group | `discourse_update_tag_group`<br>`mcp:tag-groups:write` | [#48803](https://github.com/discourse/discourse/pull/48803). Shared through `UpdateTagGroup.update!`. Staff only; tagging enabled; mandatory approval. | Done |
| Delete tag group | `discourse_delete_tag_group`<br>`mcp:tag-groups:write` | [#48803](https://github.com/discourse/discourse/pull/48803). Shared through `DeleteTagGroup.delete!`. Staff only; tagging enabled; mandatory approval. | Done |
| List user accounts | `discourse_list_users`<br>`mcp:users:read` | [#48727](https://github.com/discourse/discourse/pull/48727). Shared through `ListUsers.list!`. Staff, private conversation. | Done |
| Create user account | `discourse_create_user`<br>`mcp:users:write` | [#48807](https://github.com/discourse/discourse/pull/48807). Shared through `CreateUser.create!`. Admin only; mandatory approval; hidden from moderators; masks credentials in preview. | Done |
| Manage user activation | `discourse_manage_user_activation`<br>`mcp:users:write` | [#48807](https://github.com/discourse/discourse/pull/48807). Shared through `ManageUserActivation.manage!`. Staff only; mandatory approval; `AI agent user activation` log context. | Done |

#### PR 13: Site administration and Data Explorer

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List site settings | `discourse_list_site_settings`<br>`mcp:site-settings:read` | [#48448](https://github.com/discourse/discourse/pull/48448). Shared through `ListSiteSettings.list!`. Admin, private conversation; masks secrets. | Done |
| Update site setting | `discourse_update_site_setting`<br>`mcp:site-settings:write` | [#48903](https://github.com/discourse/discourse/pull/48903). Shared through `UpdateSiteSetting.update!`. Admin only; private conversation; mandatory approval; keeps `LEGACY_NAME` and plugin vetoes. | Done |
| List reports | `discourse_list_reports`<br>`mcp:reports:read` | [#48103](https://github.com/discourse/discourse/pull/48103). Shared through `ListReports.list!`. Staff only. | Done |
| Get report | `discourse_get_report`<br>`mcp:reports:read`, plus `mcp:private-messages:read` for sensitive reports | [#48447](https://github.com/discourse/discourse/pull/48447). Shared through `GetReport.read!`. Staff, private conversation; excludes four PM-scope reports. | Done |
| Get setup guide | `discourse_get_setup_guide`<br>`mcp:site-settings:read` | [#47919](https://github.com/discourse/discourse/pull/47919). Shared through `GetSetupGuide.read!`. Admin only. The Agent gets every snapshot part and its own tool list. Only MCP records the onboarding step. | Done |
| Get source version | `discourse_source_version`<br>`mcp:repository:read` | [#47890](https://github.com/discourse/discourse/pull/47890). Shared through `SourceVersion.read!`. Admin only. | Done |
| Read source | `discourse_read_source`<br>`mcp:repository:read` | [#47904](https://github.com/discourse/discourse/pull/47904). Shared through `ReadSource.read!`. Admin only. | Done |
| Search source | `discourse_search_source`<br>`mcp:repository:read` | [#47904](https://github.com/discourse/discourse/pull/47904). Shared through `SearchSource.search!`. Admin only. | Done |
| List authoring guides | `discourse_list_authoring_guides`<br>`mcp:repository:read` | [#47891](https://github.com/discourse/discourse/pull/47891). Shared through `ListAuthoringGuides.list!`. Admin only. | Done |
| Read authoring guide | `discourse_read_authoring_guide`<br>`mcp:repository:read` | [#47891](https://github.com/discourse/discourse/pull/47891). Shared through `ReadAuthoringGuide.read!`. Admin only. | Done |
| Get query | `discourse_get_query`<br>`mcp:data-explorer:read` | [#47986](https://github.com/discourse/discourse/pull/47986). Shared through `GetQuery.read!`. Admin only. | Done |
| Run query | `discourse_run_query`<br>`mcp:data-explorer:read` | [#47986](https://github.com/discourse/discourse/pull/47986). Shared through `RunQuery.run!`. Members of the query's groups. The Agent gets at most 100 rows. | Done |
| Create query | `discourse_create_query`<br>`mcp:data-explorer:write` | [#47986](https://github.com/discourse/discourse/pull/47986). Shared through `CreateQuery.create!`. Mandatory approval. Replaces `create_data_explorer_query`. | Done |
| Update query | `discourse_update_query`<br>`mcp:data-explorer:write` | [#47986](https://github.com/discourse/discourse/pull/47986). Shared through `UpdateQuery.update!`. Mandatory approval. | Done |
| Delete query | `discourse_delete_query`<br>`mcp:data-explorer:write` | [#47986](https://github.com/discourse/discourse/pull/47986). Shared through `DeleteQuery.delete!`. Mandatory approval. | Done |

#### PR 14: Themes and webhooks

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List themes | `discourse_list_themes`<br>`mcp:themes:read` | [#48084](https://github.com/discourse/discourse/pull/48084). Shared through `ListThemes.list!`. Admin only. | Done |
| Get theme | `discourse_get_theme`<br>`mcp:themes:read` | [#48084](https://github.com/discourse/discourse/pull/48084). Shared through `GetTheme.read!`. Admin only. | Done |
| Create theme | `discourse_create_theme`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `CreateTheme.create!`. Admin only; private conversation; mandatory approval. | Done |
| Update theme | `discourse_update_theme`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `UpdateTheme.update!`. Admin only; private conversation; mandatory approval. | Done |
| Delete theme | `discourse_delete_theme`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `DeleteTheme.delete!`. Admin only; private conversation; mandatory approval. | Done |
| Install theme | `discourse_install_theme`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `InstallTheme.install!`. Admin only; mandatory approval; fingerprints archives; shows `run_migrations`. | Done |
| Sync remote theme | `discourse_sync_remote_theme`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `SyncRemoteTheme.sync!`. Admin only; mandatory approval; pins `expected_remote_url`; syncs placeholder children. | Done |
| Set theme code | `discourse_set_theme_code`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `SetThemeCode.set!`. Admin only; mandatory approval; keeps `expected_code_revision`. | Done |
| Upload theme asset | `discourse_upload_theme_asset`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `UploadThemeAsset.upload!`. Admin only; mandatory approval; fingerprints binary payloads. | Done |
| Update theme setting | `discourse_update_theme_setting`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `UpdateThemeSetting.update!`. Admin only; mandatory approval. | Done |
| Update theme translations | `discourse_update_theme_translations`<br>`mcp:themes:write` | [#48907](https://github.com/discourse/discourse/pull/48907). Shared through `UpdateThemeTranslations.update!`. Admin only; mandatory approval. | Done |
| List webhooks | `discourse_list_webhooks`<br>`mcp:webhooks:read` | [#48080](https://github.com/discourse/discourse/pull/48080). Shared through `ListWebhooks.list!`. Admin only. | Done |
| Get webhook | `discourse_get_webhook`<br>`mcp:webhooks:read` | [#48080](https://github.com/discourse/discourse/pull/48080). Shared through `GetWebhook.read!`. Admin only. | Done |
| List webhook deliveries | `discourse_list_webhook_events`<br>`mcp:webhooks:read` | [#48080](https://github.com/discourse/discourse/pull/48080). Shared through `ListWebhookEvents.list!`. Admin only; metadata, no bodies. | Done |
| Create webhook | `discourse_create_webhook`<br>`mcp:webhooks:write` | [#48806](https://github.com/discourse/discourse/pull/48806). Shared through `CreateWebhook.create!`. Admin only; mandatory approval; hidden from moderators; masks secret. | Done |
| Update webhook | `discourse_update_webhook`<br>`mcp:webhooks:write` | [#48806](https://github.com/discourse/discourse/pull/48806). Shared through `UpdateWebhook.update!`. Admin only; mandatory approval; hidden from moderators; masks secret. | Done |
| Delete webhook | `discourse_delete_webhook`<br>`mcp:webhooks:write` | [#48806](https://github.com/discourse/discourse/pull/48806). Shared through `DeleteWebhook.delete!`. Admin only; mandatory approval; hidden from moderators. | Done |
| Ping webhook | `discourse_ping_webhook`<br>`mcp:webhooks:write` | [#48806](https://github.com/discourse/discourse/pull/48806). Shared through `PingWebhook.ping!`. Admin only; mandatory approval; hidden from moderators. | Done |
| Redeliver webhook event | `discourse_redeliver_webhook_event`<br>`mcp:webhooks:write` | [#48806](https://github.com/discourse/discourse/pull/48806). Shared through `RedeliverWebhookEvent.redeliver!`. Admin only; mandatory approval; hidden from moderators. | Done |

#### Done: Categories (#47405)

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Get category | `discourse_get_category`<br>`mcp:categories:read` | Shared. Exactly the requester and one bot, with category management rights. | Move to `ConversationAudience` in its own PR. |
| Create category | `discourse_create_category`<br>`mcp:categories:write` | Shared. The requester acts directly or the reviewer after approval. | No change |
| Update category | `discourse_update_category`<br>`mcp:categories:write` | Shared. The requester acts directly or the reviewer after approval. | No change |
| Delete category | `discourse_delete_category`<br>`mcp:categories:write` | Shared. The requester acts directly or the reviewer after approval. | No change |

### Reference implementation map

The Agent class and the operation each MCP tool uses in [#47652 at 836cc44](https://github.com/discourse/discourse/commit/836cc44cb371b67f29a5b1d500b6f05dc5e47418). MCP tool names are the names on main. "Existing" means the Agent class is on main now. Check each operation against main before reuse.

| PR | MCP tool | Agent class | Agent on main | Operation |
| --- | --- | --- | --- | --- |
| 1 | `discourse_read_topic` | `Read` | Existing | `TopicReadQuery` |
| 1 | `discourse_read_topic_posts` | `Read` | Existing | `TopicPostSelectionQuery` |
| 1 | `discourse_read_post` | `ReadPost` | Existing | `PostReadQuery` |
| 1 (#47980) | `discourse_get_post_replies` | `GetPostReplies` | New | `GetPostReplies.read!` |
| 1 (#47974) | `discourse_list_latest_posts` | `ListLatestPosts` | New | `ListLatestPosts.list!` |
| 1 (#47920) | `discourse_get_topic_view_stats` | `GetTopicViewStats` | New | `GetTopicViewStats.read!` |
| 1 | `discourse_topic_list` | `ListTopics` | New | `TopicListingQuery` |
| 2 | `discourse_category_list` | `ListCategories` | Existing | `Category.secured` |
| 2 | `discourse_tag_list` | `ListTags` | Existing | `DiscourseTagging.visible_tags` |
| 2 | `discourse_search_tag_groups` | `SearchTagGroups` | New | `TagGroupSearch` |
| 3 | `discourse_search` | `SearchTopics` | New | `ForumSearchQuery` |
| 3 | `discourse_search_posts` | `SearchPosts` | New | `ForumSearchQuery` |
| 3 | `discourse_filter_topics` | `FilterTopics` | New | `TopicListingQuery` |
| 4 | `discourse_get_user` | `GetUser` | New | `UserProfileReadQuery` |
| 4 | `discourse_list_user_posts` | `ListUserPosts` | New | `UserProfileReadQuery` |
| 4 | `discourse_get_user_summary` | `GetUserSummary` | New | `UserProfileReadQuery` |
| 4 | `discourse_list_user_actions` | `ListUserActions` | New | `UserProfileReadQuery` |
| 4 | `discourse_list_directory_items` | `ListDirectoryItems` | New | `DirectoryItemsQuery` |
| 4 | `discourse_list_groups` | `ListGroups` | New | `GroupDirectoryQuery` |
| 4 | `discourse_get_group` | `GetGroup` | New | `GroupDirectoryQuery` |
| 4 | `discourse_list_group_members` | `ListGroupMembers` | New | `GroupDirectoryQuery` |
| 4 | `discourse_list_group_posts` | `ListGroupPosts` | New | `Group#posts_page` |
| 5 | `discourse_current_user_get` | `GetCurrentUser` | New | `User` |
| 5 | `discourse_get_draft` | `GetDraft` | New | `Draft` |
| 5 | `discourse_bookmark_list` | `ListBookmarks` | New | `BookmarkQuery` |
| 5 | `discourse_notification_list` | `ListNotifications` | New | `Notification::Feed` |
| 5 | `discourse_list_private_messages` | `ListPrivateMessages` | New | `PrivateMessageReadQuery` |
| 5 | `discourse_read_private_message` | `ReadPrivateMessage` | New | `PrivateMessageReadQuery` |
| 6 | `chat_channel_list` | `ListChatChannels` | New | `Chat::ListUserChannels` |
| 6 | `discourse_get_chat_messages` | `GetChatMessages` | New | `Chat::ListChannelMessages` |
| 6 | `discourse_calendar_event_list` | `ListEvents` | New | `DiscourseEvents::Events::Finder` |
| 6 | `discourse_documentation_index_read` | `ReadDocumentationIndex` | New | `Documentation::Index` |
| 6 | `discourse_documentation_index_list_unindexed_topics` | `ListUnindexedDocumentationTopics` | New | `UnindexedTopicsList` |
| 7 | `discourse_reply_private_message` | `ReplyPrivateMessage` | New | `PrivateMessageActions` |
| 8 | `discourse_create_topic` | `CreateTopic` | New | `NewPostManager` |
| 8 | `discourse_create_post` | `CreatePost` | New | `NewPostManager` |
| 8 | `discourse_update_post` | `EditPost` | Existing | `PostRevisor` |
| 8 | `discourse_update_topic` | `UpdateTopic` | New | `PostRevisor` |
| 8 | `discourse_post_set_deleted` | `SetPostDeleted` | New | `PostDestroyer` |
| 8 | `discourse_set_topic_pin` | `SetTopicPin` | New | `TopicStatusUpdater` |
| 8 | `discourse_set_topic_closed` | `CloseTopic` | Existing | `TopicStatusUpdater` |
| 9 | `discourse_create_private_message` | `CreatePrivateMessage` | New | `PrivateMessageActions` |
| 9 | `discourse_invite_to_private_message` | `InviteToPrivateMessage` | New | `PrivateMessageActions` |
| 9 | `discourse_save_draft` | `SaveDraft` | New | `Draft` |
| 9 | `discourse_delete_draft` | `DeleteDraft` | New | `Draft` |
| 9 | `discourse_upload_file` | `UploadFile` | New | `UploadCreator` |
| 9 | `discourse_update_user` | `UpdateUser` | New | `UserUpdater` |
| 9 | `discourse_user_status_set` | `SetUserStatus` | New | `User#update_status!` |
| 10 | `chat_message_create` | `CreateChatMessage` | New | `Chat::CreateMessage` |
| 10 | `discourse_solved_solution_set` | `MarkAsSolved` | Existing | `SolvedTopic.set_solution` |
| 10 | `discourse_reactions_post_reaction_set` | `TogglePostReaction` | New | `PostReaction::Toggle` |
| 10 | `discourse_topic_voting_vote_set` | `SetTopicVote` | New | `Vote.set_for_topic` |
| 10 | `discourse_documentation_index_patch` | `EditDocumentationIndex` | New | `IndexPatcher` |
| 11 | `discourse_get_review_queue_count` | `GetReviewQueueCount` | New | `Reviewable` |
| 11 | `discourse_list_reviewables` | `ListReviewables` | Existing | `Reviewable` |
| 11 | `discourse_list_reviewable_topics` | `ListReviewableTopics` | New | `Reviewable` |
| 11 | `discourse_get_reviewable` | `GetReviewable` | New | `Reviewable` |
| 11 | `discourse_get_user_moderation_summary` | `GetUserModerationSummary` | New | `User` |
| 11 | `discourse_get_post_revision` | `GetPostRevision` | New | `PostRevision` |
| 11 | `discourse_perform_reviewable_action` | `PerformReviewableAction` | Existing | `Reviewable` |
| 11 | `discourse_suspend_user` | `SuspendUser` | Existing | `UserModerationActions` |
| 11 | `discourse_unsuspend_user` | `UnsuspendUser` | New | `UserModerationActions` |
| 11 | `discourse_silence_user` | `SilenceUser` | Existing | `UserModerationActions` |
| 11 | `discourse_unsilence_user` | `UnsilenceUser` | New | `UserModerationActions` |
| 12 | `discourse_list_group_membership_requests` | `ListGroupMembershipRequests` | New | `GroupDirectoryQuery` |
| 12 | `discourse_create_group` | `CreateGroup` | New | `Groups::Create` |
| 12 | `discourse_update_group` | `UpdateGroup` | New | `GroupUpdater` |
| 12 | `discourse_delete_group` | `DeleteGroup` | New | `GroupDestroyer` |
| 12 | `discourse_manage_group_members` | `ManageGroupMembers` | New | `GroupMemberAdder`, `GroupMemberRemover` |
| 12 | `discourse_invite_group_members` | `InviteGroupMembers` | New | `GroupMemberAdder` |
| 12 | `discourse_manage_group_owners` | `ManageGroupOwners` | New | `GroupOwnerManager` |
| 12 | `discourse_manage_group_membership` | `ManageGroupMembership` | New | `GroupSelfMembership`, `GroupMembershipRequester` |
| 12 | `discourse_handle_group_membership_request` | `HandleGroupMembershipRequest` | New | `GroupMembershipRequestHandler` |
| 12 | `discourse_list_tag_groups` | `ListTagGroups` | New | `TagGroup` |
| 12 | `discourse_get_tag_group` | `GetTagGroup` | New | `TagGroup` |
| 12 | `discourse_create_tag_group` | `CreateTagGroup` | New | `TagGroupCreator` |
| 12 | `discourse_update_tag_group` | `UpdateTagGroup` | New | `TagGroupUpdater` |
| 12 | `discourse_delete_tag_group` | `DeleteTagGroup` | New | `TagGroupDestroyer` |
| 12 | `discourse_list_users` | `ListUserAccounts` | New | `AdminUserIndexQuery` |
| 12 | `discourse_create_user` | `CreateUserAccount` | New | `UserCreator` |
| 12 | `discourse_manage_user_activation` | `ManageUserActivation` | New | `UserActivation` |
| 13 | `discourse_list_site_settings` | `ListSiteSettings` | New | `SiteSettingAdministration` |
| 13 | `discourse_update_site_setting` | `UpdateSiteSetting` | New | `SiteSettingAdministration` |
| 13 | `discourse_list_reports` | `ListReports` | New | `Reports::ListQuery` |
| 13 | `discourse_get_report` | `GetReport` | New | `Reports::Read` |
| 13 (#47919) | `discourse_get_setup_guide` | `GetSetupGuide` | New | `GetSetupGuide.read!` |
| 13 (#47890) | `discourse_source_version` | `GetSourceVersion` | New | `SourceVersion.read!` |
| 13 (#47904) | `discourse_read_source` | `ReadSource` | New | `ReadSource.read!` |
| 13 (#47904) | `discourse_search_source` | `SearchSource` | New | `SearchSource.search!` |
| 13 (#47891) | `discourse_list_authoring_guides` | `ListAuthoringGuides` | New | `ListAuthoringGuides.list!` |
| 13 (#47891) | `discourse_read_authoring_guide` | `ReadAuthoringGuide` | New | `ReadAuthoringGuide.read!` |
| 13 (#47986) | `discourse_get_query` | `GetQuery` | New | `GetQuery.read!` |
| 13 (#47986) | `discourse_run_query` | `RunQuery` | New | `RunQuery.run!` |
| 13 (#47986) | `discourse_create_query` | `CreateQuery` | Existing (`create_data_explorer_query`) | `CreateQuery.create!` |
| 13 (#47986) | `discourse_update_query` | `UpdateQuery` | New | `UpdateQuery.update!` |
| 13 (#47986) | `discourse_delete_query` | `DeleteQuery` | New | `DeleteQuery.delete!` |
| 14 | `discourse_list_themes` | `ListThemes` | New | `ThemeAdministration` |
| 14 | `discourse_get_theme` | `GetTheme` | New | `ThemeAdministration` |
| 14 | `discourse_create_theme` | `CreateTheme` | New | `ThemeAdministration` |
| 14 | `discourse_update_theme` | `UpdateTheme` | New | `ThemeAdministration` |
| 14 | `discourse_delete_theme` | `DeleteTheme` | New | `ThemeAdministration` |
| 14 | `discourse_install_theme` | `InstallTheme` | New | `ThemeAdministration` |
| 14 | `discourse_sync_remote_theme` | `SyncRemoteTheme` | New | `ThemeAdministration` |
| 14 | `discourse_set_theme_code` | `SetThemeCode` | New | `ThemeAdministration` |
| 14 | `discourse_upload_theme_asset` | `UploadThemeAsset` | New | `ThemeAdministration` |
| 14 | `discourse_update_theme_setting` | `UpdateThemeSetting` | New | `ThemeAdministration` |
| 14 | `discourse_update_theme_translations` | `UpdateThemeTranslations` | New | `ThemeAdministration` |
| 14 | `discourse_list_webhooks` | `ListWebhooks` | New | `WebHookAdministration` |
| 14 | `discourse_get_webhook` | `GetWebhook` | New | `WebHookAdministration` |
| 14 | `discourse_list_webhook_events` | `ListWebhookDeliveries` | New | `WebHookAdministration` |
| 14 | `discourse_create_webhook` | `CreateWebhook` | New | `WebHookAdministration` |
| 14 | `discourse_update_webhook` | `UpdateWebhook` | New | `WebHookAdministration` |
| 14 | `discourse_delete_webhook` | `DeleteWebhook` | New | `WebHookAdministration` |
| 14 | `discourse_ping_webhook` | `PingWebhook` | New | `WebHookAdministration` |
| 14 | `discourse_redeliver_webhook_event` | `RedeliverWebhookEvent` | New | `WebHookAdministration` |
| Done | `discourse_get_category` | `GetCategory` | Existing | `CategorySettings` |
| Done | `discourse_create_category` | `CreateCategory` | Existing | `CategoryCreator` |
| Done | `discourse_update_category` | `EditCategory` | Existing | `CategoryUpdater` |
| Done | `discourse_delete_category` | `DeleteCategory` | Existing | `CategoryDestroyer` |

