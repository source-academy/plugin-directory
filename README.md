# Source Academy Plugin Directory

**This repository has moved.** The plugin directory is now part of
[`language-directory`](https://github.com/source-academy/language-directory), because the two refer to each
other (an evaluator of a language names a plugin by its id) and are used together. This repository is
archived: it no longer changes.

## What to change

| Before | Now |
| --- | --- |
| `import { plugins } from 'plugin-directory'` | `import { plugins } from 'language-directory/dist/plugins.js'` |
| `plugin-directory/dist/util` (`generatePluginMap`) | `language-directory/dist/util` |
| `plugin-directory/dist/types` | `language-directory/dist/types` |
| `https://source-academy.github.io/plugin-directory/directory.json` | `https://source-academy.github.io/language-directory/plugins.json` |
| a dependency on this repository at tag `0.0.6` | a dependency on `language-directory` at tag `0.1.0` or later |

To add or change a plugin, edit `src/plugins.ts` and `src/plugins/` in `language-directory`; its test checks
that every plugin that an evaluator names exists.

The files that this repository published on GitHub Pages (`directory.json`, `index.js`) stay where they
are, as they were at the last deployment, but they no longer change. The frontend does not read them: its
`directory.plugin.url` defaults to the directory that the
[`plugins`](https://github.com/source-academy/plugins) repository publishes.

The history of this repository, and its Apache License 2.0, are unchanged.
