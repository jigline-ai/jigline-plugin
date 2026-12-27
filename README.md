# Jigline plugin

[Jigline](https://www.jigline.ai) is a board for building software with your own coding agent. Requirements say what the product must do, architecture says how it is built, and tasks are the cards on the board. Your agent reads and updates all of it, guided by jigs: workflows that Jigline serves and your agent follows.

Some agents connect to Jigline without reading the instructions it gives them. This plugin is for those. It holds:

- the connection to Jigline, `https://mcp.jigline.ai`
- one skill, `jigline`, which sends your agent to the jig that matches what you ask

The jigs stay in Jigline, so they improve without a new version of the plugin.

## Install

Follow the steps for your agent at [www.jigline.ai/install](https://www.jigline.ai/install). They say whether it needs this plugin.

The plugin makes the connection. If you already connected your agent to Jigline by hand, remove that connection first, or its tools may show twice.

To add the skill alone, in any agent the `skills` command supports:

```
npx skills add jigline-ai/jigline-plugin
```

## License

[Apache 2.0](LICENSE), Copyright 2026 ITzWorking
