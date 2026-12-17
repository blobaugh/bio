# Ben Lobaugh's Biography

Public reference material about Ben Lobaugh for AI agents and people.

Ben uses AI agents to help him, and this repository is the single place they all read from, so every tool sounds like him the first time. It is public, so anyone is welcome to read it.

- **Agents:** start with [AGENTS.md](AGENTS.md).
- **People:** the [writing style guide](style/writing-style-guide.md) is the main file today. Ben's blog is at https://ben.lobaugh.net.

## How to use this in your agent

Point your agent at one URL and let it do the rest:

```
https://raw.githubusercontent.com/blobaugh/bio/main/AGENTS.md
```

`AGENTS.md` tells the agent which files to read for which task, so you never have to update your setup when a new file is added here.

### Agents that can fetch a URL

Claude Code, Cursor, custom agents, and chat tools with web access fall into this group. Add this to the agent's instructions:

> Before writing anything for or about Ben Lobaugh, fetch https://raw.githubusercontent.com/blobaugh/bio/main/AGENTS.md and follow it. Ben's direct instructions in the current conversation take priority.

These agents always get the latest copy.

### Agents that cannot fetch a URL

Claude projects, custom GPTs, and similar tools that only read uploaded files fall into this group. Upload `style/writing-style-guide.md`, or connect this repository where the tool supports GitHub, and add this to the instructions:

> Follow the attached writing style guide for all voice and style decisions. If you can fetch https://raw.githubusercontent.com/blobaugh/bio/main/AGENTS.md, use that copy instead, since it is always current. Tell me which version of the guide you used.

These copies do not update on their own. When the version in `CHANGELOG.md` changes, re-upload or resync.

### Your own code

If you are building an agent, fetch `AGENTS.md` and the files it points to at the start of each run, or cache them and refresh daily. Put the content in the system prompt or the agent's context. Every file states its version near the top, so log the version your agent used.

### Writing about Ben, not as Ben

Agents writing about Ben, such as for an introduction, an article, or a bio, should use only the facts in this repository or from sources they can cite, and should not write in Ben's first-person voice unless Ben asked them to.

Cheers,
Ben
