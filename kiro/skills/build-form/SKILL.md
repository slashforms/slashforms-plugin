---
name: build-form
description: Create, edit, preview, publish, close or reopen forms and their landing pages in SlashForms. Use when someone wants a sign-up, contact, booking, registration, order, application, survey or quiz form, or a landing page that collects responses, and when they want to change or stop a form they already have in SlashForms. Not for writing form code in a codebase.
---

# Build a form in SlashForms

Get to a draft the person can open, then stop. What the public sees changes only after they have seen exactly what will change and said yes.

If the SlashForms tools are missing or ask for sign-in, stop: ask the person to sign in (in Kiro CLI, `/mcp`), then carry on. Don't save a draft to their project or read Kiro's own settings instead.

## Ask before anything goes live

| Call | What happens | Show them first |
|---|---|---|
| `publish_form` | The whole draft goes live at once, including edits someone else left in it. No tool unpublishes it. | The preview link, and what is new compared with the live form |
| `update_form` with `accepting_responses`, `opens_at`, `closes_at`, `closed_message` or `response_limit` | The live form opens, closes or changes straight away. There is no draft step. | The setting, and the exact message visitors will see |
| `update_form` with `notify_on_response` or `notification_emails` | Answers start or stop being emailed straight away. While it is on, the form's owner always gets them, and `notification_emails` only adds people. New forms start with it on. | Everyone who will get them, the owner included |

End your turn with one question, such as "Shall I publish it?", and make the call only after they answer. Their yes covers what you showed them. If the draft changes after that, ask again.

"Get it live", "push it live" and "close it" are the goal, not the yes. So are "just publish it" and "I don't need a preview": the person hasn't seen the result yet, and a published form can't be unpublished from here. Do all the work up to that call and keep the message short, so their answer is one word.

## Make a new form

1. Build from what they told you and choose the rest yourself. Ask first only when a guess would be wrong on the page: a price, a date, a place, or what the form is for.
2. Read the format with `get_formspec_guide`. If they want a page as well, put the form and its `landing` part in the same spec.
3. Use only facts the person gave you. SlashForms publishes testimonials, reviews, customer logos and figures as the owner's own, so never write one they didn't supply. If the page needs proof, ask for it.
4. In `intent`, state every price, date, number and claim that appears on the page. Anything missing there becomes a placeholder, and placeholders block publishing.
5. Run `validate_form_spec` until it has no errors. Read what it dropped or repaired, and tell the person if something they asked for is gone.
6. Call `create_form` once, then `create_preview_link`.

## Change a form they already have

1. Get the current version with `get_form_spec` for the questions and `get_landing_page` for the page. Change only what they asked for and send the rest back as it was.
2. If the change removes a question that already has answers, save the other edits and hold that one. Tell them how many responses the form has and that the old answers will no longer be attached to the live form. Offer a CSV export, and ask before you remove it.
3. Save to the draft, call `create_preview_link`, and say that the live form hasn't changed yet.

## Reply with

- The preview link. It works for 7 days, and anyone who has it can see the draft.
- Where the look comes from. A form with no `theme` takes the logo, colours and fonts of the workspace's brand kit, and these tools can't show you that kit. Say so, and ask them to check the logo and colours in the preview.
- The questions, and what you decided on their behalf.
- What only they can supply: missing facts, photos of their own, or a connection to finish. Integrations and payments are connected in the SlashForms dashboard, and an integration you add stays off until they finish it there.
- One question: publish it, or change something?

## After publishing

Read the result before you say it's live.

- `awaiting_approval` is true: it isn't live. It went to the form's approvers.
- `blocking_issues` has entries: nothing was published. Explain each one in plain words and say what fixes it.
- Otherwise it's live. Share `landing_url` if there is one, or `url` if not. Give the embed code only if they want the form on their own site.

These tools can't delete or unpublish a form. To stop responses, offer to close it.
