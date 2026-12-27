---
name: jigline
description: Finds and follows the Jigline workflow (a jig) for work on a product's requirements, architecture or tasks. Use when the person asks to write, change, review or plan requirements or architecture, to turn a feature into tasks, to build a task ("build the next task", "build ACME-13"), asks about the board, or names Jigline. Use it even when they do not name Jigline.
license: Apache-2.0
---

Take the first of these that applies.

1. You have no `list_jigs` tool, under any prefix: Jigline is not connected. Tell the person to follow the steps for their agent at https://www.jigline.ai/install, and stop there. Do nothing else: do not connect it yourself, and do not start on what they asked.
2. There is no `.jigline/config.json` in the working directory or in a folder above it: read the jig `init` with `get_jig`, without a project, and follow it before anything else.
3. Otherwise: call `list_jigs` with the project that file names, read the jig whose `useWhen` matches what the person asked with `get_jig`, and follow it.
