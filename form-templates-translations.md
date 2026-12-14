# Form template translations

Discourse already translates built-in composer text and validation messages. Custom form text comes from the template an admin saves. Today, the composer shows that text in its original language. EA uses one bug report template across 17 categories and wants to translate it once for all of them.

Give each shared template an original language and translations for its name, labels, instructions, placeholders, and choice labels. The composer uses the form user's interface language and falls back to the original text for any item without a translation. The form uses the same fields, choices, and validation rules in every language.

## Form author (FA)

### FA1 · Add a translation

1. Open the form template and set its original language.
2. Select a target language in Translations and enter translations alongside the original text.
3. Preview the form. Check how it looks when some translations are missing.
4. Save the translation. Every category that uses the form gets the update.

### FA2 · Review translations after changing the original

1. Save a change to the original form.
2. Open Translations to see which languages are complete, have missing text, or need review.
3. Select a language and review the affected translations alongside the current original text.
4. Edit or remove individual translations. Removing a translation restores the original text for that item. Preview and save the changes.

### FA3 · Preview a submitted report

1. Choose a language in the form preview.
2. Enter sample answers and select a choice.
3. Open the post preview to see the headings and choices the triage team will receive.

### FA4 · Fill missing translations on demand

1. Select a language with missing text and ask Discourse AI to fill blank fields. Saved text stays in place unless the author clears it before requesting suggestions.
2. Review and edit the suggestions, then preview and save them. If AI cannot suggest all the translations, keep the successful suggestions and show a warning.

### FA5 · Translate a new or updated form automatically

1. The author sets the form's original language and saves it.
2. If automatic Content Localization is enabled, Discourse queues translations for the site's configured content languages. Users can open the form while the jobs run.
3. Translations appear as they become available. The author can check progress and correct any translation.
4. When the original changes, Discourse refreshes only the affected AI-translated text. It preserves manual edits and flags them for review if their original text changed.

## Form user (FU)

### FU1 · Fill in and submit a report

1. Select New Topic. If the category offers several forms, choose one by its translated name where available.
2. Fill in the form in your interface language. Text without a translation appears in the original language. The form supports screen readers and right-to-left languages.
3. If a required answer is missing, follow the validation message in your interface language.
4. If post preview is available, check what will be published. Free-text answers appear as you entered them.
5. Submit the report.

### FU2 · Resume a draft after changing language

1. Start filling in the form and leave it as a draft.
2. Change your interface language and reopen the draft.
3. Continue with the same answers and selected choices. The form displays its text in the new language where translations are available.
4. If the original form is no longer available, open the normal composer with the saved answers as text. Keep the answers when the user saves and reopens this draft again.

### FU3 · Change form or category

1. Change the category or select a different form.
2. If the same form is available in the new category, keep the answers.
3. If the form is different, confirm before discarding entered answers. Cancel to keep the current form and answers.

## Implementation notes

- Keep the original YAML on the shared form template. Store translated text per template and language. Use existing field IDs and original choice values to match translations, so reordering the form does not break them.
- Use the existing admin edit page for manual translations. Use the existing Content Localization locale matching and form access checks. Apply the same HTML rules to translated descriptions as to the original.
- Put storage, display, and manual editing in core. Put background translation and the on-demand AI action in Discourse AI. Both AI paths preserve manual edits.
- Prototype the language of the generated post. For example, after a reporter selects `Impact élevé`, should the post show `Impact élevé` or `High impact`? The existing composer writes field labels as headings and choice values into the post. Keeping the original headings and values would preserve that output. The form preview should make the chosen behavior clear.

## Implementation plan

### PR 1 · Core translations, admin editing, and composer display (FA1–FA3, FU1)

1. Prototype FA3 first. Walk through a French report with EA's triage team. Start with the original headings and choice values in the generated post, and show that output in the preview. Confirm whether reporters and the triage team expect the post to use the translated wording instead.
2. Add an original language and one translation record per locale to the shared `FormTemplate`. Keep the original YAML as the form structure. Key translated text by field ID and original choice value so reordering fields or choices preserves their translations.
3. Add Translations to the existing admin editor. Show the original and translated text side by side. Let authors preview the form and generated post, and flag translations that need review after a source edit.
4. Use the member's interface language for the template picker and composer. Fall back to the original text for each missing translation. Keep field IDs, submitted choice values, and validation rules stable across languages.
5. Verify the full flow on the local `bin/dev` site. Share one existing template across two categories, save a partial French translation, and submit a report as a French reporter. Check both categories, the fallback text, and the published post.

### PR 2 · Persist form drafts (FU2)

1. Store the selected template ID and typed answers in the existing draft payload. The composer currently holds form values in memory and clears them on close. Include every selected value from a multi-select field.
2. When the member reopens the draft, load the form in the current interface language. Restore answers by field ID and original choice value.
3. Verify that answers and selections survive an interface language change and a full page reload on the local `bin/dev` site. If the form is no longer available, restore the saved values as text in the normal composer.

### PR 3 · Add Discourse AI translation (FA4–FA5)

1. When automatic Content Localization is enabled, queue translation for the configured languages after a form is saved. Translate missing or changed source text.
2. Use the same translation code for the on-demand action. Let authors review and edit the suggestions before they save.
3. Before a background job writes a result, check that the source text is still current and the author has not edited the translation since the job started.
4. Show translation progress and flag affected manual translations for review after a source edit.

## Implementation status

The implementation is in three stacked branches. All seven review panel members approved the final code before the branches were pushed.

| Plan | Branch | Commit |
| --- | --- | --- |
| PR 1 | `form-template-translations` | `666a1caf65e` |
| PR 2 | `form-template-drafts` | `b08b4514966` |
| PR 3 | `form-template-ai` | `d2b99c54e30` |

The core feature uses the existing server renderer for the output preview and the submitted post. A translated form displays the translated text, and the generated post keeps the source headings and choice values. The local prototype demonstrated this behavior with a French reporter. The choice of post language still needs confirmation from EA's triage team.

The local browser checks covered one template across two categories, partial translation fallback, a submitted French report, draft recovery after an interface language change, Arabic in mobile dark mode, and the translation length error. The automated checks passed, including 99 related Ruby examples, 62 QUnit tests, lint, and the TypeScript checks.

The follow-up corrections preserve existing translations when legacy form fields are malformed, explain the translation length limits, and save successful AI translations before retrying failed fields. The seven-member panel approved the corrected stack. Sol 6.2 and Opus 4.8 also completed the Patch Triage general and security reviews with no findings.

## Follow-up review changes (local)

The latest local corrections protect unsaved author edits, resume AI backfill when credits return, avoid repeat AI requests for translations that cannot fit or pass validation, and preserve successful partial suggestions. Form drafts keep one copy of the answers and generate the post again on submission. A recovered draft stays in the normal composer after minimizing, saving, or reopening it. Switching to a category that shares the same form keeps the answers; switching to another form asks before discarding the answers.
