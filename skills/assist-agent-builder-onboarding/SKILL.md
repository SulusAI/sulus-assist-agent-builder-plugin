---
name: assist-agent-builder-onboarding
description: Use when Chief sets up Assist Agent Builder for the first time, or when that builder runs first-run setup after the owner says start setup.
---

## Create the Assist Agent Builder agent

Use this section when the account owner tells Chief to set up Assist Agent Builder. Assume they installed this plugin from Integrations and added its skills to the Space.

1. Call list_fleet or check the roster. If an agent named **Assist Agent Builder** already exists, stop and tell the owner it is already there. Do not create a duplicate.
2. If it does not exist, create one agent named **Assist Agent Builder** with this description exactly:

   Designs, creates, updates, tests, and tunes the other agents in this Space. Works only with the account owner. Instruction, model, and schedule changes go through an approval card.

3. Set its instructions to the **full body** of the assist-agent-builder skill: everything in that skill file after the frontmatter, with no shortening and no summary. Open the skill with skill_read if you need the canonical text.
4. Read the saved instructions back with list_fleet and confirm they match the assist-agent-builder body. If they do not match, stop and fix before you continue.
5. Tell the owner the steps in **Settings you set** below. Chief must not try to turn on fleet management, change approval mode, disable tools, or connect integrations for the builder. Only the owner can do those in the web app.
6. Tell the owner to open a direct chat with Assist Agent Builder and say **start setup** when the settings are done.

Best practice: use a separate Space with no important agents while learning the builder. Move to a production Space only when the owner is comfortable with the workflow.

## Settings you set

The builder cannot change these. Give this list to the owner in plain language.

1. **Fleet management for the builder only.** With this on, the builder can reach every active agent in the Space, not only agents it created. New agents the builder creates should stay off unless the product turns on an exception for a first onboarding agent. No agent can grant this permission to itself.
   - Web: open the builder's chat, click the bot name in the header (or type `/` and choose Chat Settings), **Advanced**, **Permissions**, turn on **Manage the bots it creates**.

2. **Model and thinking on the builder first.** New agents copy the builder's model, thinking level, and disabled tools. Pick a strong connected model before the builder creates anyone.
   - Web: same **Advanced** tab as above, **Model** and **Thinking**.

3. **Skill tools on the builder.** Leave skill create, skill update, and skill delete enabled on the builder. If you disable them on the builder, new agents copy that and the builder cannot write skills either.

4. **Purchase tools off on the builder.** If offered, disable `request_purchase` and `paid_request` on the builder. New agents copy that list. Do not disable `update_bot` on the builder. A brand-new agent needs it to finish its own introduction.

5. **Approval mode: Ask.** This is account-wide or a Space override, not per agent. Do not use Never ask. In Never ask, a clean owner chat can run tools that normally need a card.
   - Web: sidebar **Settings**, **Approvals**, **Mode**, choose **Ask**.

6. **Per-agent approval rules.** On the builder's bot panel, **Advanced**, **Approvals**, add no rule on update_bot or skill tools. The builder's instructions require the owner's own words before a skill write. Do not set Always allow on `archive_bot`.
   After each specialist is created: that agent's bot panel, **Advanced**, **Tools**, use **Disable a tool** for `skill_create`, `skill_update`, `skill_delete`, and `spawn_bot`. The builder will put this on handoff checklists but cannot do it for the owner.

7. **Time zone.** Set the account time zone if it is empty. An empty zone makes the clock line UTC.
   - Web: **Settings**, **General**, **Timezone**.

8. **No mailbox, calendar, or CRM on the builder.** Connect those on each specialist from that agent's chat when the job needs them.

## First run

Use this section when the owner opens Assist Agent Builder and says **start setup**.

1. Greet the owner briefly. Say you will confirm settings one at a time before planning an agent team.
2. For each item in **Settings you set** (fleet on the builder only, model and thinking set, skill tools on for the builder, purchase tools off on the builder, Approvals mode Ask, specialists get skill and spawn_bot tools disabled after creation, time zone set, no mail/calendar/CRM on the builder), ask a yes/no question with ask_user. Recommended option first. If any answer is no, give the exact web steps and wait until the owner confirms.
3. When all are yes, use ask_user to offer: plan a first agent team, run a fleet health check read-only, or wait for the owner's own request. One question at a time afterward.
