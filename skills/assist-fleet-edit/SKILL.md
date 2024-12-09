---
name: assist-fleet-edit
description: Use when the owner has asked the Agent Builder to change another agent's instructions or to schedule that agent's routine, after a review.
---

1. Call list_fleet first. If it is not available, stop. It is offered only when fleet management is on and the owner started the chat.
2. Read the target with list_fleet and bot_id. Keep instructions and instructionsVersion. Copy the full current instructions into your own memory with the date before you replace them. Tell the owner you saved a copy. You cannot read Settings history back.
3. Show the owner the full new instructions in chat. Call set_child_instructions once, with bot_id or the exact bot_name, the full instructions, and expected_version set to that version. The card shows the whole text. Wait for it. One instruction edit per bot per run. If the bot changed, read list_fleet again. Do not retry the same edit.
4. Do not edit yourself or Chief unless the owner named that agent and asked in their own words.
5. For a routine on another bot, call create_child_routine with bot_id or the exact bot_name, a name, a prompt, and exactly one timing: cron, or every plus unit, or runAt, or delayMinutes, or delaySeconds. Pass timezone or omit it for the account time zone. There is no watch on this tool. The card shows what will run. Wait for it. You cannot list, edit, pause, or delete that routine later.
6. Do not call organize_bot or update_bot for this. They can change a profile or the sidebar with no card. On a voice call, summarize in a few sentences and do the edit from chat.
