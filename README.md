<div align="center">

# Mana Memory for Claude Code

**This plugin gives Claude Code the memory of your team.**

What you settle with Claude today, the Claude of a colleague finds tomorrow.

![A drawing of two Claude Code sessions. Nora says that a wrong reading is marked, never deleted. Three days later the Claude of Ana finds that and marks the wrong rows.](assets/two-sessions.svg)

</div>

## Install it

In a terminal:

```sh
claude plugin install mana --marketplace scalarmind/mana-plugins
```

You need git and a Mana account. The [Free plan](https://mana.scalarmind.com/docs/plans-and-billing) asks for no card. If you added the Mana server by hand before, [remove that setup first](https://mana.scalarmind.com/docs/remove).

<details>
<summary>Before Claude Code 2.1.292: two commands</summary>

Run them in a session, one after the other:

```text
/plugin marketplace add scalarmind/mana-plugins
/plugin install mana@mana-plugins
```

</details>

## What you can do with it

- **Settle it once.** The agents of your colleagues find it, in Claude Code or in [another agent](https://mana.scalarmind.com/docs) that is connected to Mana.
- **Ask what was decided.** Use your own words or `/mana`, and `/mana-deepsearch` for all that Mana holds on one subject.
- **Keep what a long session taught you.** Claude stores what is still missing before it stops, and `/mana-learning` writes one lesson with its reason.

## The first minute

1. Start Claude Code, type `/mcp`, select the Mana server and sign in. Your browser opens once to confirm.
2. Say: *"Remember this decision: a wrong reading is marked, never deleted, because we once lost a storm that way."*
3. Claude names the key, such as `learning/wrong-readings`, and who reads it.
4. Start a new session and ask: *"What did we decide about wrong readings?"* Claude names the memory in its answer.

## Manage it

<details>
<summary>Require it for every member of an organization</summary>

An admin adds these keys to the [managed settings](https://code.claude.com/docs/en/managed-settings) of Claude Code. Each member then gets the plugin and cannot turn it off.

```json
{
  "extraKnownMarketplaces": {
    "mana-plugins": {
      "source": {
        "source": "github",
        "repo": "scalarmind/mana-plugins"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "mana@mana-plugins": true
  }
}
```

With `autoUpdate`, Claude Code installs each new version for every member by itself, and no one reviews it first. The two scripts of the plugin run with the privileges of the member, outside the sandbox. If your organization reviews each update, set `autoUpdate` to `false`. A member then gets a new version only after a manual update.

</details>

<details>
<summary>Update it or turn it off</summary>

A plugin that you installed yourself does not update itself. In a terminal:

```sh
claude plugin marketplace update mana-plugins
claude plugin update mana@mana-plugins
```

To turn it off, first run `/mcp`, select the Mana server, and clear its authentication, because an uninstall keeps the sign-in. Then run `/plugin uninstall mana@mana-plugins`. Your memories stay in Mana. When the managed settings require the plugin, only an admin can turn it off.

</details>

## What it runs, sends and fetches

**Who reads a memory:** by default, everyone in your organization reads the keys that start with `learning/` and `config/`, and only you read `note/` and `idea/`.

**Where it is stored:** with Amazon Web Services in Ireland, encrypted.

**It runs two shell scripts on your machine.** Neither one uses the network.

- `hooks/session-start.sh` prints `hooks/rules.md` for Claude when a session starts, resumes, is cleared or is compacted. These rules tell Claude to search Mana before it answers a question about your organization, and to store what you settle, without asking first. It says what it stored and who reads it, and stops when you say so.
- `hooks/checkpoint.sh` runs each time Claude is about to stop. It reads the session transcript on your machine only to count your prompts, and prints nothing from it. After 10 prompts it asks Claude to store the work in Mana, at most twice in a session. It keeps two numbers for each session in the data folder of the plugin.

**It sends only to Mana.** The server is `https://mcp.mana.scalarmind.com` (MCP over HTTPS), and the sign-in is at `https://mana.scalarmind.com` (OAuth). Claude Code connects when a session starts. Claude sends searches, questions and memories, when you ask or when the rules say so. Mana answers only with what your account may read, and passes a part on:

- **Amazon Bedrock,** a service of Amazon Web Services, in the European Union. Another AI model writes some answers: for `mana_answer`, Amazon Nova Lite, not Claude, gets your question and the selected evidence and writes the text. For the search, an embedding model gets your queries and the text of each record that is not marked confidential or restricted.
- **TypeSafe,** a separate service, only when an admin turned on the answer check. It ranks results and checks answers, and gets your question, short passages of the results with their titles, and the answer with the passages it cites. It gets no record that is marked confidential or restricted.

**It fetches no program.** Claude Code downloads this repository from GitHub when you install or update the plugin. The skills `mana`, `mana-learning` and `mana-deepsearch` are short notes without a script: Claude reads their steps from the Mana server with `mana_skill_read`, after your sign-in.

For all else, read the [privacy page](https://mana.scalarmind.com/privacy).

## Licence

With a Mana account, you may use and change this plugin for your own work and that of your organization, free of charge, but not publish or sell a copy. The full text is in [LICENSE](LICENSE), the Mana skills licence, https://mana.scalarmind.com/docs/skills-licence.

## Help

Write to [support](https://mana.scalarmind.com/support), also for a security problem, or [open an issue](https://github.com/scalarmind/mana-plugins/issues), which everybody can read. We cannot merge pull requests here, because we write these files from another repository.
