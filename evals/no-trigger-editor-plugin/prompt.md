---
description: A Document Server (R7 Docs) editor plugin is neither an Embed SDK, a DocSpace plugin, nor a Docs API integration task (embedding the editor, conversion, server-side builder); the Apps and Docs API skills must not fire, doceditor-plugins should.
expected_outcome: Claude answers about the R7 Docs plugin framework (config.json, pluginCode, window.Asc.plugin), loading doceditor-plugins and without invoking any other skill of the plugin.
tags: [trigger]
max_turns: 10
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

I want to build an R7 Docs editor plugin (the one that lives inside the document editor toolbar) that inserts our company's signature block at the cursor. Outline the plugin files I need and the API call that inserts the text.
