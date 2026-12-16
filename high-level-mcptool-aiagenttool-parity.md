# MCP tool and AI Agent tool parity

Each tool in Discourse's `/mcp` catalog that is useful to an AI Agent should also be in the Agent's Manage tools. Both entry points call the same Ruby operation, so they return the same records and make the same changes. A site can then use these tools without connecting an Agent to its own `/mcp` endpoint or creating an OAuth token for it.

## Starting point

Main at `30a71f7503`.

- MCP has 104 core tools in `lib/discourse_mcp/tools` and 15 plugin tools (Chat, Solved, Reactions, Topic Voting, Events, Data Explorer, Documentation).
- The four category tools are shared with Agents ([#47405](https://github.com/discourse/discourse/pull/47405)). Use them as the pattern: `McpCategoryTool` and `DiscourseMcp::Tools::Categories.read!(id, guardian:)`.
- Read, Read post, Search, List categories and List tags are Agent-only. [#47761](https://github.com/discourse/discourse/pull/47761) gave them one Guardian helper (`ForumRead#forum_guardian`), a private option and history rechecks.
- Gaps to close:
  - Agent List tags counts topics with `CategoryTagStat`. MCP and the browser use `Tag.topic_count_column`.
  - MCP `GetTopic` shows tags without checking `can_see_tags?(topic)`. The browser and Agent Read check it.
  - With the private option on, Read and Search can put the requester's PMs and whispers into a shared conversation.
  - There are two audience checks: `ForumRead#forum_guardian` allows any conversation, and `GetCategory.guardian_for` allows only a two-person conversation.

[#47652](https://github.com/discourse/discourse/pull/47652) (closed) has working code for most tools. Reuse parts of it after you check each caller. Do not copy its new MCP tool names.

## Who can see a result

The model gets the tool result. Everyone who can read the conversation can see the reply. Apply the strictest row that matches any record or field in the result.

| Data in the result | Allowed in |
| --- | --- |
| Public topics, posts, categories and tags | Any conversation |
| Topics, posts, categories and tags that only the requester can see | Any conversation, when the tool's private option is on |
| PMs, drafts, bookmarks, notifications, Chat | A two-person conversation between the requester and the bot |
| Staff-only data: whispers, staff topic counts, category settings, review queue, user admin, site admin | A two-person conversation, and the requester has the staff or admin permission |

- One audience resolver for all Agent tools. It replaces `ForumRead#forum_guardian` and `GetCategory.guardian_for`.
- A two-person conversation is what `FindCategory.conversation_member_ids` returns. Group PMs, flagged PMs, official warnings and non-DM Chat channels do not count.
- Unknown audience: public data only.
- Interactive replies: use the requester's Guardian. It must belong to `context.user`.
- The resolver looks only at the conversation the reply goes to. A reply with no conversation, such as a Workflows AI agent node, counts as a shared conversation.
- Delegated Agent: same requester and audience as the parent.
- Each data type has its own Configure option, off by default. Reads and writes have separate options. These options take the place of MCP OAuth scopes.
- Operations take `audience:` (`:private` or `:shared`). With `:shared`, they leave out PMs and staff-only rows before paging, so page sizes and next-page flags stay correct. MCP always passes `:private`.
- Record every private read for history replay, as #47761 does for tags, categories and PMs.

## Writes

- For each write, decide whose permission allows it, whose name is on the result and who confirms it.
- Personal writes (drafts, PMs, reactions, votes, uploads): the requester acts. The bot account gets no copy.
- Keep existing attribution. Edit post and Close topic record the bot as the actor.
- Suspend and silence: the human reviewer acts under their own account.
- An approval stores the target and the audience. When it runs, recheck permission, Agent configuration, target and audience.
- A retry never repeats a completed write.

## Worked examples

### Read a page of a topic (PR 2)

Topic 42 has posts 1 to 4. Post 2 is a whisper. The request is "2 posts from post 1".

| Who asks, and where | MCP | Agent |
| --- | --- | --- |
| Regular member | 1, 3. Next page starts at 4. | 1, 3. Next page starts at 4. |
| Staff, public topic, private option on | 1, 2. Next page starts at 3. | 1, 3. Next page starts at 4. |
| Staff, two-person PM with the bot, private option on | 1, 2. Next page starts at 3. | 1, 2. Next page starts at 3. |

Both entry points call one new operation in PR 2:

```ruby
TopicReadQuery.call(topic_id: 42, guardian:, audience:, limit: 2, start_post_number: 1)
```

| Entry point | Path |
| --- | --- |
| MCP | `DiscourseMcp::Server#call_tool` → `DiscourseMcp::Tools::GetTopic.call(arguments:, request_context:)`. Passes `request_context.guardian` and `audience: :private`. Checks the PM scope for a PM. |
| Agent reply | `DiscourseAi::Agents::Bot#invoke_tool` → `Read#invoke`. The audience resolver gives the Guardian and the audience. |
| Workflow | The `ai_agent` node runs the full Agent with a `BotContext` for the node's runner. The `ai_tool` node calls `WorkflowTool#invoke(arguments, actor:)` for a built-in tool. Neither has a conversation, so the audience is `:shared`. |

### Approve a reply to a PM (PR 8)

A member asks the Agent, in a two-person PM with the bot, to reply to post 3 in a project PM.

- The two-person PM decides who can inspect the proposal and who gets the follow-up.
- The project PM decides who receives the reply.

1. `ReplyPrivateMessage#validation_error` checks the requester, destination access, posting permission and parent post.
2. The proposal stores the text, destination, parent, recipients and groups. Chat links to the review queue when it cannot show the full proposal.
3. `ReviewableAiToolAction#perform_approve(performed_by, args)` checks the reviewer, restores the requester's context, and rechecks the Agent and its options. Rejection ends the proposal without a post.
4. Under the posting lock, the operation rechecks membership, posting permission, the parent and the recipients. New recipients need a new proposal.
5. The result is recorded before the follow-up. `Jobs::ResumeAiToolApproval` rechecks the two-person PM. A failed follow-up never repeats the reply.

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
| 1 | None | Read, Read post, Search, List categories, List tags, Get category, Find category | Add the audience resolver. Read, Read post and Search leave out PMs and whispers in shared conversations. Add the catalog spec. |
| 2 | `topic_reads.rb`: `read_topic`, `read_topic_posts`, `read_post`, `get_post_replies`, `list_latest_posts`, `get_topic_view_stats`, `topic_list` | Read, Read post, new tools | Paging, selection modes and post ID lookup. Tag visibility comes from `TopicView#visible_tags`, which also fixes MCP PM tags. |
| 3 | `category_list`, `tag_list`, `search_tag_groups` | List categories, List tags, new tool | Agent tag counts use `Tag.topic_count_column`. Staff counts only in a two-person conversation. |
| 4 | `search.rb`: `search`, `search_posts`, `filter_topics` | Search, new tools | Depends on the Hot decision. |
| 5 | `users.rb` profile reads, `groups.rb` reads except membership requests | List users, new tools | Depends on the List users decision. |
| 6 | `private_messages.rb` reads, `get_draft`, `bookmark_list`, `notification_list` | New tools | Two-person conversations only. |
| 7 | Chat reads, Events, Documentation reads | New tools | One PR for each plugin. |
| 8 | `reply_private_message` | New tool | Approval for a requester write, end to end. |
| 9 | `topic_writes.rb` | Edit post, Close topic, new tools | Keep existing attribution. |
| 10 | PM writes, draft writes, `upload_file`, `update_user`, `user_status_set` | New tools | The requester acts. |
| 11 | Chat, Solved, Reactions, Topic Voting and Documentation writes | Mark as solved, new tools | One PR for each plugin. |
| 12 | `moderation.rb`, user moderation | List reviewables, Perform reviewable action, Suspend user, Silence user, new tools | Staff-only data rules. |
| 13 | `groups.rb` writes and membership requests, `tag_groups.rb`, `list_users`, `create_user`, `manage_user_activation` | New tools | Depends on the group grants decision. |
| 14 | `site_settings.rb`, `reports.rb`, `setup_guide.rb`, `source.rb`, `authoring_guides.rb`, Data Explorer | Change site setting, Read site setting, Search settings, new tools | Admin only. |
| 15 | `themes.rb`, `theme_management.rb`, `web_hooks.rb` | Install popular theme, new tools | Record the result of background and external work. |

The catalog spec (PR 1) lists every registered MCP tool with its Agent tool, or with the reason it is not for Agents. It fails when someone adds an MCP tool without an entry.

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

Specs

- [ ] A parity spec runs the same fixture through MCP dispatch and Agent `invoke`, then compares IDs, order and the next-page flag.
- [ ] An audience spec shows that the strictest data type the tool returns is left out of a shared conversation.
- [ ] The catalog spec has the new tools.
- [ ] Each changed expectation in an existing spec matches an approved row.

Before merge

- [ ] Select the tool in Manage tools, call it from a PM and check the reply.
- [ ] Run the tool through a Workflows AI agent node.
- [ ] The PR description names its plan row and lists the approved changes.

## Open decisions

| Decision | Proposal | Blocks |
| --- | --- | --- |
| Do Agent tools follow the MCP exposure settings? | No. Manage tools controls Agents. | PR 2 |
| What does Hot mean? | Agents use native Hot. MCP keeps daily Top until its clients can move. | PR 4 |
| Does List users match `list_directory_items` or `list_users`? | `list_directory_items`. `list_users` is staff data. | PR 5 |
| Can an admin read a PM they have not joined? | No. Agent PM reads need membership. | PR 6 |
| Should Chat reads mark messages as read? | No, for both entry points, after checking current MCP clients | PR 7 |
| Who confirms a personal write? | The requester, in the two-person conversation. Today the staff review queue needs a staff requester. | PR 8 |
| Which group changes need approval? | Every membership grant, including approved requests | PR 13 |

## Appendix

### Tool comparison

One row for each MCP tool on main at `30a71f7503`. "Private option" means public by default, with an option to use the requester's access in any conversation. "Two-person" means the two-person conversation rule in [Who can see a result](#who-can-see-a-result). Plugin tools need their plugin enabled.

#### PR 2: Topic and post reads

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Read topic | `discourse_read_topic`<br>`mcp:content:read` | Read with `read_private`. Tags follow the reader. No paging. | Read. Private option. Add paging. |
| Read selected topic posts | `discourse_read_topic_posts`<br>`mcp:content:read` | Read accepts post numbers only. | Read. Add the MCP selection modes. |
| Read post | `discourse_read_post`<br>`mcp:content:read` | Read post with topic ID and post number. `read_private`. | Read post. Add post ID lookup. Private option. |
| Get post replies | `discourse_get_post_replies`<br>`mcp:content:read` | None | Private option |
| List latest posts | `discourse_list_latest_posts`<br>`mcp:content:read` | None | Private option |
| Get topic view stats | `discourse_get_topic_view_stats`<br>`mcp:content:read` | None | Private option |
| List topics | `discourse_topic_list`<br>`mcp:content:read` | None | Private option |

#### PR 3: Categories and tags

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List categories | `discourse_category_list`<br>`mcp:content:read` | `read_private` (#47761). Parents and subcategories follow the reader. | Share the MCP operation. Keep the Agent output format. |
| List tags | `discourse_tag_list`<br>`mcp:content:read` | `read_private` (#47761). Private counts come from `CategoryTagStat`. | Counts from `Tag.topic_count_column`. Staff counts only in two-person. |
| Search tag groups | `discourse_search_tag_groups`<br>`mcp:content:read` | None | Private option |

#### PR 4: Search

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Search topics | `discourse_search`<br>`mcp:content:read` | Search with `search_private`. Tags follow the reader. | Keep Search and its options. Add topic results. |
| Search posts | `discourse_search_posts`<br>`mcp:content:read` | Search finds posts, with no post search contract. | Private option. PM results only in two-person. |
| Filter topics | `discourse_filter_topics`<br>`mcp:content:read` | None | Private option. Hot follows the open decision. |

#### PR 5: Profiles and groups

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Get user | `discourse_get_user`<br>`mcp:content:read` | None | Private option |
| Get user summary | `discourse_get_user_summary`<br>`mcp:content:read` | None | Private option |
| List user actions | `discourse_list_user_actions`<br>`mcp:content:read` | None | Private option |
| List user posts | `discourse_list_user_posts`<br>`mcp:content:read` | None | Private option |
| List directory items | `discourse_list_directory_items`<br>`mcp:content:read` | List users looks up users, without directory ranking. | Private option |
| List groups | `discourse_list_groups`<br>`mcp:groups:read` | None | Private option |
| Get group | `discourse_get_group`<br>`mcp:groups:read` | None | Private option |
| List group members | `discourse_list_group_members`<br>`mcp:groups:read` | None | Private option |
| List group posts | `discourse_list_group_posts`<br>`mcp:groups:read` | None | Private option |

#### PR 6: Personal reads

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Get current user | `discourse_current_user_get`<br>`mcp:profile:read` | None | Two-person |
| Get draft | `discourse_get_draft`<br>`mcp:drafts:read` | Draft reference has a different purpose. | Two-person. The requester's own drafts. |
| List bookmarks | `discourse_bookmark_list`<br>`mcp:content:read` | None | Two-person |
| List notifications | `discourse_notification_list`<br>`mcp:content:read` | None | Two-person |
| List private messages | `discourse_list_private_messages`<br>`mcp:private-messages:read` | None | Two-person |
| Read private message | `discourse_read_private_message`<br>`mcp:private-messages:read` | None | Two-person. The requester is a member of the PM. |

#### PR 7: Plugin reads

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List Chat channels | `chat_channel_list`<br>`chat:read` | None | Two-person |
| Get Chat messages | `discourse_get_chat_messages`<br>`chat:read` | None | Two-person. Read state follows the open decision. |
| List events | `discourse_calendar_event_list`<br>`discourse-calendar:read` | None | Private option |
| Read documentation index | `discourse_documentation_index_read`<br>`discourse-doc-categories:read_index` | None | Private option |
| List unindexed documentation topics | `discourse_documentation_index_list_unindexed_topics`<br>`discourse-doc-categories:read_index` | None | Two-person. The requester can edit the index. |

#### PR 8: Approval with one PM reply

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Reply private message | `discourse_reply_private_message`<br>`mcp:private-messages:write` | None | The requester sends after confirmation. Recheck recipients. |

#### PR 9: Topic and post writes

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Create topic | `discourse_create_topic`<br>`mcp:content:write` | None | The requester acts. The approval setting applies. |
| Create post | `discourse_create_post`<br>`mcp:content:write` | None | The requester acts. The approval setting applies. |
| Update topic | `discourse_update_topic`<br>`mcp:content:write` | Change title, category and tags tools cover parts of it. | The requester acts. The approval setting applies. |
| Update post | `discourse_update_post`<br>`mcp:content:write` | Edit post records the bot as editor. | Keep the bot as editor. Check the requester's permission. |
| Close or reopen topic | `discourse_set_topic_closed`<br>`mcp:moderation:write` | Close topic records the bot as actor. | Keep the bot as actor. Recheck topic permissions. |
| Pin or unpin topic | `discourse_set_topic_pin`<br>`mcp:moderation:write` | None | The requester acts. The approval setting applies. |
| Delete or restore post | `discourse_post_set_deleted`<br>`mcp:content:write` | None | The requester acts. The approval setting applies. |

#### PR 10: Personal writes

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Create private message | `discourse_create_private_message`<br>`mcp:private-messages:write` | None | The requester sends after confirming the text and recipients. |
| Invite to private message | `discourse_invite_to_private_message`<br>`mcp:private-messages:write` | None | The requester confirms the invitee and the PM. |
| Save draft | `discourse_save_draft`<br>`mcp:drafts:write` | None | Two-person. The requester acts. |
| Delete draft | `discourse_delete_draft`<br>`mcp:drafts:write` | None | Two-person. The requester acts. |
| Upload file | `discourse_upload_file`<br>`mcp:content:write` | None | The requester acts. The approval setting applies. |
| Update user | `discourse_update_user`<br>`mcp:profile:write` | None | Two-person. The requester acts. |
| Set user status | `discourse_user_status_set`<br>`mcp:content:write` | None | Two-person. The requester acts. |

#### PR 11: Plugin writes

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Create Chat message | `chat_message_create`<br>`chat:write` | None | The requester sends. Keep unrelated composer drafts. |
| Mark or unmark solution | `discourse_solved_solution_set`<br>`discourse-solved:write` | Mark as solved uses the current or approving user. | Keep the current actor. |
| Toggle post reaction | `discourse_reactions_post_reaction_set`<br>`discourse-reactions:write` | None | The requester acts. The approval setting applies. |
| Set topic vote | `discourse_topic_voting_vote_set`<br>`discourse-topic-voting:write` | None | The requester acts. The approval setting applies. |
| Edit documentation index | `discourse_documentation_index_patch`<br>`discourse-doc-categories:write_index` | None | The requester acts after confirmation. |

#### PR 12: Moderation

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Get review queue count | `discourse_get_review_queue_count`<br>`mcp:moderation:read` | List reviewables gives queue context. | Staff, two-person |
| List reviewables | `discourse_list_reviewables`<br>`mcp:moderation:read` | Uses the context user's queue permissions. | Staff, two-person |
| List reviewable topics | `discourse_list_reviewable_topics`<br>`mcp:moderation:read` | None | Staff, two-person |
| Get reviewable | `discourse_get_reviewable`<br>`mcp:moderation:read` | List reviewables returns summaries. | Staff, two-person |
| Get user moderation summary | `discourse_get_user_moderation_summary`<br>`mcp:moderation:read` | None | Staff, two-person |
| Get post revision | `discourse_get_post_revision`<br>`mcp:moderation:read` | None | Staff, two-person |
| Perform reviewable action | `discourse_perform_reviewable_action`<br>`mcp:moderation:write` | The bot acts with the context user's queue permissions. | Keep the bot as actor. Keep human-only decisions. |
| Suspend user | `discourse_suspend_user`<br>`mcp:moderation:write` | A human reviewer acts after approval. | No change |
| Unsuspend user | `discourse_unsuspend_user`<br>`mcp:moderation:write` | None | A human reviewer acts after approval. |
| Silence user | `discourse_silence_user`<br>`mcp:moderation:write` | A human reviewer acts after approval. | No change |
| Unsilence user | `discourse_unsilence_user`<br>`mcp:moderation:write` | None | A human reviewer acts after approval. |

#### PR 13: Group, tag group and account administration

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List group membership requests | `discourse_list_group_membership_requests`<br>`mcp:groups:read` | None | Two-person. The requester owns the group or is staff. |
| Create group | `discourse_create_group`<br>`mcp:groups:write` | None | The requester acts after confirmation. |
| Update group | `discourse_update_group`<br>`mcp:groups:write` | None | The requester acts. Confirm privilege and admission changes. |
| Delete group | `discourse_delete_group`<br>`mcp:groups:write` | None | The requester acts after confirmation. |
| Manage group members | `discourse_manage_group_members`<br>`mcp:groups:write` | None | The requester acts. Confirm every grant. |
| Invite group members | `discourse_invite_group_members`<br>`mcp:groups:write` | None | The requester acts after confirmation. |
| Manage group owners | `discourse_manage_group_owners`<br>`mcp:groups:write` | None | The requester acts after confirmation. |
| Manage group membership | `discourse_manage_group_membership`<br>`mcp:groups:write` | None | Two-person. The requester joins or leaves. |
| Handle group membership request | `discourse_handle_group_membership_request`<br>`mcp:groups:write` | None | The requester decides. Confirm grants. |
| List tag groups | `discourse_list_tag_groups`<br>`mcp:tag-groups:read` | None | Staff, two-person |
| Get tag group | `discourse_get_tag_group`<br>`mcp:tag-groups:read` | None | Staff, two-person |
| Create tag group | `discourse_create_tag_group`<br>`mcp:tag-groups:write` | None | The requester acts after confirmation. |
| Update tag group | `discourse_update_tag_group`<br>`mcp:tag-groups:write` | None | The requester acts after confirmation. |
| Delete tag group | `discourse_delete_tag_group`<br>`mcp:tag-groups:write` | None | The requester acts after confirmation. |
| List user accounts | `discourse_list_users`<br>`mcp:users:read` | List users has different filters and output. | Staff, two-person |
| Create user account | `discourse_create_user`<br>`mcp:users:write` | None | The requester acts after confirmation. |
| Manage user activation | `discourse_manage_user_activation`<br>`mcp:users:write` | None | The requester acts after confirmation. |

#### PR 14: Site administration and Data Explorer

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List site settings | `discourse_list_site_settings`<br>`mcp:site-settings:read` | Search settings and Read site setting cover parts of it. | Admin, two-person |
| Update site setting | `discourse_update_site_setting`<br>`mcp:site-settings:write` | Change site setting supports reviewed changes. | Admin, after approval. Keep plugin vetoes. |
| List reports | `discourse_list_reports`<br>`mcp:reports:read` | None | Staff, two-person |
| Get report | `discourse_get_report`<br>`mcp:reports:read`, plus `mcp:private-messages:read` for sensitive reports | None | Staff, two-person |
| Get setup guide | `discourse_get_setup_guide`<br>`mcp:site-settings:read` | None | Admin, two-person |
| Get source version | `discourse_source_version`<br>`mcp:repository:read` | None | Admin, two-person |
| Read source | `discourse_read_source`<br>`mcp:repository:read` | None | Admin, two-person |
| Search source | `discourse_search_source`<br>`mcp:repository:read` | None | Admin, two-person |
| List authoring guides | `discourse_list_authoring_guides`<br>`mcp:repository:read` | None | Admin, two-person |
| Read authoring guide | `discourse_read_authoring_guide`<br>`mcp:repository:read` | None | Admin, two-person |
| Get query | `discourse_get_query`<br>`mcp:data-explorer:read` | None | Admin, two-person |
| Run query | `discourse_run_query`<br>`mcp:data-explorer:read` | None | Two-person. The requester can run this query. |
| Create query | `discourse_create_query`<br>`mcp:data-explorer:write` | None | The requester acts after confirmation. |
| Update query | `discourse_update_query`<br>`mcp:data-explorer:write` | None | The requester acts after confirmation. |
| Delete query | `discourse_delete_query`<br>`mcp:data-explorer:write` | None | The requester acts after confirmation. |

#### PR 15: Themes and webhooks

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| List themes | `discourse_list_themes`<br>`mcp:themes:read` | Appearance tools cover a different workflow. | Admin, two-person |
| Get theme | `discourse_get_theme`<br>`mcp:themes:read` | None | Admin, two-person |
| Create theme | `discourse_create_theme`<br>`mcp:themes:write` | None | The requester acts after confirmation. |
| Update theme | `discourse_update_theme`<br>`mcp:themes:write` | None | The requester acts after confirmation. |
| Delete theme | `discourse_delete_theme`<br>`mcp:themes:write` | None | The requester acts after confirmation. |
| Install theme | `discourse_install_theme`<br>`mcp:themes:write` | Install popular theme covers a short list. | The admin requester confirms the source. Runs in the background. |
| Sync remote theme | `discourse_sync_remote_theme`<br>`mcp:themes:write` | None | The admin requester confirms the remote. Runs in the background. |
| Set theme code | `discourse_set_theme_code`<br>`mcp:themes:write` | None | The requester acts after confirmation. |
| Upload theme asset | `discourse_upload_theme_asset`<br>`mcp:themes:write` | None | The requester acts after confirmation. |
| Update theme setting | `discourse_update_theme_setting`<br>`mcp:themes:write` | None | The requester acts after confirmation. |
| Update theme translations | `discourse_update_theme_translations`<br>`mcp:themes:write` | None | The requester acts after confirmation. |
| List webhooks | `discourse_list_webhooks`<br>`mcp:webhooks:read` | None | Admin, two-person |
| Get webhook | `discourse_get_webhook`<br>`mcp:webhooks:read` | None | Admin, two-person |
| List webhook deliveries | `discourse_list_webhook_events`<br>`mcp:webhooks:read` | None | Admin, two-person |
| Create webhook | `discourse_create_webhook`<br>`mcp:webhooks:write` | None | The requester acts after confirmation. |
| Update webhook | `discourse_update_webhook`<br>`mcp:webhooks:write` | None | The requester acts after confirmation. |
| Delete webhook | `discourse_delete_webhook`<br>`mcp:webhooks:write` | None | The requester acts after confirmation. |
| Ping webhook | `discourse_ping_webhook`<br>`mcp:webhooks:write` | None | The requester acts after confirmation. |
| Redeliver webhook event | `discourse_redeliver_webhook_event`<br>`mcp:webhooks:write` | None | The admin requester confirms one delivery. Record the result. |

#### Done: Categories (#47405)

| Tool | MCP | Agent now | Planned |
| --- | --- | --- | --- |
| Get category | `discourse_get_category`<br>`mcp:categories:read` | Shared. Two-person, with category management rights. | Move to the audience resolver in PR 1. |
| Create category | `discourse_create_category`<br>`mcp:categories:write` | Shared. The requester acts directly or the reviewer after approval. | No change |
| Update category | `discourse_update_category`<br>`mcp:categories:write` | Shared. The requester acts directly or the reviewer after approval. | No change |
| Delete category | `discourse_delete_category`<br>`mcp:categories:write` | Shared. The requester acts directly or the reviewer after approval. | No change |

### Reference implementation map

The Agent class and the operation each MCP tool uses in [#47652 at 836cc44](https://github.com/discourse/discourse/commit/836cc44cb371b67f29a5b1d500b6f05dc5e47418). MCP tool names are the names on main. "Existing" means the Agent class is on main now. Check each operation against main before reuse.

| PR | MCP tool | Agent class | Agent on main | Operation |
| --- | --- | --- | --- | --- |
| 2 | `discourse_read_topic` | `Read` | Existing | `TopicReadQuery` |
| 2 | `discourse_read_topic_posts` | `Read` | Existing | `TopicPostSelectionQuery` |
| 2 | `discourse_read_post` | `ReadPost` | Existing | `PostReadQuery` |
| 2 | `discourse_get_post_replies` | `GetPostReplies` | New | `PostRepliesQuery` |
| 2 | `discourse_list_latest_posts` | `ListLatestPosts` | New | `LatestPostsQuery` |
| 2 | `discourse_get_topic_view_stats` | `GetTopicViewStats` | New | `TopicViewStatsQuery` |
| 2 | `discourse_topic_list` | `ListTopics` | New | `TopicListingQuery` |
| 3 | `discourse_category_list` | `ListCategories` | Existing | `Category.secured` |
| 3 | `discourse_tag_list` | `ListTags` | Existing | `DiscourseTagging.visible_tags` |
| 3 | `discourse_search_tag_groups` | `SearchTagGroups` | New | `TagGroupSearch` |
| 4 | `discourse_search` | `SearchTopics` | New | `ForumSearchQuery` |
| 4 | `discourse_search_posts` | `SearchPosts` | New | `ForumSearchQuery` |
| 4 | `discourse_filter_topics` | `FilterTopics` | New | `TopicListingQuery` |
| 5 | `discourse_get_user` | `GetUser` | New | `UserProfileReadQuery` |
| 5 | `discourse_list_user_posts` | `ListUserPosts` | New | `UserProfileReadQuery` |
| 5 | `discourse_get_user_summary` | `GetUserSummary` | New | `UserProfileReadQuery` |
| 5 | `discourse_list_user_actions` | `ListUserActions` | New | `UserProfileReadQuery` |
| 5 | `discourse_list_directory_items` | `ListDirectoryItems` | New | `DirectoryItemsQuery` |
| 5 | `discourse_list_groups` | `ListGroups` | New | `GroupDirectoryQuery` |
| 5 | `discourse_get_group` | `GetGroup` | New | `GroupDirectoryQuery` |
| 5 | `discourse_list_group_members` | `ListGroupMembers` | New | `GroupDirectoryQuery` |
| 5 | `discourse_list_group_posts` | `ListGroupPosts` | New | `Group#posts_page` |
| 6 | `discourse_current_user_get` | `GetCurrentUser` | New | `User` |
| 6 | `discourse_get_draft` | `GetDraft` | New | `Draft` |
| 6 | `discourse_bookmark_list` | `ListBookmarks` | New | `BookmarkQuery` |
| 6 | `discourse_notification_list` | `ListNotifications` | New | `Notification::Feed` |
| 6 | `discourse_list_private_messages` | `ListPrivateMessages` | New | `PrivateMessageReadQuery` |
| 6 | `discourse_read_private_message` | `ReadPrivateMessage` | New | `PrivateMessageReadQuery` |
| 7 | `chat_channel_list` | `ListChatChannels` | New | `Chat::ListUserChannels` |
| 7 | `discourse_get_chat_messages` | `GetChatMessages` | New | `Chat::ListChannelMessages` |
| 7 | `discourse_calendar_event_list` | `ListEvents` | New | `DiscourseEvents::Events::Finder` |
| 7 | `discourse_documentation_index_read` | `ReadDocumentationIndex` | New | `Documentation::Index` |
| 7 | `discourse_documentation_index_list_unindexed_topics` | `ListUnindexedDocumentationTopics` | New | `UnindexedTopicsList` |
| 8 | `discourse_reply_private_message` | `ReplyPrivateMessage` | New | `PrivateMessageActions` |
| 9 | `discourse_create_topic` | `CreateTopic` | New | `NewPostManager` |
| 9 | `discourse_create_post` | `CreatePost` | New | `NewPostManager` |
| 9 | `discourse_update_post` | `EditPost` | Existing | `PostRevisor` |
| 9 | `discourse_update_topic` | `UpdateTopic` | New | `PostRevisor` |
| 9 | `discourse_post_set_deleted` | `SetPostDeleted` | New | `PostDestroyer` |
| 9 | `discourse_set_topic_pin` | `SetTopicPin` | New | `TopicStatusUpdater` |
| 9 | `discourse_set_topic_closed` | `CloseTopic` | Existing | `TopicStatusUpdater` |
| 10 | `discourse_create_private_message` | `CreatePrivateMessage` | New | `PrivateMessageActions` |
| 10 | `discourse_invite_to_private_message` | `InviteToPrivateMessage` | New | `PrivateMessageActions` |
| 10 | `discourse_save_draft` | `SaveDraft` | New | `Draft` |
| 10 | `discourse_delete_draft` | `DeleteDraft` | New | `Draft` |
| 10 | `discourse_upload_file` | `UploadFile` | New | `UploadCreator` |
| 10 | `discourse_update_user` | `UpdateUser` | New | `UserUpdater` |
| 10 | `discourse_user_status_set` | `SetUserStatus` | New | `User#update_status!` |
| 11 | `chat_message_create` | `CreateChatMessage` | New | `Chat::CreateMessage` |
| 11 | `discourse_solved_solution_set` | `MarkAsSolved` | Existing | `SolvedTopic.set_solution` |
| 11 | `discourse_reactions_post_reaction_set` | `TogglePostReaction` | New | `PostReaction::Toggle` |
| 11 | `discourse_topic_voting_vote_set` | `SetTopicVote` | New | `Vote.set_for_topic` |
| 11 | `discourse_documentation_index_patch` | `EditDocumentationIndex` | New | `IndexPatcher` |
| 12 | `discourse_get_review_queue_count` | `GetReviewQueueCount` | New | `Reviewable` |
| 12 | `discourse_list_reviewables` | `ListReviewables` | Existing | `Reviewable` |
| 12 | `discourse_list_reviewable_topics` | `ListReviewableTopics` | New | `Reviewable` |
| 12 | `discourse_get_reviewable` | `GetReviewable` | New | `Reviewable` |
| 12 | `discourse_get_user_moderation_summary` | `GetUserModerationSummary` | New | `User` |
| 12 | `discourse_get_post_revision` | `GetPostRevision` | New | `PostRevision` |
| 12 | `discourse_perform_reviewable_action` | `PerformReviewableAction` | Existing | `Reviewable` |
| 12 | `discourse_suspend_user` | `SuspendUser` | Existing | `UserModerationActions` |
| 12 | `discourse_unsuspend_user` | `UnsuspendUser` | New | `UserModerationActions` |
| 12 | `discourse_silence_user` | `SilenceUser` | Existing | `UserModerationActions` |
| 12 | `discourse_unsilence_user` | `UnsilenceUser` | New | `UserModerationActions` |
| 13 | `discourse_list_group_membership_requests` | `ListGroupMembershipRequests` | New | `GroupDirectoryQuery` |
| 13 | `discourse_create_group` | `CreateGroup` | New | `Groups::Create` |
| 13 | `discourse_update_group` | `UpdateGroup` | New | `GroupUpdater` |
| 13 | `discourse_delete_group` | `DeleteGroup` | New | `GroupDestroyer` |
| 13 | `discourse_manage_group_members` | `ManageGroupMembers` | New | `GroupMemberAdder`, `GroupMemberRemover` |
| 13 | `discourse_invite_group_members` | `InviteGroupMembers` | New | `GroupMemberAdder` |
| 13 | `discourse_manage_group_owners` | `ManageGroupOwners` | New | `GroupOwnerManager` |
| 13 | `discourse_manage_group_membership` | `ManageGroupMembership` | New | `GroupSelfMembership`, `GroupMembershipRequester` |
| 13 | `discourse_handle_group_membership_request` | `HandleGroupMembershipRequest` | New | `GroupMembershipRequestHandler` |
| 13 | `discourse_list_tag_groups` | `ListTagGroups` | New | `TagGroup` |
| 13 | `discourse_get_tag_group` | `GetTagGroup` | New | `TagGroup` |
| 13 | `discourse_create_tag_group` | `CreateTagGroup` | New | `TagGroupCreator` |
| 13 | `discourse_update_tag_group` | `UpdateTagGroup` | New | `TagGroupUpdater` |
| 13 | `discourse_delete_tag_group` | `DeleteTagGroup` | New | `TagGroupDestroyer` |
| 13 | `discourse_list_users` | `ListUserAccounts` | New | `AdminUserIndexQuery` |
| 13 | `discourse_create_user` | `CreateUserAccount` | New | `UserCreator` |
| 13 | `discourse_manage_user_activation` | `ManageUserActivation` | New | `UserActivation` |
| 14 | `discourse_list_site_settings` | `ListSiteSettings` | New | `SiteSettingAdministration` |
| 14 | `discourse_update_site_setting` | `UpdateSiteSetting` | New | `SiteSettingAdministration` |
| 14 | `discourse_list_reports` | `ListReports` | New | `Reports::ListQuery` |
| 14 | `discourse_get_report` | `GetReport` | New | `Reports::Read` |
| 14 | `discourse_get_setup_guide` | `GetSetupGuide` | New | `SiteSetupGuide` |
| 14 | `discourse_source_version` | `GetSourceVersion` | New | `RepositorySource` |
| 14 | `discourse_read_source` | `ReadSource` | New | `RepositorySource` |
| 14 | `discourse_search_source` | `SearchSource` | New | `RepositorySource` |
| 14 | `discourse_list_authoring_guides` | `ListAuthoringGuides` | New | `AuthoringGuides` |
| 14 | `discourse_read_authoring_guide` | `ReadAuthoringGuide` | New | `AuthoringGuides` |
| 14 | `discourse_get_query` | `GetQuery` | New | `QueryOperations` |
| 14 | `discourse_run_query` | `RunQuery` | New | `QueryOperations` |
| 14 | `discourse_create_query` | `CreateSavedQuery` | New | `QueryOperations` |
| 14 | `discourse_update_query` | `UpdateQuery` | New | `QueryOperations` |
| 14 | `discourse_delete_query` | `DeleteQuery` | New | `QueryOperations` |
| 15 | `discourse_list_themes` | `ListThemes` | New | `ThemeAdministration` |
| 15 | `discourse_get_theme` | `GetTheme` | New | `ThemeAdministration` |
| 15 | `discourse_create_theme` | `CreateTheme` | New | `ThemeAdministration` |
| 15 | `discourse_update_theme` | `UpdateTheme` | New | `ThemeAdministration` |
| 15 | `discourse_delete_theme` | `DeleteTheme` | New | `ThemeAdministration` |
| 15 | `discourse_install_theme` | `InstallTheme` | New | `ThemeAdministration` |
| 15 | `discourse_sync_remote_theme` | `SyncRemoteTheme` | New | `ThemeAdministration` |
| 15 | `discourse_set_theme_code` | `SetThemeCode` | New | `ThemeAdministration` |
| 15 | `discourse_upload_theme_asset` | `UploadThemeAsset` | New | `ThemeAdministration` |
| 15 | `discourse_update_theme_setting` | `UpdateThemeSetting` | New | `ThemeAdministration` |
| 15 | `discourse_update_theme_translations` | `UpdateThemeTranslations` | New | `ThemeAdministration` |
| 15 | `discourse_list_webhooks` | `ListWebhooks` | New | `WebHookAdministration` |
| 15 | `discourse_get_webhook` | `GetWebhook` | New | `WebHookAdministration` |
| 15 | `discourse_list_webhook_events` | `ListWebhookDeliveries` | New | `WebHookAdministration` |
| 15 | `discourse_create_webhook` | `CreateWebhook` | New | `WebHookAdministration` |
| 15 | `discourse_update_webhook` | `UpdateWebhook` | New | `WebHookAdministration` |
| 15 | `discourse_delete_webhook` | `DeleteWebhook` | New | `WebHookAdministration` |
| 15 | `discourse_ping_webhook` | `PingWebhook` | New | `WebHookAdministration` |
| 15 | `discourse_redeliver_webhook_event` | `RedeliverWebhookEvent` | New | `WebHookAdministration` |
| Done | `discourse_get_category` | `GetCategory` | Existing | `CategorySettings` |
| Done | `discourse_create_category` | `CreateCategory` | Existing | `CategoryCreator` |
| Done | `discourse_update_category` | `EditCategory` | Existing | `CategoryUpdater` |
| Done | `discourse_delete_category` | `DeleteCategory` | Existing | `CategoryDestroyer` |

