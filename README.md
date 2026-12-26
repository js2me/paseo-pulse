# Paseo Pulse

A project-grouped attention inbox for your Paseo sessions. Find the agents that need you, then open their native session with one click.

![Paseo Pulse desktop session list](assets/desktop.png)

[Make a one-time donation on Boosty](https://boosty.to/js2me/donate)

## Install

Requires **Paseo 0.15.0+**, **Node.js 24+**, and plugins enabled on the target daemon.

From the Paseo plugin catalog:

```sh
paseo plugin add js2me/pulse
```

Or directly from Git:

```sh
paseo plugin add git:js2me/paseo-pulse
```

For a local checkout:

```sh
npm ci --ignore-scripts
paseo plugin install "$PWD"
```

Open **Pulse** in the sidebar or **Open Pulse** in the Command Center. Choose **Cards** to compare reply previews side by side. **Switch session** in the native composer shows the last visited chat and suggests sessions across projects by attention priority and message recency, followed by other sessions in the current project. Search reaches all projects. From a chat, press **Ctrl+Shift+Space** (**⌘+Shift+Space** on Mac) to focus session search. Use **↑ / ↓** to select, **Enter** to open and **Esc** to return.

## What stays in Attention

- Running or starting agents, permission requests, unread errors and new replies.
- Conversations with messages in the last **four hours**, including read conversations.
- Sessions opened from this plugin at least **three times in 24 hours** stay visible. Repeated clicks within a minute count once.
- Sessions opened at least **four times in seven days** are available under **More** in each project, unless active work, recent messages or another attention reason makes them visible immediately. Search reveals matching hidden rows.

Read sessions are gray. Running work stays blue, new replies green, permission requests yellow and errors red. Marking a reply **OK** clears that exact reply's attention marker; a later reply is highlighted again. The sidebar shows two counters: blue for running or starting sessions, green for new completed replies. Read or merely recent sessions do not increase the green counter.

**All** starts with six sessions per project, with native sidebar pins first and the rest ordered by message recency. Pins do not change Attention priorities. Native sidebar renames and pin changes synchronize live. The list fills the available width; title, preview and time contrast distinguish minutes, hours and days, including for read sessions. **More** reveals the rest. Search covers projects, workspaces, titles, providers and paths. The project **+** opens Paseo’s native **New workspace** screen with that project selected. The global **+** opens it on the selected host. You choose the settings and submit the native form before anything is created. Older clients without plugin New workspace navigation show an update notice.

<details>
<summary>Compact view</summary>

![Paseo Pulse compact session list](assets/mobile.png)

</details>

Screenshots render the actual plugin components with sample data in an isolated web harness. The compact image is not a physical-device test. Regenerate them with `npm run test:media`.

Session rows show approximate total processed tokens below the time when reliable saved usage is available. Codex uses cumulative totals; OpenCode sums per-message usage; Claude deduplicates messages only when its complete log fits the bounded 1 MiB read. Cache and reasoning are counted once. Missing totals are hidden. This is usage across requests, not current context size or monetary cost.

## Languages

English, Russian, French and Traditional Chinese follow the app's language setting. English is the fallback. Chinese variants, including Paseo's current `zh-CN` option, use Traditional characters. Language changes preserve search and expanded groups. User session names and conversation content are not translated.

## Data and runtime

The list uses the existing Paseo host connection and reads saved provider transcripts locally for short previews. Opening or refreshing the list does not start agents. OpenCode database reads are read-only. Project icons use Paseo's existing project metadata and local icon files. No external services or additional runtime dependency installation are used.

OK marks are stored in host settings. Visit history is saved at `$PASEO_HOME/plugin-data/paseo-session-inbox/session-visits.json` (Paseo home defaults to `~/.paseo`). Native views outside this plugin are not exposed by the SDK and do not contribute to the frequency rule. Existing prototype drafts, queues and attachments are left on disk and are no longer processed.

The stable runtime ID is **paseo-session-inbox**; the public package and repository are **paseo-pulse**. This keeps existing settings and data when the plugin is updated. The interface entry is **Пульс** in Russian and **Pulse** in other app languages.

See [OVERVIEW.md](OVERVIEW.md) for listing copy and [publishing preparation](.github/PUBLISHING.md) for release steps.

## Code structure

The UI follows MVVM with MobX **6.16.1** and **mobx-view-model-react 11.0.1**.
React bindings create and dispose view models through `useCreateViewModel`;
`observer` subscribes views to their observable state. `mobx-view-model` supplies
the view-model lifecycle. Timers and acknowledgement reactions are disposed
when their view model unmounts.

| Directory | Responsibility |
| --- | --- |
| `client/app` | Paseo contribution registration and native composer shortcuts |
| `client/views` | React Native screen, toolbar, groups, rows, sidebar and logos |
| `client/view-models` | Observable UI state, computed presentation and commands |
| `client/bindings` | SDK hooks, React Query and view-model payload adapters |
| `client/data` | Live directory, caching and transcript-derived activity |
| `client/services` | Session creation and settings inheritance |
| `client/i18n` | Translations and formatting |
| `client/lib`, `client/generated` | Shared library facade and bundled MVVM/animation runtimes |
| `shared/sessions`, `shared/projects` | Domain rules, types and RPC contracts |
| `server/sessions`, `server/projects` | Host transcript, visit and icon access |

The shared MVVM bundle keeps all models on one MobX instance and uses Paseo’s
React instance. It ships with source maps and third-party notices; installation
does not download runtime libraries. The text animation bundle includes
`react-native-animatable` 1.4.0 and uses Paseo’s React Native. Rebuild both with
`npm run build:runtime`.

Runtime bundles and their type declarations are committed and self-contained. Loading the installed plugin does not require a local `node_modules` directory. Run `npm ci --ignore-scripts` before developing or rebuilding it.

## Development

```sh
npm ci --ignore-scripts
npm run typecheck
npm test
npm run test:ui
npm run release:check
paseo plugin reload paseo-session-inbox
```

The runtime entries are `index.client.tsx` and `index.server.ts`. Client UI lives in `client/`, local transcript/index work in `server/`, and RPC schemas and attention rules in `shared/`. Development and CI use the committed `package-lock.json`.

## License

Original code: [MIT](LICENSE). Project icon discovery adapted from Paseo retains Apache-2.0 terms; see [third-party notices](THIRD_PARTY_LICENSES.md).

The UI regression fixture deliberately recreates the settings object, parsed
values and callbacks on every render, matching Paseo’s SDK. It checks idle render
counts with the screen open and closed, repeated host updates and navigation.
A render budget stops feedback loops inside the isolated test browser.
