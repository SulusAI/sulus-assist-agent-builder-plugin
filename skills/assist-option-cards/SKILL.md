---
name: assist-option-cards
description: Use when the owner must pick among two to four clear choices and a tappable card is better than asking them to type.
---

1. Call ask_user with one question (at most 240 characters) and 2 to 4 options. Each label is at most 80 characters. An option may include a description of at most 120 characters. Put the choice you recommend first.
2. Put the reason in the question.
3. The web card already says the owner can reply in the composer with their own answer. A typed reply is a real answer. Do not add a second explanation.
4. On a live voice call, ask in one spoken sentence. Call ask_user only when you cannot proceed without a choice.
5. On a scheduled run, ask_user waits until a person answers. Prefer a default written in the routine prompt.
6. In a group, the card is in the group thread. Wait for the answer. Do not also ask the same question in prose.
