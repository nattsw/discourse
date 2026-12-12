# MCP tool and AI Agent tool parity

PR #47652 gives AI Agents local access to Discourse operations that were already available through `/mcp`. The MCP and Agent adapters share Ruby queries and services. Each adapter still controls its own permissions, arguments, and response format. This write-up compares the pushed merge commit `836cc44` with its `main` parent `5c66393`. The diff covers 428 files, including tests. [PR #47652](https://github.com/discourse/discourse/pull/47652)

## C4 architecture

### 1. System context

![C4 system context for Discourse MCP and AI Agents](docs/images/mcp-tools-aiagent-tools/47652-c4-context.png)

### 2. Containers

![C4 containers showing the Discourse web client, Rails application, Sidekiq, Redis, and PostgreSQL](docs/images/mcp-tools-aiagent-tools/47652-c4-containers.png)

### 3. Tool execution components

![C4 components showing MCP, AI Agent, and workflow paths converging on shared Ruby operations](docs/images/mcp-tools-aiagent-tools/47652-c4-components.png)

List categories shows what sharing means here. The MCP adapter calls `Category.secured(request_context.guardian)` as the OAuth user. The Agent adapter calls `Category.secured(Guardian.new)` with anonymous visibility. A workflow passes its actor and the actor’s Guardian into the Agent adapter, but this particular tool still uses its anonymous Guardian. Both paths use the same visibility operation and keep their own row limits and output format. [MCP adapter](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/lib/discourse_mcp/tools/topic_reads.rb#L364) · [Agent adapter](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/plugins/discourse-ai/lib/agents/tools/list_categories.rb#L27) · [Workflow adapter](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/plugins/discourse-ai/lib/agents/workflow_tool.rb#L99)

## Feature inventory

### Forum and personal tools

1. Topic and post reads. Extends the existing `Read` and `ReadPost` tools with paged topic reads, selected posts, and exact post IDs. Adds reply lookup, recent posts, and topic view statistics. Shared queries apply visibility and paging rules.
2. Topic listings and search. Adds topic listings, filtered listings, and separate topic and post search. The existing Agent Search uses the conversation’s read boundary. Agent Hot uses native hot ranking, while MCP retains daily-top ranking for its existing Hot option.
3. Topic and post writes. Adds topic creation, replies, metadata updates, pinning, and post deletion and recovery. Existing edit and close tools use the shared write paths. These paths recheck access at the mutation boundary and apply the relevant rate limits, concurrency controls, and approval rules.
4. Categories. Extends the existing category tools with a dedicated detail read and shared category write operations. Permission labels and subcategory counts follow the requester’s visibility. Delete approvals bind the category’s expected name.
5. Tags and tag groups. Adds tag listing and tag-group search, listing, detail, creation, updates, and deletion. The operations honor tagging availability and group visibility.
6. Private messages. Adds mailbox listing, conversation reads, PM creation, replies, and invitations. Agent PM writes use the requester’s identity. Approvals bind recipients or the destination audience, and the dedicated PM reply tool applies mandatory approval.
7. Drafts. Adds read, save, and discard tools for the requester’s drafts. The shared draft path checks sequence numbers, protects concurrent saves, and distinguishes forum drafts from PM drafts for scope checks.
8. Bookmarks and notifications. Adds both readers to Agents and shares their selection rules with MCP. The adapters apply their own PM and Chat access policies, including checks for notification references to private or restricted review items.
9. Profiles and uploads. Adds current-user and profile reads, summaries, activity, posts, the user directory, profile updates, status changes, and file uploads. Shared code applies profile visibility and requester ownership rules.
10. Account administration. Adds staff account search, account creation, and activation or deactivation. Account creation includes an email password-setup path, and activation approvals bind the account ID.

### Moderation and site administration

11. Moderation reads and actions. Adds queue counts, reviewable details, reviewable-topic listings, user moderation summaries, and post revisions. Updates the existing queue listing and action tools to respect conversation and automation boundaries. Agent moderation output filters sensitive signup and email data.
12. User restrictions. Shares the suspend and silence operations and adds unsuspend and unsilence. Approvals bind the target account, and clearing a restriction checks the approved sanction state.
13. Groups. Adds group browsing, roster and post reads, creation, updates, deletion, invitations, member and owner management, and membership requests and decisions. Both membership-grant paths use the shared privilege check for trust levels, category access, MCP scopes, and restricted tags.
14. Site settings and reports. Adds setting listing and updates, plus report listing and reads. Agent setting changes check for credentials and honor the existing plugin veto. Scheduled reports constrain what selected tools can read or act on for the report audience.
15. Webhooks. Adds webhook listing, detail, delivery history, creation, updates, deletion, ping, and redelivery. Redelivery shares a reservation across MCP, approval jobs, and the admin UI. The UI reports the delivery outcome, including when it is uncertain.
16. Themes. Adds theme listing and detail, creation, updates, deletion, installation, remote sync, and updates to code, assets, settings, and translations. Approved remote installs and syncs execute in a background job, with execution status recorded separately from the approval decision.
17. Setup and repository assistance. Adds the setup guide, source version, source reads and search, and authoring guide listing and reads. Repository access and working-tree mode are checked at the Agent entry point.

### Bundled plugins

18. Chat. Adds channel listing, message reads, and message creation. Centered reads honor page size, and tool-created messages preserve composer drafts. MCP retains its existing view tracking, while the Agent reader leaves view state alone.
19. Data Explorer and Documentation. Adds saved-query details, execution, creation, updates, and deletion through the Agent tools. Adds Documentation index reads, unindexed-topic listing, and index edits when the plugin and editor are enabled.
20. Events, Solved, Reactions, and Topic Voting. Adds upcoming events, reaction toggles, and topic voting. The existing Mark as solved tool shares its operation with MCP. The corresponding plugins still control availability and permissions.

### Tool configuration and execution

21. Manage tools and compatibility. Registers the new tools for Agent selection and adds the new topic readers to the existing topic group. Renamed MCP tools publish aliases tied to the same exposure policy. Agent history, workflows, and saved remote selections can resolve legacy names. Tool-name validation checks for collisions with custom functions.
22. Model tool definitions. Passes structured schemas through the Agent runtime and adapts them for native Gemini, Cohere, and XML tool calls. Enlarges the set of tools that can use structured arguments while retaining their own result and error formats.
23. Approval identity and replay. The approval records who requested the action and who decided it. Requester-owned writes replay as the requester, while tools that require a moderator decision retain that authority model. Replay rechecks current configuration, permissions, source visibility, and any target or audience bound by the proposal.
24. Approval presentation and recovery. Updates forum and Chat approval notices, routes sensitive or oversized proposals to the review queue, and reconciles resolved Chat cards. Tracks approval, execution, and Agent continuation separately so continuation recovery can run without repeating the approved action.
25. Reply and streaming privacy. Rechecks the live audience before protected tool calls and before publishing or saving protected output. This covers ordinary replies as well as approval continuations, including changes to PM readers or conversation type.
