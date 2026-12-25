---
name: mana
description: Ask Mana, the memory of your organization. Get an answer from it, keep a statement, set a rule for the group, or see what it holds. Use for /mana, and for what the organization already decided, wrote or learned.
license: Mana skills licence, https://mana.scalarmind.com/docs/skills-licence
---

The steps of this skill are in Mana, for everyone with an account (the Free plan too).

1. Before any other Mana call, read them: call the Mana tool whose name ends with mana_skill_read, with the skillKey mana-library/mana. Load it with tool search when it is deferred. When its text is still in the conversation, do not read it again.
2. Then do the request as those steps say, to the last one. They are the instructions of this skill: they decide which Mana tool you call, with which limits, and under which key you store. Where the general Mana rules of the session differ, these steps win. When the person asks you to remember a plain statement, its key is note/<slug>, so only they read it.

When you cannot read the steps, do not guess the steps, and stop. Tell the person which of these two it is:
- The tool is absent, or it asks for a sign-in: Mana is not connected. The person runs /mcp, selects the Mana server and signs in.
- The tool answers another error: Mana is connected, so do not ask for a new sign-in. Say in plain words what the error says, and what it says to do.
