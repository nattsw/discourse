# When Melinoë asks Toula to read something on Discourse, what is Toula allowed to see?

Melinoë is an admin. Toula is an AI Agent with all the tools enabled.

Toula can read what Melinoë can see, subject to any further limits on Toula or the selected tool.

Melinoë–Toula parity plan v1

Effective read access = Melinoë’s current permissions ∩ Toula’s configured access.

If the tool has no extra restriction, Melinoë’s permissions set the limit. A public-only default counts as a restriction. Turning on private reads lets Toula use access Melinoë already has. It cannot give Melinoë access to another category, tag, post or personal message.

## 1. Why start with five existing tools?

Melinoë can read a topic in the private Engineering category. In a PM, Melinoë asks Toula to find that topic, list its tags and name the category it belongs to.

Today, an administrator can enable private reads for Read topic, Read post and Search. List categories and List tags still use public data. Even Read topic filters the topic’s tags with an anonymous Guardian. Toula can therefore read the discussion and still miss the tag Melinoë used to find it.

Fix that inconsistency first. The same question should have the same answer across tools with the same configuration. If the administrator deliberately configures different limits, respect each one.

### No unapproved behaviour changes

> Every behaviour that is not explicitly listed as changing must remain unchanged.

This table records the agreed scope for [PR #47761](https://github.com/discourse/discourse/pull/47761) against [the base commit](https://github.com/discourse/discourse/commit/1b874293fb3ff0436ae6167b4cea291196fe8e61). It describes the intended result. Use the [checklist](#checklist-for-each-pr) to verify the implementation.

| Behaviour | Before | Intended after | Approved change? |
| --- | --- | --- | --- |
| Read topic permissions | `read_private` controls topic and post access. | Unchanged | No |
| Read post permissions | `read_private` controls access to the specified post. | Unchanged | No |
| Search permissions | `search_private` controls keyword and semantic search. | Unchanged | No |
| List categories | Lists unrestricted categories. | Add `read_private`, off by default. Apply the same visibility rules to parents and subcategories. | Yes |
| List tags | Lists public tags and public topic counts. | Add `read_private`, off by default. When enabled, show tags and counts for topics the requester can see. | Yes |
| Tags in Read topic and Search | Tag filtering uses public visibility. | Follow topic view permissions and the tool setting, including for PM tags. | Yes |
| Sites that require login | Signed-in users can read unrestricted content with private reads off. | Unchanged | No |
| Automated triage replies | Tools run as the system user. Conversation history uses the post author’s Guardian. | Unchanged | No |
| Workflows | Tools use the configured runner, which defaults to the system user. | Unchanged | No |
| Shared conversations | The audience adds no further restriction to these five reads. | Unchanged | No |
| Delegated Agents | The child uses the requester’s permissions and its own tool settings. | Unchanged | No |
| Conversation history and streaming | Existing history and delivery rules apply. | Unchanged | No |

Existing Agents keep their saved options. “Unrestricted” means a category has no read restriction. On a site that requires login, Melinoë can still read General with private reads off. She does not need to give Toula access to Staff to read General.

## 2. What parity means

Melinoë can ask an OAuth client or Toula for the same page of a topic. Given the same permissions, filters and page size, both should return the same visible posts in the same order. Both should agree on whether another page exists.

| Decision | Discourse MCP | Toula |
| --- | --- | --- |
| Can the caller use the tool? | Check site exposure, plugin availability and OAuth scopes. | Check that the Agent has the tool selected and the feature is available. |
| Who can read the record? | Use the OAuth user’s Guardian. | Start with Melinoë’s Guardian and apply the Agent and tool limits. |
| Who receives the result? | Return it to the authorized client. | The model receives the permitted results. Everyone who can read the reply can see what Toula includes. |
| How does the caller receive it? | Keep the published schema, structured result and errors. | Return enough evidence for an answer within the model’s context budget. |

### Does it matter where Melinoë asks?

For these five forum readers, the same permissions and tool settings apply in a PM, a public topic or Chat. If Melinoë enables private reads, Toula can include information in a shared reply that other readers cannot access directly. The Configure descriptions should make this clear.

| Melinoë can see Engineering | Tool permits private reads | Result in any conversation |
| --- | --- | --- |
| Yes | Yes | Toula can use Engineering content. |
| Yes | No | Toula uses unrestricted content only. |
| No | Yes | Engineering stays out of the results. |

A delegated Agent uses Melinoë’s permissions and its own tool settings. A retry uses the permissions of the person who requests it.

[PR #47761](https://github.com/discourse/discourse/pull/47761) keeps the existing behaviour for conversation history and streaming. Joining a conversation does not stop a reply in progress. Personal tools and approved writes have separate rules.

## 3. How to implement it

Resolve the read policy once in Discourse AI. Each tool supplies its existing option and the conversation context. Use Melinoë’s current Guardian for permitted private reads. With private reads off, keep the existing filters for unrestricted content. A missing requester must never turn a personal read into a system-user read.

Keep the operation in the part of Discourse that owns the data. For example, `Category.secured(guardian)` already selects visible categories. A separate query class earns its place when it owns additional shared rules, such as ordering visible posts and checking for the next page.

The MCP adapter parses the request, checks scopes and formats the response. The Agent adapter applies tool selection, Configure options and any approval rules for that tool. Both call a local Ruby operation. A site can use the built-in Agent tools without connecting an OAuth client back to its own `/mcp` endpoint. Core MCP must still run with Discourse AI disabled.

### Permission, authorship and approval

For each write, ask three questions. Whose permissions authorize it? Whose name appears in the history? Who must confirm it?

| Behaviour | Example | Who authorizes it and who acts? |
| --- | --- | --- |
| Configurable forum read | Read a topic | Melinoë’s access, narrowed by the configured read policy. |
| Personal read | List bookmarks | Melinoë sees Melinoë’s own bookmarks in an eligible private conversation. |
| Requester write | Save a draft | Melinoë owns the draft. Toula’s account gets no copy. |
| Agent write | Edit a post | The existing tool checks the context user’s authority and records Toula as editor. |
| Reviewer decision | Suspend a user | The authorized human reviewer decides and acts under their own account. |

Preserve existing attribution unless a specific product decision changes it. Approval alone must never transfer a personal action to another account. The proposed read rule does not settle which writes require confirmation.

### Seven proposed PRs

Start each batch from current `main`. Reuse relevant parts of [PR #47652](https://github.com/discourse/discourse/pull/47652) after checking the behaviour of each caller. Each batch should be independently usable.

| PR | Scope | What must work before we move on? |
| --- | --- | --- |
| 1 | Align the five existing forum readers. | Melinoë’s Engineering example passes with private reads on and off, including tags in a topic result. |
| 2 | Share forum queries and add missing topic, post, directory, tag, event and documentation reads. | Both entry points agree on visible facts, ranking and paging for equivalent requests. |
| 3 | Add personal reads, including drafts, bookmarks, notifications, PMs and Chat. | Toula can retrieve Melinoë’s data privately and withhold it from a wider audience. |
| 4 | Establish requester attribution and approval with one PM reply. | The right person can inspect, approve or reject the text. A retry cannot post it twice. |
| 5 | Add forum and personal writes, uploads, Chat, voting, reactions, solutions and documentation edits. | The expected account owns the change. Existing browser drafts survive unrelated writes. |
| 6 | Add moderation, group, category, tag-group and account administration. | Each decision uses current staff or group authority and the intended target. |
| 7 | Add settings, reports, setup, source, Data Explorer, themes and webhooks. | Admin operations enforce current permissions and record the outcome of deferred work. |

When a change affects ordinary browser behaviour, explain which shared rule requires it and test that path separately. Keep unrelated fixes, tool discovery, token benchmarking and the Manage tools layout outside these batches.

## 4. Two worked examples

### Melinoë asks for the first two posts in a topic

Topic 42 contains posts 1 to 4. Post 2 is a staff whisper. Melinoë can see the whisper. With private reads enabled, Toula should return posts 1 and 2, just like an MCP client with the same access.

If Melinoë turns off private reads for this tool, Toula should return posts 1 and 3. The next page starts at 4. The whisper uses no page slot.

| Entry point | How it reaches the query |
| --- | --- |
| MCP | `DiscourseMcp::Server#call_tool(params)` dispatches to `DiscourseMcp::Tools::GetTopic.call(arguments:, request_context:)`. The adapter passes `request_context.guardian` and checks the extra PM read scope if needed. |
| Agent reply | `DiscourseAi::Agents::Bot#invoke_tool(tool, context, &update_blk)` runs `DiscourseAi::Agents::Tools::Read#invoke`. The tool resolves Melinoë’s read policy and checks the target conversation. |
| Workflow | `WorkflowTool#invoke(arguments, actor:, llm: nil)` builds a `BotContext` with `user: actor, guardian: actor.guardian`. The selected reader applies its own restrictions to that actor. |

The reference query accepts the effective Guardian. Its block lets each caller apply its additional PM check before loading posts.

```ruby
TopicReadQuery.call(topic_id: 42, guardian: guardian, limit: 2, start_post_number: 1) do |topic|
  # the caller checks its PM policy here
end
```

`Post.secured(guardian)` filters the rows before ordering and fetching one extra post. MCP returns page metadata. Toula receives bounded evidence for the reply. Selected posts use `TopicPostSelectionQuery` and exact post lookups use `PostReadQuery`. Apply the same access decision to all three paths.

[Topic query](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/lib/topic_read_query.rb#L10) · [Agent Read](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/plugins/discourse-ai/lib/agents/tools/read.rb#L137)

### Melinoë asks Toula to reply to a different PM

Melinoë asks Toula privately to reply to post 3 in a project PM. The conversation with Toula determines who may inspect the proposal. The project PM determines who receives the outgoing message.

1. `ReplyPrivateMessage#validation_error` checks Melinoë’s identity, access, posting permission and selected parent post.
2. Toula shows the outgoing text and destination. The proposal records the parent, recipients and groups. If Chat cannot show the full proposal safely, it links to the review queue.
3. `ReviewableAiToolAction#perform_approve(performed_by, args)` checks the reviewer, restores Melinoë’s context and rechecks the Agent and its options. Rejection ends the proposal without sending the message.
4. The operation checks current membership, posting permission, the parent and the audience under the posting lock. If a new recipient joined, ask Melinoë to review the new audience.
5. Record the result before resuming the conversation. `Jobs::ResumeAiToolApproval` checks who can receive the follow-up. A failed follow-up must never repeat the write.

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

MCP checks `Scopes::PRIVATE_MESSAGES_WRITE` and the optional author. It calls the same method with `request_context.guardian` and the default `requester_only: false`. The client receives the new post identifiers. The human approval record belongs to the Agent flow.

[Shared PM operation](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/app/services/private_message_actions.rb#L61) · [Agent reply](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/plugins/discourse-ai/lib/agents/tools/reply_private_message.rb#L46) · [MCP reply](https://github.com/discourse/discourse/blob/836cc44cb371b67f29a5b1d500b6f05dc5e47418/lib/discourse_mcp/tools/private_messages.rb#L227)

## 5. How to use the comparison during review

Find the affected rows in the [tool comparison](#tool-comparison). Check the current behaviour against the named baseline. If the proposed behaviour changes a permission, default or author, explain why in the PR. When a batch merges, update the baseline and move the verified behaviour into “AI Agent (now)”. Keep an unresolved decision visible until someone makes it.

Use verb–noun labels in Manage tools and a common identifier where the contracts match. Preserve saved selectors, historical model calls, workflow references and remote MCP selections. For example, the reference Agent class `Read` emits `read` and accepts `discourse_read_topic` as an alias.

An alias is enough when the arguments retain their meaning. Resolve an exact current name first so an alias cannot hide a custom tool. Keep both MCP names under one exposure policy. If stored data is ambiguous, provide a repair path. A pending approval that cannot identify its target needs a fresh proposal.

Workflows keep their existing built-in list of Time, List categories, List users, Random picker, List tags, Search, Read and Read post. Tool selection in Manage tools does not automatically expand that list. Scheduled reports and moderation automations need explicit actors and audience rules of their own.

### Checklist for each PR

Use the [behaviour table](#no-unapproved-behaviour-changes) as a template for each batch. A review comment, including one from Patch, is a proposal. It does not authorize a change.

Before coding

- [ ] Record the base commit and complete the table before coding. Include defaults, permissions, callers and results. Get explicit agreement on each change, including any new restriction.
- [ ] Trace each affected caller to the operation. Identify who requests the work, whose Guardian controls visibility, who acts and who receives the result. Check where those identities can differ.
- [ ] Find the core operation and the existing permission checks. Verify what they cover before adding a condition. State which agreed requirement needs the new condition.
- [ ] Find the existing specs for each behaviour. Extend an example at the layer that owns the rule. Add a separate example only if it catches a different failure.

Before pushing

- [ ] Run the same fixtures through the affected tools on the base commit and the branch. Compare visible records, returned fields, counts and errors. Record each difference against an approved row.
- [ ] Stop the push for any other difference. Restore the previous behaviour or get explicit approval first. Never change the intended result or a test expectation to justify the implementation.
- [ ] Compare the full diff with the selected rows. Account for changes to ordering, limits, counts, errors, saved options and identifiers. Remove unrelated changes.
- [ ] Check other callers of each changed helper, including custom tools and plugins. Run an existing example or add a focused regression test for a contract the change could break.
- [ ] Exercise the affected path through the tool. A test that stops at a stubbed Agent reply cannot show which records the tool returns.
- [ ] If an existing test fails, explain the conflict with the agreed behaviour before changing its expectation. For a regression, show the failure before the fix and the passing result afterwards.
- [ ] Review the spec diff alongside the implementation. Remove repeated setup and avoid permission matrices. For each extra layer, name the failure that only it can catch. Before removing a test, verify that another test fails for the same reason.
- [ ] Record the tested commit, the checks run and any gaps. Check that the PR description and Configure text describe the behaviour that ships.

For example, these checks apply to the first batch.

| Change under review | What to verify |
| --- | --- |
| Choose a Guardian for a read | A configured workflow can use its system runner. A missing requester never inherits system access. A retry after approval uses the retrying reader’s Guardian even when another user authorized the Agent. |
| Change how Search formats tags | Read and Search agree on PM and category restrictions. A custom tool using the same formatter keeps its existing result shape and tag behaviour. |
| Filter categories | Adding a visibility filter preserves the existing ordering and limit. Changing the sort can change which 100 categories the Agent sees. |

## 6. Verification and decisions still open

### How do we know the policy works?

- Use the same fixtures through MCP dispatch and the selected Agent tool. Compare visible IDs, ordering, page boundaries, errors and resulting records. Assert each surface’s output format separately.
- Run the Engineering example with a member and a non-member. Include a restricted subcategory, a hidden tag, a shared draft and a deleted post. Check that names and counts respect the same policy.
- Check login-required sites. Run the same forum read in a PM and a public topic with the same requester and tool settings. With private reads off, verify that a signed-in requester still gets unrestricted content in both conversations and no restricted content. Check delegated reads and retries with a different requester.
- Change the actor’s access, the target or the Agent’s configuration while an approval is pending. Check authorship, rejection, retries and the recorded result.
- Run core MCP with AI disabled. Enable the relevant plugins and check the existing browser paths. Select the tool in Manage tools and use a live PM to verify that Toula calls it. Repeat an eligible read through a workflow.

The reference merge passed 1,684 core, 1,595 plugin and 14 browser examples locally. Each new batch needs its own evidence. Record the revision, fixture and outcome. Identify skipped live checks and measure suspected performance costs before changing the design.

### Which decisions still need agreement?

| Decision | Recommendation for discussion |
| --- | --- |
| Can a regular member confirm a personal write? | Give regular members a private confirmation path. The reference staff queue requires a staff requester for these approvals. |
| Can an administrator read a PM they have not joined? | Require membership for every Agent locator. Document the change to legacy administrator reads. |
| Should every membership grant require confirmation? | Include direct additions and approved requests. Group-valued site settings can confer privileges too. |
| What does Hot mean? | Use native Hot for the Agent. Document a transition before changing MCP’s daily Top behaviour. |
| Should reading Chat update the browser’s view state? | Prefer side-effect-free reads after checking existing MCP client expectations. |
| Should Toula edit a post that Melinoë created through the Agent? | Preserve Toula’s existing edit attribution until we explicitly decide to change it. |

## 7. Appendix

The comparison uses [main at 500c269](https://github.com/discourse/discourse/commit/500c2690b450fecc389b4144f1adf8fa546b66ae) for today’s behaviour. The implementation inventory, Ruby operation map and diagrams describe [the reference PR at 836cc44](https://github.com/discourse/discourse/commit/836cc44cb371b67f29a5b1d500b6f05dc5e47418). The proposed first PR changes the read policy shown in that snapshot.

### Tool comparison

Each row represents one MCP registration. The MCP column gives the published identifier and required OAuth scope on the baseline. A target such as a PM can require additional scopes. All calls use the OAuth user and require the applicable scopes. The Agent columns describe local built-in capabilities. “No direct equivalent” leaves room for related tools with a different contract.

“Configurable read” means public by default with an option to use Melinoë’s permitted private access. For the five existing forum readers, the conversation type does not change that access. “Melinoë writes” identifies the account that acts. Individual tools can still require approval. The recommendations below apply to interactive conversations.

#### Forum reads and discovery

| Tool | MCP | AI Agent (now) | AI Agent (suggested) |
| --- | --- | --- | --- |
| List categories | `discourse_category_list`<br>`mcp:content:read` | Public categories only. | Add configurable reads for parents and subcategories. |
| List tags | `discourse_tag_list`<br>`mcp:content:read` | Public tags and public topic counts only. | Add configurable reads for tag names and counts. |
| Read topic | `discourse_read_topic`<br>`mcp:content:read` | Read uses `read_private`. Embedded tags stay public. | Use one policy for topic, posts and tags. Add paging. |
| Read post | `discourse_read_post`<br>`mcp:content:read` | Read post uses topic ID and post number with `read_private`. | Add post ID lookup. Apply one policy to both locators. |
| Read selected topic posts | `discourse_read_topic_posts`<br>`mcp:content:read` | Read accepts post numbers. Other selection modes are missing. | Extend Read with selection modes under the same policy. |
| Search topics | `discourse_search`<br>`mcp:content:read` | Search uses `search_private` for general forum search. | Keep Search settings. Add topic results under the same policy. |
| Search posts | `discourse_search_posts`<br>`mcp:content:read` | Search can find posts. No dedicated post search contract. | Add configurable post search. Check PM access separately. |
| List topics | `discourse_topic_list`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| Filter topics | `discourse_filter_topics`<br>`mcp:content:read` | No direct equivalent. | Configurable read. Use native Hot for Toula. |
| Get post replies | `discourse_get_post_replies`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| List latest posts | `discourse_list_latest_posts`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| Get topic view stats | `discourse_get_topic_view_stats`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| Search tag groups | `discourse_search_tag_groups`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| List directory items | `discourse_list_directory_items`<br>`mcp:content:read` | List users supports lookup, without directory ranking. | Configurable read. |
| Get user | `discourse_get_user`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| Get user summary | `discourse_get_user_summary`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| List user actions | `discourse_list_user_actions`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| List user posts | `discourse_list_user_posts`<br>`mcp:content:read` | No direct equivalent. | Configurable read. |
| List events | `discourse_calendar_event_list`<br>`discourse-calendar:read` | No direct equivalent. | Configurable read. |
| Read documentation index | `discourse_documentation_index_read`<br>`discourse-doc-categories:read_index` | No direct equivalent. | Configurable read. |

#### Personal data and Chat

| Tool | MCP | AI Agent (now) | AI Agent (suggested) |
| --- | --- | --- | --- |
| Get current user | `discourse_current_user_get`<br>`mcp:profile:read` | No direct equivalent. | Identify Melinoë in a private conversation. |
| Get draft | `discourse_get_draft`<br>`mcp:drafts:read` | Draft reference serves a different purpose. | Read Melinoë’s own draft privately. |
| List bookmarks | `discourse_bookmark_list`<br>`mcp:content:read` | No direct equivalent. | Return Melinoë’s visible bookmarks privately. |
| List notifications | `discourse_notification_list`<br>`mcp:content:read` | No direct equivalent. | Return Melinoë’s visible notifications privately. |
| List private messages | `discourse_list_private_messages`<br>`mcp:private-messages:read` | No direct equivalent. | List Melinoë’s permitted mailboxes privately. |
| Read private message | `discourse_read_private_message`<br>`mcp:private-messages:read` | No direct equivalent. | Require Melinoë’s membership and a private conversation. |
| List Chat channels | `chat_channel_list`<br>`chat:read` | No direct equivalent. | Private read as Melinoë. |
| Get Chat messages | `discourse_get_chat_messages`<br>`chat:read` | No direct equivalent. | Use Melinoë’s channel access without marking messages read. |
| Save draft | `discourse_save_draft`<br>`mcp:drafts:write` | No direct equivalent. | Melinoë writes privately. Apply the Agent approval setting. |
| Delete draft | `discourse_delete_draft`<br>`mcp:drafts:write` | No direct equivalent. | Melinoë writes privately. Apply the Agent approval setting. |
| Update user | `discourse_update_user`<br>`mcp:profile:write` | No direct equivalent. | Melinoë writes privately. Apply the Agent approval setting. |
| Set user status | `discourse_user_status_set`<br>`mcp:content:write` | No direct equivalent. | Melinoë writes privately. Apply the Agent approval setting. |
| Upload file | `discourse_upload_file`<br>`mcp:content:write` | No direct equivalent. | Melinoë writes privately. Apply the Agent approval setting. |
| Create private message | `discourse_create_private_message`<br>`mcp:private-messages:write` | No direct equivalent. | Melinoë sends after confirming the text and recipients. |
| Reply private message | `discourse_reply_private_message`<br>`mcp:private-messages:write` | No direct equivalent. | Melinoë sends after confirmation. Recheck recipients. |
| Invite to private message | `discourse_invite_to_private_message`<br>`mcp:private-messages:write` | No direct equivalent. | Melinoë confirms the invitation and destination. |
| Create Chat message | `chat_message_create`<br>`chat:write` | No direct equivalent. | Melinoë sends. Preserve unrelated composer drafts. |

#### Forum writes and documentation

| Tool | MCP | AI Agent (now) | AI Agent (suggested) |
| --- | --- | --- | --- |
| Create topic | `discourse_create_topic`<br>`mcp:content:write` | No direct equivalent. | Melinoë writes. Apply the Agent approval setting. |
| Create post | `discourse_create_post`<br>`mcp:content:write` | No direct equivalent. | Melinoë writes. Apply the Agent approval setting. |
| Update topic | `discourse_update_topic`<br>`mcp:content:write` | Separate title, category and tag tools cover parts of this action. | Melinoë writes. Apply the Agent approval setting. |
| Update post | `discourse_update_post`<br>`mcp:content:write` | Edit post records Toula as editor. | Keep Toula as editor and verify permission before writing. |
| Close or reopen topic | `discourse_set_topic_closed`<br>`mcp:moderation:write` | Close topic records Toula as actor. | Keep Toula as actor and recheck topic permissions. |
| Pin or unpin topic | `discourse_set_topic_pin`<br>`mcp:moderation:write` | No direct equivalent. | Melinoë writes. Apply the Agent approval setting. |
| Delete or restore post | `discourse_post_set_deleted`<br>`mcp:content:write` | No direct equivalent. | Melinoë writes. Apply the Agent approval setting. |
| Mark or unmark solution | `discourse_solved_solution_set`<br>`discourse-solved:write` | Mark as solved uses the current or approving user. | Keep the current actor for direct and approved calls. |
| Set topic vote | `discourse_topic_voting_vote_set`<br>`discourse-topic-voting:write` | No direct equivalent. | Melinoë writes. Apply the Agent approval setting. |
| Toggle post reaction | `discourse_reactions_post_reaction_set`<br>`discourse-reactions:write` | No direct equivalent. | Melinoë writes. Apply the Agent approval setting. |
| List unindexed documentation topics | `discourse_documentation_index_list_unindexed_topics`<br>`discourse-doc-categories:read_index` | No direct equivalent. | Check Melinoë’s documentation permissions privately. |
| Edit documentation index | `discourse_documentation_index_patch`<br>`discourse-doc-categories:write_index` | No direct equivalent. | Melinoë acts after mandatory confirmation. |

#### Moderation and accounts

| Tool | MCP | AI Agent (now) | AI Agent (suggested) |
| --- | --- | --- | --- |
| Get review queue count | `discourse_get_review_queue_count`<br>`mcp:moderation:read` | List reviewables provides queue context. | Use Melinoë’s review queue access privately. |
| List reviewables | `discourse_list_reviewables`<br>`mcp:moderation:read` | List reviewables uses the context user’s queue permissions. | Use Melinoë’s queue access privately. Keep authorized triage separate. |
| List reviewable topics | `discourse_list_reviewable_topics`<br>`mcp:moderation:read` | No direct equivalent. | Use Melinoë’s review queue access privately. |
| Get reviewable | `discourse_get_reviewable`<br>`mcp:moderation:read` | List reviewables returns queue summaries. | Use Melinoë’s review queue access privately. |
| Perform reviewable action | `discourse_perform_reviewable_action`<br>`mcp:moderation:write` | Toula acts with the context user’s queue permissions. | Keep Toula as actor. Preserve human-only decisions. |
| Get user moderation summary | `discourse_get_user_moderation_summary`<br>`mcp:moderation:read` | No direct equivalent. | Use Melinoë’s review queue access privately. |
| Get post revision | `discourse_get_post_revision`<br>`mcp:moderation:read` | No direct equivalent. | Use Melinoë’s review queue access privately. |
| Suspend user | `discourse_suspend_user`<br>`mcp:moderation:write` | Human reviewer acts after mandatory approval. | An authorized human reviewer acts after approval. |
| Unsuspend user | `discourse_unsuspend_user`<br>`mcp:moderation:write` | No direct equivalent. | An authorized human reviewer acts after approval. |
| Silence user | `discourse_silence_user`<br>`mcp:moderation:write` | Human reviewer acts after mandatory approval. | An authorized human reviewer acts after approval. |
| Unsilence user | `discourse_unsilence_user`<br>`mcp:moderation:write` | No direct equivalent. | An authorized human reviewer acts after approval. |
| List user accounts | `discourse_list_users`<br>`mcp:users:read` | List users has different filters and output. | Check Melinoë’s staff permissions privately. |
| Create user account | `discourse_create_user`<br>`mcp:users:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Manage user activation | `discourse_manage_user_activation`<br>`mcp:users:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |

#### Groups, categories and tags

| Tool | MCP | AI Agent (now) | AI Agent (suggested) |
| --- | --- | --- | --- |
| List groups | `discourse_list_groups`<br>`mcp:groups:read` | No direct equivalent. | Use Melinoë’s group permissions privately. |
| Get group | `discourse_get_group`<br>`mcp:groups:read` | No direct equivalent. | Use Melinoë’s group permissions privately. |
| List group members | `discourse_list_group_members`<br>`mcp:groups:read` | No direct equivalent. | Use Melinoë’s group permissions privately. |
| List group posts | `discourse_list_group_posts`<br>`mcp:groups:read` | No direct equivalent. | Use Melinoë’s group permissions privately. |
| List group membership requests | `discourse_list_group_membership_requests`<br>`mcp:groups:read` | No direct equivalent. | Use Melinoë’s group permissions privately. |
| Create group | `discourse_create_group`<br>`mcp:groups:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Update group | `discourse_update_group`<br>`mcp:groups:write` | No direct equivalent. | Melinoë writes. Confirm changes to privileges and admission. |
| Delete group | `discourse_delete_group`<br>`mcp:groups:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Manage group members | `discourse_manage_group_members`<br>`mcp:groups:write` | No direct equivalent. | Melinoë writes. Confirm every grant under the proposed policy. |
| Invite group members | `discourse_invite_group_members`<br>`mcp:groups:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Manage group owners | `discourse_manage_group_owners`<br>`mcp:groups:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Manage group membership | `discourse_manage_group_membership`<br>`mcp:groups:write` | No direct equivalent. | Melinoë writes privately. Apply the Agent approval setting. |
| Handle group membership request | `discourse_handle_group_membership_request`<br>`mcp:groups:write` | No direct equivalent. | Melinoë decides on the selected request. Confirm grants. |
| Get category | `discourse_get_category`<br>`mcp:categories:read` | Private category settings lookup with management rights. | Keep the private management check. |
| Create category | `discourse_create_category`<br>`mcp:categories:write` | Melinoë directly or the reviewer after approval. | Keep the current actor for direct and approved calls. |
| Update category | `discourse_update_category`<br>`mcp:categories:write` | Melinoë directly or the reviewer after approval. | Keep the current actor for direct and approved calls. |
| Delete category | `discourse_delete_category`<br>`mcp:categories:write` | Melinoë directly or the reviewer after approval. | Keep the current actor for direct and approved calls. |
| List tag groups | `discourse_list_tag_groups`<br>`mcp:tag-groups:read` | No direct equivalent. | Check Melinoë’s tag management rights privately. |
| Get tag group | `discourse_get_tag_group`<br>`mcp:tag-groups:read` | No direct equivalent. | Check Melinoë’s tag management rights privately. |
| Create tag group | `discourse_create_tag_group`<br>`mcp:tag-groups:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Update tag group | `discourse_update_tag_group`<br>`mcp:tag-groups:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Delete tag group | `discourse_delete_tag_group`<br>`mcp:tag-groups:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |

#### Site administration and Data Explorer

| Tool | MCP | AI Agent (now) | AI Agent (suggested) |
| --- | --- | --- | --- |
| List site settings | `discourse_list_site_settings`<br>`mcp:site-settings:read` | Search settings and Read site setting cover parts of this lookup. | Use Melinoë’s admin access privately. |
| Update site setting | `discourse_update_site_setting`<br>`mcp:site-settings:write` | Change site setting already supports reviewed changes. | Require admin rights and approval. Preserve plugin vetoes. |
| List reports | `discourse_list_reports`<br>`mcp:reports:read` | No direct equivalent. | Check Melinoë’s staff permissions privately. |
| Get report | `discourse_get_report`<br>`mcp:reports:read` | No direct equivalent. | Check Melinoë’s staff permissions privately. |
| Get setup guide | `discourse_get_setup_guide`<br>`mcp:site-settings:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Get source version | `discourse_source_version`<br>`mcp:repository:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Read source | `discourse_read_source`<br>`mcp:repository:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Search source | `discourse_search_source`<br>`mcp:repository:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| List authoring guides | `discourse_list_authoring_guides`<br>`mcp:repository:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Read authoring guide | `discourse_read_authoring_guide`<br>`mcp:repository:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Get query | `discourse_get_query`<br>`mcp:data-explorer:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Run query | `discourse_run_query`<br>`mcp:data-explorer:read` | No direct equivalent. | Check Melinoë’s permission to run this query privately. |
| Create query | `discourse_create_query`<br>`mcp:data-explorer:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Update query | `discourse_update_query`<br>`mcp:data-explorer:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Delete query | `discourse_delete_query`<br>`mcp:data-explorer:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |

#### Themes and webhooks

| Tool | MCP | AI Agent (now) | AI Agent (suggested) |
| --- | --- | --- | --- |
| List themes | `discourse_list_themes`<br>`mcp:themes:read` | Appearance tools cover a different workflow. | Use Melinoë’s admin access privately. |
| Get theme | `discourse_get_theme`<br>`mcp:themes:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Create theme | `discourse_create_theme`<br>`mcp:themes:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Update theme | `discourse_update_theme`<br>`mcp:themes:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Delete theme | `discourse_delete_theme`<br>`mcp:themes:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Install theme | `discourse_install_theme`<br>`mcp:themes:write` | Install popular theme covers a limited selection. | Admin requester confirms the source. Execute in the background. |
| Sync remote theme | `discourse_sync_remote_theme`<br>`mcp:themes:write` | No direct equivalent. | Admin requester confirms the remote. Execute in the background. |
| Set theme code | `discourse_set_theme_code`<br>`mcp:themes:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Upload theme asset | `discourse_upload_theme_asset`<br>`mcp:themes:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Update theme setting | `discourse_update_theme_setting`<br>`mcp:themes:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Update theme translations | `discourse_update_theme_translations`<br>`mcp:themes:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| List webhooks | `discourse_list_webhooks`<br>`mcp:webhooks:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Get webhook | `discourse_get_webhook`<br>`mcp:webhooks:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| List webhook deliveries | `discourse_list_webhook_events`<br>`mcp:webhooks:read` | No direct equivalent. | Use Melinoë’s admin access privately. |
| Create webhook | `discourse_create_webhook`<br>`mcp:webhooks:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Update webhook | `discourse_update_webhook`<br>`mcp:webhooks:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Delete webhook | `discourse_delete_webhook`<br>`mcp:webhooks:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Ping webhook | `discourse_ping_webhook`<br>`mcp:webhooks:write` | No direct equivalent. | Melinoë acts after mandatory confirmation. |
| Redeliver webhook event | `discourse_redeliver_webhook_event`<br>`mcp:webhooks:write` | No direct equivalent. | Admin requester confirms one delivery. Record the outcome. |

### Reference feature inventory

These 25 items describe the scope of PR #47652. The seven proposed PRs above group the work by the decisions each change depends on.

#### Forum and personal tools

1. Topic and post reads support pages, selected posts, exact IDs, replies, recent posts and view statistics.
2. Topic listings and search gain dedicated topic and post results. Agent Hot uses native Hot. MCP retains daily Top.
3. Forum writes cover topic creation, replies, metadata, pins, deletion and recovery. Edit and close keep their existing actor model.
4. Category tools share the category operations. Visible child counts and permission labels depend on the requester. Deletion checks the expected name.
5. List tags still uses public counts in the reference PR. Tag-group tools add search, listing, detail and management.
6. PM tools cover mailbox and message reads, creation, replies and invitations. The approval records the intended recipients.
7. Draft operations check ownership, sequence and PM scope. The shared write path coordinates concurrent saves.
8. Bookmarks and notifications filter private sources, including references to Chat and moderation records.
9. Profile tools cover identity, directory, summaries, activity, posts, status and updates. Uploads use the requester’s permissions.
10. Account tools cover staff search, creation, activation and deactivation. Approval binds the account ID.

#### Moderation and administration

11. Moderation tools expose queue counts, reviewable details, topic lists, user summaries and revisions. They filter sensitive signup and email data.
12. Staff can suspend, silence or clear restrictions. The approval records the account and checks the restriction before clearing it.
13. Group tools cover rosters, posts, membership, ownership, invitations and requests. The reference checks specific privilege grants before requiring confirmation.
14. Settings and reports apply staff permissions. Setting changes check credentials and plugin vetoes. Scheduled reports have their own audience limits.
15. Webhooks support configuration, delivery history, ping and redelivery. Reservations coordinate attempts across the admin UI and tool calls.
16. Theme tools cover configuration, code, assets, translations, installation and sync. Background jobs record execution separately from approval.
17. Setup and source tools expose the setup guide, repository revision, file reads, search and authoring guides to administrators.

#### Bundled plugins

18. Chat tools list channels, read messages and send messages. Tool writes preserve drafts. Only the MCP reader updates view state in the reference.
19. Data Explorer tools manage and run saved queries. Documentation tools read and edit the index and find missing topics.
20. Events, Solved, Reactions and Topic Voting support upcoming events, accepted answers, reaction toggles and votes.

#### Tool configuration and execution

21. Manage tools registers local capabilities. Aliases support older calls and saved selections. Validation checks for duplicate function names.
22. The Agent runtime adapts structured arguments for Gemini, Cohere and XML calls.
23. Approval records distinguish the requester from the reviewer. Replay checks configuration, permissions, target identity and audience where applicable.
24. Forum and Chat notices link to the full proposal when needed. Execution and follow-up have separate recovery paths.
25. The reference PR rechecks the audience before publishing protected output. This streaming change is outside the scope of PR #47761.

### C4 diagrams

#### 1. System context

![C4 system context for Discourse MCP and AI Agents](docs/images/mcp-tools-aiagent-tools/47652-c4-context.png)

#### 2. Containers

![C4 containers showing the Discourse web client, Rails application, Sidekiq, Redis, and PostgreSQL](docs/images/mcp-tools-aiagent-tools/47652-c4-containers.png)

#### 3. Tool execution components

![C4 components showing MCP, AI Agent, and workflow paths converging on shared Ruby operations](docs/images/mcp-tools-aiagent-tools/47652-c4-components.png)

### Reference implementation map

The reference PR maps 104 core and 15 bundled plugin registrations to 118 Agent classes. `Read` handles two operations. This table uses the reference PR’s canonical names without the `discourse_` prefix. Existing and New describe the Agent class relative to the PR’s base. The last column identifies the operation or model to check when implementing the plan.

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

The reference PR publishes these 19 older names under the same policies as their canonical names. Count each pair once.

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
