# MCP tool and AI Agent tool parity

## 1. Problem and intended outcome

An administrator can give an external MCP client access to Discourse operations that are missing from an AI Agent’s Manage tools list. Where both entry points already support an operation, separate implementations can disagree about which records to return or what a write does.

Give administrators a local Agent tool for each applicable operation in Discourse’s own `/mcp` catalog. Both callers should run the same Ruby query or action. An administrator can then enable a tool without connecting the site to its own MCP endpoint, granting a second OAuth token or making a network request back to the same application.

If we start again, I would ship topic and post reads first. I would use the existing category tools as a reference and add approval infrastructure only when a concrete write needs it. Each PR should leave a usable feature on `main`.

This plan uses [PR #47652](https://github.com/discourse/discourse/pull/47652) as a reference implementation. The appendix describes [that snapshot](https://github.com/discourse/discourse/commit/836cc44cb371b67f29a5b1d500b6f05dc5e47418) against [its main parent](https://github.com/discourse/discourse/commit/5c663932dbd3592a3c63b4dba65880060e8b176f). The proposed batches and policy choices below are recommendations for a fresh implementation.

## 2. What parity means and what remains different

For the same effective user, audience, inputs and permissions, both entry points should return the same facts or make the same change. If they differ, record the reason and test the difference.

| Concern | MCP | AI Agent |
| --- | --- | --- |
| Availability | Site exposure, plugin availability and OAuth scopes | Enabled plugins, selected tools, Configure options and conversation context |
| Identity | The OAuth user’s Guardian | The requester’s Guardian, an anonymous Guardian for public reads, or an authorized reviewer for designated staff actions |
| Business rules | The shared operation controls visibility, ordering, limits and mutations | The same operation receives the effective Guardian |
| Inputs | Published tool schema and JSON-RPC validation | Provider-compatible definitions and validation before invocation or approval |
| Results | Existing structured results, text and protocol errors | Evidence that fits the model context, with sensitive fields omitted and useful retry instructions |
| Confirmation | The MCP tool’s own confirmation and scope requirements | Mandatory or configured human approval where applicable |

A workflow can call an eligible Agent tool with its workflow actor. The reference implementation limits built-ins to Time, List categories, List users, Random picker, List tags, Search, Read and Read post. Adding a tool to Manage tools does not add it to this list.

For example, List categories uses `Category.secured(request_context.guardian)` for MCP and `Category.secured(Guardian.new)` for the Agent. The latter returns public categories even when a workflow supplies an authenticated actor. MCP orders up to 500 categories by position and ID. The Agent returns up to 100 rows with column labels. Sharing this scope preserves those separate contracts.

## 3. Architecture and design decisions

### Where the code belongs

- Keep the MCP server responsible for exposure, scopes, argument parsing and MCP serialization. Keep selection, Configure options, audience checks, approval and model output in Discourse AI.
- Start with an existing model scope or action. `Category.secured` already expresses the rule for category visibility. A wrapper that only forwards the Guardian adds no business rule.
- Extract a plain Ruby operation when callers would otherwise duplicate a decision. For example, `TopicReadQuery` can own topic visibility, secured post selection, ordering and the extra row used to detect another page. Keep transport objects and plugin translation keys out of core.
- Let the owning plugin register its adapters and supply its operation. Check availability again when a saved call runs. Core MCP must work with Discourse AI disabled.
- Reuse a schema when the accepted inputs match. For a new shared contract, put the definition beside the operation or in its owning plugin. Convert it to each provider’s supported format at the boundary. The reference PR also imports some MCP schema constants directly, including the one for Get category.
- Remove the old Agent implementation in the same PR that switches both callers, once the tests cover the behaviour existing callers rely on. Retain a thin adapter for each response format.

### Who can act and who can see the result

The bot generates a reply. The requester supplies the authority for a personal write. The reviewer decides whether the proposal can proceed. A moderation tool can explicitly require the reviewer’s own authority. Record these roles separately. A person’s permission to read a record does not automatically extend to everyone who can see the bot’s reply.

### Proposed merge order

| PR | Deliverable | Reason for the boundary |
| --- | --- | --- |
| 1 | Extend Read and Read post. Cover topic pages, selected posts and both exact-post locators. | Prove the query, Guardian, compatibility and response rules with existing tool selections. |
| 2 | Add topic and post search, listings, replies, recent posts, view statistics, category and tag reads, events and documentation reads. | Reuse the forum read policy and check ranking and pagination together. |
| 3 | Add private messages, drafts, bookmarks, notifications, profile, group, Chat and staff reads. | Establish the audience rules for personal and staff data before enabling writes. |
| 4 | Add requester attribution, review visibility and replay checks with one complete PM reply action. | Exercise approval, rejection and safe continuation end to end. |
| 5 | Add forum, personal and Chat writes, uploads, voting, reactions, solutions and documentation edits. | Reuse the approval path. Check the resulting records and ordinary browser behaviour. |
| 6 | Add moderation, group, category, tag-group and account administration. | Review staff authority, target identity and privilege grants together. |
| 7 | Add settings, reports, setup and source tools, Data Explorer, themes and webhooks. | Isolate administrator access and background work that can affect external systems. |

Split a shared prerequisite out when it changes existing browser behaviour or requires a separate rollout. For example, a webhook reservation needs its own retry and recovery tests. An unrelated browser defect can ship independently. Keep tool discovery, token benchmarking and the Manage tools layout outside this plan.

## 4. Worked examples

### Read a page of a topic

Use a topic with posts 1 through 4. Post 2 is a staff whisper. A regular member asks for two posts starting at 1. With the same visible records, both paths should return posts 1 and 3 and indicate that post 4 remains. A caller can continue at 4. The hidden row consumes no page slot.

| Step | MCP | Agent or eligible workflow |
| --- | --- | --- |
| Dispatch | `DiscourseMcp::Server#call_tool(params)` checks catalog policy, scopes and schema. | `DiscourseAi::Agents::Bot#invoke_tool(tool, context, &update_blk)` invokes the selected tool. A workflow enters through `WorkflowTool#invoke(arguments, actor:, llm: nil)`. |
| Adapter | `DiscourseMcp::Tools::GetTopic.call(arguments:, request_context:)` uses `request_context.guardian`. | `DiscourseAi::Agents::Tools::Read#invoke` resolves the configured read Guardian. The workflow creates a `BotContext` with `user: actor, guardian: actor.guardian`. |
| Target check | For a PM, check the additional read scope. | For a paged PM read, check the conversation audience and the requester’s target membership. |
| Return | Serialize topic fields, posts and page metadata. | Format bounded post evidence for the model. Preserve the existing unpaged call shape. |

Both adapters call this Ruby method. The block lets each adapter apply its target-specific policy before the query loads posts.

```ruby
TopicReadQuery.call(
  topic_id: 42,
  guardian: guardian,
  limit: 2,
  start_post_number: 1
) do |topic|
  # the caller checks its PM policy here
end
```

The query uses `Post.secured(guardian)`, orders by post number and fetches one extra visible row. The alternative selection modes use `TopicPostSelectionQuery`. Exact post reads use `PostReadQuery`.

[Shared topic query](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/lib/topic_read_query.rb#L10) · [Agent Read](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/plugins/discourse-ai/lib/agents/tools/read.rb#L137)

### Approve a reply to a private message

A staff member asks the Agent in a private conversation to reply to a different PM. The source conversation controls who can review the request and receive the follow-up. The destination PM controls who will receive the text.

1. `ReplyPrivateMessage#validation_error` checks the requester, optional author, destination access, posting permission and selected parent. The reference tool requires the staff requester to approve this personal action.
2. The Agent stores the proposed text, destination, parent identity and current recipient and group IDs. The reviewer must be able to inspect the outgoing message. A Chat notice links to the full proposal when an inline preview is unsuitable.
3. `ReviewableAiToolAction#perform_approve(performed_by, args)` verifies the human reviewer and source access. It restores the requester’s context and checks the current Agent, tool selection and options. Rejection ends the proposal without posting.
4. The tool calls the shared operation below. Under the posting lock, it checks current membership, permission, the selected parent and any new recipients. An expanded audience requires a new proposal.
5. Record the outcome before starting the follow-up. `Jobs::ResumeAiToolApproval` rechecks the source audience. A cancelled or failed follow-up must never repeat the write.

```ruby
PrivateMessageActions.reply!(
  guardian: requester.guardian,
  topic: destination,
  raw: proposed_text,
  reply_to_post_number: 3,
  requester_only: true
) do |parent, current_topic|
  ensure_reply_parent!(parent, requester.guardian)
  ensure_approval_audience!(current_topic)
end
```

The MCP adapter requires `Scopes::PRIVATE_MESSAGES_WRITE`, verifies the optional author and calls the same operation with `request_context.guardian`. It uses the default `requester_only: false` and returns the new post identifiers directly. The Agent’s approval record belongs to the Agent path.

[PM operation](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/app/services/private_message_actions.rb#L61) · [Agent PM reply](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/plugins/discourse-ai/lib/agents/tools/reply_private_message.rb#L46) · [MCP PM reply](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/lib/discourse_mcp/tools/private_messages.rb#L227)

## 5. Coverage and compatibility

The [catalog map](#catalog-map) tracks the reference implementation by capability. Count each registration once, even if it has an alias. Check the actual catalog for each enabled plugin and site configuration before claiming full parity.

Use verb–noun labels in Manage tools. Prefer `discourse_<verb>_<noun>` for new matching contracts. Track the saved Agent selector, model function name and MCP identifier separately. For example, the existing `Read` class emits `read` and accepts `discourse_read_topic` as a legacy name.

- Resolve an exact current name before a legacy alias. Test old workflow references, historical model calls, custom tools and explicit remote selections. An alias must not hide a different selected tool.
- Keep the same MCP exposure policy for both names. Publish canonical metadata for older clients and avoid duplicate entries in Manage tools.
- Use aliases when a name changes and the arguments still mean the same thing. No data migration is needed for those names. If stored data cannot identify the intended tool, provide a repair path before enforcing new validation on unrelated saves.
- Preserve Configure options and existing approval choices. If a pending approval lacks an immutable target required for safe execution, explain how to reject and recreate it. Never infer the target from a recycled username.

## 6. Risks, verification and outstanding decisions

### What to verify for each batch

| Risk | Acceptance check |
| --- | --- |
| Different facts or paging | Use the same fixtures through MCP dispatch and the Agent’s selected tool. Compare visible IDs, order, cursors, errors and state changes. Assert each response format separately. |
| Excess visibility | Exercise anonymous and login-required sites, private categories, shared drafts, whispers, deleted posts, PM membership and Chat scopes. Test the same target from a shared and a private conversation. |
| Wrong actor or stale approval | Change access, target identity, audience or tool configuration before approval. Check the author, reviewer, resulting records and the rejected path. |
| Duplicate effects | Simulate rollback and interrupted jobs. Verify that a retry cannot repeat an approved write and that uncertain external delivery remains visible to staff. |
| Regression outside Agents | Run core MCP with AI disabled, then the relevant plugin and browser tests. Check existing browser drafts, notifications and ordinary posting where shared code changed. |
| Broken wiring | Select the tool in Manage tools, use a live PM, inspect the recorded call and check the reply. Repeat a supported read through a workflow. |

The reference merge passed 1,684 core, 1,595 plugin and 14 browser examples locally. Those totals cover the suites run on that revision. A live PM, provider-specific requests and production-scale timings need separate evidence. Record the revision, fixture, result and any skipped checks for each new batch.

Treat a reproducible regression, incorrect attribution, unintended disclosure or a credible path to data loss as a release blocker for the affected operation. For a performance concern, record the workload, query count and timing before changing the design. Track inherited issues separately when the new feature does not depend on them.

### Decisions to settle before the affected batch

| Question | Reference behaviour | Recommended starting policy |
| --- | --- | --- |
| Who can read a target PM? | Older selectors can use administrator visibility. Newer selectors require membership. | Require membership for every Agent locator. Document the change for existing administrators. |
| What does Hot mean? | Agent Hot uses native Hot. MCP Hot returns daily Top. | Keep the published MCP behaviour until clients have a documented transition to native Hot. |
| Should Chat reads mark a channel viewed? | MCP tracks views. Agent reads leave them alone. | Make both reads side-effect-free after reviewing existing MCP client expectations. |
| Which group additions need approval? | The reference checks trust grants, categories, MCP scopes and tag permissions. | Require approval for all membership grants, including approval of pending requests. This also covers permissions granted through site settings. |
| Which changes belong in core? | The reference includes changes to browser posting, drafts, notifications and webhook recovery. | Require a concrete shared rule and a regression test for each change to an existing browser path. |

## 7. Appendix

The following inventory and diagrams describe the reference PR. The deployment and component views show the shared application. Workflow eligibility and approval policy still depend on the selected tool.

### Feature inventory

#### Forum and personal tools

1. Topic and post reads. Extends the existing `Read` and `ReadPost` tools with paged topic reads, selected posts, and exact post IDs. Adds reply lookup, recent posts, and topic view statistics. Shared queries apply visibility and paging rules.
2. Topic listings and search. Adds topic listings, filtered listings, and separate topic and post search. The existing Agent Search uses the conversation’s read boundary. Agent Hot uses native hot ranking, while MCP retains daily-top ranking for its existing Hot option.
3. Topic and post writes. Adds topic creation, replies, metadata updates, pinning, and post deletion and recovery. Existing edit and close tools use the shared write paths. These paths recheck access at the mutation boundary and apply the relevant rate limits, concurrency controls, and approval rules.
4. Categories. Updates the existing category detail and write tools to use shared category operations. Permission labels and subcategory counts follow the requester’s visibility. Delete approvals bind the category’s expected name.
5. Tags and tag groups. Updates the existing tag listing and adds tag-group search, listing, detail, creation, updates, and deletion. The operations honor tagging availability and group visibility.
6. Private messages. Adds mailbox listing, conversation reads, PM creation, replies, and invitations. Agent PM writes use the requester’s identity. Approvals bind recipients or the destination audience, and the dedicated PM reply tool applies mandatory approval.
7. Drafts. Adds read, save, and discard tools for the requester’s drafts. The shared draft path checks sequence numbers, protects concurrent saves, and distinguishes forum drafts from PM drafts for scope checks.
8. Bookmarks and notifications. Adds both readers to Agents and shares their selection rules with MCP. The adapters apply their own PM and Chat access policies, including checks for notification references to private or restricted review items.
9. Profiles and uploads. Adds current-user and profile reads, summaries, activity, posts, the user directory, profile updates, status changes, and file uploads. Shared code applies profile visibility and requester ownership rules.
10. Account administration. Adds staff account search, account creation, and activation or deactivation. Account creation includes an email password-setup path, and activation approvals bind the account ID.

#### Moderation and site administration

11. Moderation reads and actions. Adds queue counts, reviewable details, reviewable-topic listings, user moderation summaries, and post revisions. Updates the existing queue listing and action tools to respect conversation and automation boundaries. Agent moderation output filters sensitive signup and email data.
12. User restrictions. Shares the suspend and silence operations and adds unsuspend and unsilence. Approvals bind the target account, and clearing a restriction checks the approved sanction state.
13. Groups. Adds group browsing, roster and post reads, creation, updates, deletion, invitations, member and owner management, and membership requests and decisions. Both membership-grant paths use the shared privilege check for trust levels, category access, MCP scopes, and restricted tags.
14. Site settings and reports. Adds setting listing and updates, plus report listing and reads. Agent setting changes check for credentials and honor the existing plugin veto. Scheduled reports constrain what selected tools can read or act on for the report audience.
15. Webhooks. Adds webhook listing, detail, delivery history, creation, updates, deletion, ping, and redelivery. Redelivery shares a reservation across MCP, approval jobs, and the admin UI. The UI reports the delivery outcome, including when it is uncertain.
16. Themes. Adds theme listing and detail, creation, updates, deletion, installation, remote sync, and updates to code, assets, settings, and translations. Approved remote installs and syncs execute in a background job, with execution status recorded separately from the approval decision.
17. Setup and repository assistance. Adds the setup guide, source version, source reads and search, and authoring guide listing and reads. Repository access and working-tree mode are checked at the Agent entry point.

#### Bundled plugins

18. Chat. Adds channel listing, message reads, and message creation. Centered reads honor page size, and tool-created messages preserve composer drafts. MCP retains its existing view tracking, while the Agent reader leaves view state alone.
19. Data Explorer and Documentation. Adds saved-query details, execution, creation, updates, and deletion through the Agent tools. Adds Documentation index reads, unindexed-topic listing, and index edits when the plugin and editor are enabled.
20. Events, Solved, Reactions, and Topic Voting. Adds upcoming events, reaction toggles, and topic voting. The existing Mark as solved tool shares its operation with MCP. The corresponding plugins still control availability and permissions.

#### Tool configuration and execution

21. Manage tools and compatibility. Registers the new tools for Agent selection and adds the new topic readers to the existing topic group. Renamed MCP tools publish aliases tied to the same exposure policy. Agent history, workflows, and saved remote selections can resolve legacy names. Tool-name validation checks for collisions with custom functions.
22. Model tool definitions. Passes structured schemas through the Agent runtime and adapts them for native Gemini, Cohere, and XML tool calls. Enlarges the set of tools that can use structured arguments while retaining their own result and error formats.
23. Approval identity and replay. The approval records who requested the action and who decided it. Requester-owned writes replay as the requester, while tools that require a moderator decision retain that authority model. Replay rechecks current configuration, permissions, source visibility, and any target or audience bound by the proposal.
24. Approval presentation and recovery. Updates forum and Chat approval notices, routes sensitive or oversized proposals to the review queue, and reconciles resolved Chat cards. Tracks approval, execution, and Agent continuation separately so continuation recovery can run without repeating the approved action.
25. Reply and streaming privacy. Rechecks the live audience before protected tool calls and before publishing or saving protected output. This covers ordinary replies as well as approval continuations, including changes to PM readers or conversation type.

### C4 diagrams

#### 1. System context

![C4 system context for Discourse MCP and AI Agents](docs/images/mcp-tools-aiagent-tools/47652-c4-context.png)

#### 2. Containers

![C4 containers showing the Discourse web client, Rails application, Sidekiq, Redis, and PostgreSQL](docs/images/mcp-tools-aiagent-tools/47652-c4-containers.png)

#### 3. Tool execution components

![C4 components showing MCP, AI Agent, and workflow paths converging on shared Ruby operations](docs/images/mcp-tools-aiagent-tools/47652-c4-components.png)

### Catalog map

At the reference commit, the source registers 104 core tools and 15 bundled plugin tools. The 19 legacy MCP names below point to the same registrations. Site settings, installed plugins, exposure policies and scopes determine the list a client sees.

The first column omits the `discourse_` prefix. Existing means the Agent class was already present on the base revision. New means the reference PR adds it. The map identifies the code paths. Section 6 describes verification separately. One Agent class can support multiple MCP operations.

| MCP identifier | Agent class | Agent on this PR | Operation or model |
| --- | --- | --- | --- |
| `get_source_version` | `GetSourceVersion` | New | `RepositorySource` |
| `read_source` | `ReadSource` | New | `RepositorySource` |
| `search_source` | `SearchSource` | New | `RepositorySource` |
| `get_setup_guide` | `GetSetupGuide` | New | `SiteSetupGuide` |
| `list_authoring_guides` | `ListAuthoringGuides` | New | `AuthoringGuides` |
| `read_authoring_guide` | `ReadAuthoringGuide` | New | `AuthoringGuides` |
| `list_reports` | `ListReports` | New | `Reports::ListQuery` |
| `get_report` | `GetReport` | New | `Reports::Read` |
| `list_webhooks` | `ListWebhooks` | New | `WebHookAdministration` |
| `get_webhook` | `GetWebhook` | New | `WebHookAdministration` |
| `list_webhook_events` | `ListWebhookDeliveries` | New | `WebHookAdministration` |
| `create_webhook` | `CreateWebhook` | New | `WebHookAdministration` |
| `update_webhook` | `UpdateWebhook` | New | `WebHookAdministration` |
| `delete_webhook` | `DeleteWebhook` | New | `WebHookAdministration` |
| `ping_webhook` | `PingWebhook` | New | `WebHookAdministration` |
| `redeliver_webhook_event` | `RedeliverWebhookEvent` | New | `WebHookAdministration` |
| `search_tag_groups` | `SearchTagGroups` | New | `TagGroupSearch` |
| `list_tag_groups` | `ListTagGroups` | New | `TagGroup` |
| `get_tag_group` | `GetTagGroup` | New | `TagGroup` |
| `create_tag_group` | `CreateTagGroup` | New | `TagGroupCreator` |
| `update_tag_group` | `UpdateTagGroup` | New | `TagGroupUpdater` |
| `delete_tag_group` | `DeleteTagGroup` | New | `TagGroupDestroyer` |
| `get_category` | `GetCategory` | Existing | `CategorySettings` |
| `create_category` | `CreateCategory` | Existing | `CategoryCreator` |
| `update_category` | `EditCategory` | Existing | `CategoryUpdater` |
| `delete_category` | `DeleteCategory` | Existing | `CategoryDestroyer` |
| `get_current_user` | `GetCurrentUser` | New | `User` |
| `search_topics` | `SearchTopics` | New | `ForumSearchQuery` |
| `filter_topics` | `FilterTopics` | New | `TopicListingQuery` |
| `search_posts` | `SearchPosts` | New | `ForumSearchQuery` |
| `read_topic_posts` | `Read` | Existing | `TopicPostSelectionQuery` |
| `get_post_replies` | `GetPostReplies` | New | `PostRepliesQuery` |
| `list_latest_posts` | `ListLatestPosts` | New | `LatestPostsQuery` |
| `get_topic_view_stats` | `GetTopicViewStats` | New | `TopicViewStatsQuery` |
| `list_directory_items` | `ListDirectoryItems` | New | `DirectoryItemsQuery` |
| `read_topic` | `Read` | Existing | `TopicReadQuery` |
| `read_post` | `ReadPost` | Existing | `PostReadQuery` |
| `list_topics` | `ListTopics` | New | `TopicListingQuery` |
| `list_categories` | `ListCategories` | Existing | `Category.secured` |
| `list_tags` | `ListTags` | Existing | `DiscourseTagging.visible_tags` |
| `get_user` | `GetUser` | New | `UserProfileReadQuery` |
| `list_user_posts` | `ListUserPosts` | New | `UserProfileReadQuery` |
| `get_user_summary` | `GetUserSummary` | New | `UserProfileReadQuery` |
| `list_user_actions` | `ListUserActions` | New | `UserProfileReadQuery` |
| `get_draft` | `GetDraft` | New | `Draft` |
| `list_bookmarks` | `ListBookmarks` | New | `BookmarkQuery` |
| `list_notifications` | `ListNotifications` | New | `Notification::Feed` |
| `list_private_messages` | `ListPrivateMessages` | New | `PrivateMessageReadQuery` |
| `read_private_message` | `ReadPrivateMessage` | New | `PrivateMessageReadQuery` |
| `create_topic` | `CreateTopic` | New | `NewPostManager` |
| `create_post` | `CreatePost` | New | `NewPostManager` |
| `update_post` | `EditPost` | Existing | `PostRevisor` |
| `update_topic` | `UpdateTopic` | New | `PostRevisor` |
| `update_user` | `UpdateUser` | New | `UserUpdater` |
| `upload_file` | `UploadFile` | New | `UploadCreator` |
| `create_private_message` | `CreatePrivateMessage` | New | `PrivateMessageActions` |
| `reply_private_message` | `ReplyPrivateMessage` | New | `PrivateMessageActions` |
| `invite_to_private_message` | `InviteToPrivateMessage` | New | `PrivateMessageActions` |
| `set_post_deleted` | `SetPostDeleted` | New | `PostDestroyer` |
| `save_draft` | `SaveDraft` | New | `Draft` |
| `delete_draft` | `DeleteDraft` | New | `Draft` |
| `set_user_status` | `SetUserStatus` | New | `User#update_status!` |
| `set_topic_pin` | `SetTopicPin` | New | `TopicStatusUpdater` |
| `set_topic_closed` | `CloseTopic` | Existing | `TopicStatusUpdater` |
| `get_review_queue_count` | `GetReviewQueueCount` | New | `Reviewable` |
| `list_reviewables` | `ListReviewables` | Existing | `Reviewable` |
| `list_reviewable_topics` | `ListReviewableTopics` | New | `Reviewable` |
| `get_reviewable` | `GetReviewable` | New | `Reviewable` |
| `get_user_moderation_summary` | `GetUserModerationSummary` | New | `User` |
| `get_post_revision` | `GetPostRevision` | New | `PostRevision` |
| `perform_reviewable_action` | `PerformReviewableAction` | Existing | `Reviewable` |
| `list_site_settings` | `ListSiteSettings` | New | `SiteSettingAdministration` |
| `update_site_setting` | `UpdateSiteSetting` | New | `SiteSettingAdministration` |
| `set_theme_code` | `SetThemeCode` | New | `ThemeAdministration` |
| `get_theme` | `GetTheme` | New | `ThemeAdministration` |
| `create_theme` | `CreateTheme` | New | `ThemeAdministration` |
| `update_theme` | `UpdateTheme` | New | `ThemeAdministration` |
| `list_themes` | `ListThemes` | New | `ThemeAdministration` |
| `delete_theme` | `DeleteTheme` | New | `ThemeAdministration` |
| `install_theme` | `InstallTheme` | New | `ThemeAdministration` |
| `sync_remote_theme` | `SyncRemoteTheme` | New | `ThemeAdministration` |
| `upload_theme_asset` | `UploadThemeAsset` | New | `ThemeAdministration` |
| `update_theme_setting` | `UpdateThemeSetting` | New | `ThemeAdministration` |
| `update_theme_translations` | `UpdateThemeTranslations` | New | `ThemeAdministration` |
| `list_groups` | `ListGroups` | New | `GroupDirectoryQuery` |
| `get_group` | `GetGroup` | New | `GroupDirectoryQuery` |
| `list_group_members` | `ListGroupMembers` | New | `GroupDirectoryQuery` |
| `list_group_membership_requests` | `ListGroupMembershipRequests` | New | `GroupDirectoryQuery` |
| `create_group` | `CreateGroup` | New | `Groups::Create` |
| `update_group` | `UpdateGroup` | New | `GroupUpdater` |
| `delete_group` | `DeleteGroup` | New | `GroupDestroyer` |
| `manage_group_members` | `ManageGroupMembers` | New | `GroupMemberAdder/GroupMemberRemover` |
| `invite_group_members` | `InviteGroupMembers` | New | `GroupMemberAdder` |
| `manage_group_owners` | `ManageGroupOwners` | New | `GroupOwnerManager` |
| `manage_group_membership` | `ManageGroupMembership` | New | `GroupSelfMembership/GroupMembershipRequester` |
| `handle_group_membership_request` | `HandleGroupMembershipRequest` | New | `GroupMembershipRequestHandler` |
| `list_group_posts` | `ListGroupPosts` | New | `Group#posts_page` |
| `list_users` | `ListUserAccounts` | New | `AdminUserIndexQuery` |
| `create_user` | `CreateUserAccount` | New | `UserCreator` |
| `manage_user_activation` | `ManageUserActivation` | New | `UserActivation` |
| `suspend_user` | `SuspendUser` | Existing | `UserModerationActions` |
| `unsuspend_user` | `UnsuspendUser` | New | `UserModerationActions` |
| `silence_user` | `SilenceUser` | Existing | `UserModerationActions` |
| `unsilence_user` | `UnsilenceUser` | New | `UserModerationActions` |
| `list_chat_channels` | `ListChatChannels` | New | `Chat::ListUserChannels` |
| `get_chat_messages` | `GetChatMessages` | New | `Chat::ListChannelMessages` |
| `create_chat_message` | `CreateChatMessage` | New | `Chat::CreateMessage` |
| `list_events` | `ListEvents` | New | `DiscourseEvents::Events::Finder` |
| `set_accepted_solution` | `MarkAsSolved` | Existing | `SolvedTopic.set_solution` |
| `toggle_post_reaction` | `TogglePostReaction` | New | `PostReaction::Toggle` |
| `set_topic_vote` | `SetTopicVote` | New | `Vote.set_for_topic` |
| `read_documentation_index` | `ReadDocumentationIndex` | New | `Documentation::Index` |
| `list_unindexed_documentation_topics` | `ListUnindexedDocumentationTopics` | New | `UnindexedTopicsList` |
| `edit_documentation_index` | `EditDocumentationIndex` | New | `IndexPatcher` |
| `get_query` | `GetQuery` | New | `QueryOperations` |
| `run_query` | `RunQuery` | New | `QueryOperations` |
| `create_query` | `CreateSavedQuery` | New | `QueryOperations` |
| `update_query` | `UpdateQuery` | New | `QueryOperations` |
| `delete_query` | `DeleteQuery` | New | `QueryOperations` |

### MCP aliases

| Prior identifier | Canonical identifier |
| --- | --- |
| `discourse_source_version` | `discourse_get_source_version` |
| `discourse_current_user_get` | `discourse_get_current_user` |
| `discourse_search` | `discourse_search_topics` |
| `discourse_topic_list` | `discourse_list_topics` |
| `discourse_category_list` | `discourse_list_categories` |
| `discourse_tag_list` | `discourse_list_tags` |
| `discourse_bookmark_list` | `discourse_list_bookmarks` |
| `discourse_notification_list` | `discourse_list_notifications` |
| `discourse_post_set_deleted` | `discourse_set_post_deleted` |
| `discourse_user_status_set` | `discourse_set_user_status` |
| `chat_channel_list` | `discourse_list_chat_channels` |
| `chat_message_create` | `discourse_create_chat_message` |
| `discourse_calendar_event_list` | `discourse_list_events` |
| `discourse_solved_solution_set` | `discourse_set_accepted_solution` |
| `discourse_reactions_post_reaction_set` | `discourse_toggle_post_reaction` |
| `discourse_topic_voting_vote_set` | `discourse_set_topic_vote` |
| `discourse_documentation_index_read` | `discourse_read_documentation_index` |
| `discourse_documentation_index_list_unindexed_topics` | `discourse_list_unindexed_documentation_topics` |
| `discourse_documentation_index_patch` | `discourse_edit_documentation_index` |
