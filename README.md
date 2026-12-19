# Claude Code plugins from Start.cat

Our tools, explained to [Claude Code](https://code.claude.com), so you can use and adapt them in your own words.

```
/plugin marketplace add startcat/claude-plugins
```

| Plugin | What you can ask | Install |
|---|---|---|
| [`tria`](https://github.com/startcat/tria#writing-your-rules-with-claude) | "Help me write the rules for this folder", "electricity bills should go to Utilities". Writes the rules [Lyncat Tria](https://tria.lyn.cat) files your documents by, for the Mac app and the command line. | `/plugin install tria@startcat` |
| [`agentic-pipelines`](https://github.com/startcat/agentic-pipelines#using-it-from-claude-code) | "Every Monday, review stale PRs and tell me", "why did the weekly report fail?". Creates, changes and checks [pipelines](https://pipelines.start.cat) that run on their own. | `/plugin install agentic-pipelines@startcat` |

They ask before doing anything that matters, and answer in the language you write in.

If you had added this marketplace from `startcat/agentic-pipelines`, run `/plugin marketplace remove startcat` first:
both have the same name, so this one can't be added while the old one is there. That also uninstalls the plugin, and the
commands above put it back.

Each plugin lives in the repo of its tool, next to the code it describes. Issues and changes go there; this repo is only
the list.

These plugins are made by [Start.cat](https://start.cat). They are not made or endorsed by Anthropic.

## License

The list is [MIT](LICENSE). Each plugin has the license of its repo.
