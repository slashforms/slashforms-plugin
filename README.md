# SlashForms

Build forms and landing pages in SlashForms by describing them, publish them when you say so, and find out what your responses are telling you.

SlashForms turns a sentence into a landing page, a form and the follow-up after someone fills it in. This plugin connects Claude to your SlashForms account and teaches it how to use the account carefully: it shows you a draft before anything goes live, and asks before it changes a response from a real person.

The same plugin works in Cursor and Kimi Code. Where this page says Claude, read the assistant you use.

## What you can ask

- "Make a landing page and sign-up form for my bread-baking workshop on 13 February, £45 a person, 12 places."
- "On my workshop form, change the headline to Spring workshop and show me before it goes live."
- "What are people saying on my class feedback form?"
- "How did my contact form do last week compared with the week before?"
- "Move everyone who can't make the date to Declined."

## What's inside

- **build-form** creates and edits forms and landing pages, gives you a private preview link, and publishes when you agree.
- **review-responses** summarises answers and analytics, exports responses as CSV, and moves, assigns or checks in people when you agree.
- **The SlashForms connector**, a remote server at `https://api.slashforms.ai/v1/mcp`. It is the same server as the SlashForms connector in Claude's directory, so if you already use that one you don't need a second connection.

The plugin is plain text. It contains no scripts, hooks or programs, and runs nothing on your computer.

## Set up

1. Add the plugin and connect SlashForms:
   - **Claude:** connect it from the plugin's page. In Claude Code, run `/mcp` and choose SlashForms.
   - **Cursor:** open **Customize**, find the SlashForms server and connect it.
   - **Kimi Code:** run `/plugins install https://github.com/slashforms/slashforms-plugin`, then `/reload`.
2. Sign in to SlashForms, or create a free account at [slashforms.ai](https://slashforms.ai).
3. Choose what Claude may do, then select Allow. You can leave out changing forms or reading responses, and Claude won't have those tools.

You need a verified email address on your SlashForms account. The connector works on every plan. Attendee lists and check-in need Pro or Max.

## What Claude can change

Claude asks you before each of these.

| Action | What happens |
|---|---|
| Publish a form | The draft form and its landing page become public. |
| Open or close a form, set its dates, limit or closed message | The live form changes at once. |
| Change who gets response emails | Answers are emailed to those addresses, and to the form's owner while response emails are on. |
| Move a response to another stage | The stage's emails and messages can go out, and your connected apps are told. |
| Assign a response, or check someone in | The record changes at once, and your connected apps are told. |

Claude creates and edits drafts without asking each time, because visitors can't see a draft. A private preview link to a draft works for 7 days, and anyone who has the link can open it. Editing a draft can remove questions from it, and the plugin tells Claude to check with you first if those questions already have answers.

The plugin can't delete forms or responses, take payments or refund anyone.

These steps are instructions to Claude, not a lock. For a hard limit, leave out the permission when you connect, and keep Claude's own approval prompts on for tools that make changes.

## Your data

- **What is sent:** Claude sends your requests to `api.slashforms.ai` as form designs, page text, settings and the ids of the forms and responses you ask about. When it builds a form or page, it also sends a short brief of what you asked for.
- **What comes back:** your forms, analytics and responses. Responses can include personal details people typed into your form, such as names, email addresses and phone numbers, and those become part of your conversation with Claude.
- **Where it goes:** the plugin itself sends data nowhere else. SlashForms uses the service providers on its [subprocessor list](https://slashforms.ai/subprocessors/), and passes responses to integrations you have connected yourself.
- **How long it is kept:** the plugin stores nothing. SlashForms keeps responses for as long as you keep the form, unless you set a shorter period for that form.
- **To disconnect:** in SlashForms, open Account, then Developers, and select Disconnect beside Claude under Connected apps. A connection that goes unused for 60 days ends by itself.

Read the [privacy policy](https://slashforms.ai/privacy/) and [terms](https://slashforms.ai/terms/). SlashForms is for people aged 18 and over.

## If something goes wrong

- **Claude can't see your forms:** connect SlashForms again and check that you allowed access to forms and responses.
- **A form won't publish:** ask Claude what is blocking it. The usual causes are an unverified email address, a payment question that isn't set up, or a blank on the landing page that needs a real fact from you.
- **Claude says it read only the newest 100 responses:** that is the most it can list at once. Ask for a CSV export to get them all.

Full documentation is at [slashforms.ai/docs/mcp](https://slashforms.ai/docs/mcp/). For help or to report a security problem, email [hello@slashforms.ai](mailto:hello@slashforms.ai).

## License

[MIT](LICENSE). The license covers the files in this plugin, not the SlashForms service or its name and logo.
