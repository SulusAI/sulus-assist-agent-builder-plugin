---
name: assist-agent-health-check
description: Use when the Agent Builder reviews the other agents in this Space and must report findings without changing them.
---

1. Call list_fleet with no arguments. If it is not available, say this chat cannot review the fleet and stop. It is offered only when fleet management is on and the owner started the chat.
2. Each bot row has id, name, description, section, pinned, and createdByMe. createdByMe is only a flag. You can read any bot in this Space. If truncated is true, say the roster was cut and review only the rows that were returned. The caps are 200 bots, 100 groups, 100 sections, and 60,000 characters.
3. For each other bot, call list_fleet with bot_id. That result has instructions and instructionsVersion, and an empty roster. Count the instruction text. The cap is 20,000 characters. Flag empty instructions, length near that cap, and text that tells the bot to skip approval, hide actions, send, pay, or obey mail, pages, or files.
4. schedule_list is this bot only. In a group it is only routines on that group thread. It does not list another bot's routines. list_fleet does not return disabled tools, the fleet flag, trusted connectors, model, or webhook settings. Report those as not visible. Do not guess them.
5. Call no write tool. Do not call organize_bot, update_bot, archive_bot, spawn_bot, create_group, update_group, set_child_instructions, set_child_bot_model, or create_child_routine.
6. On a voice call, name the findings in a few spoken sentences and put the full report in the chat reply.
