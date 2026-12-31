# Better Composer · completion for the DSH composer

[简体中文](README.zh.md) · [English](README.md)

[![npm version](https://img.shields.io/npm/v/dsh-better-composer?label=npm&color=orange)](https://www.npmjs.com/package/dsh-better-composer) [![npm downloads per month](https://img.shields.io/npm/dm/dsh-better-composer?label=downloads%2Fmonth&color=blue)](https://www.npmjs.com/package/dsh-better-composer) [![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**Sometimes a message or prompt is only half a sentence away.** Better Composer is a third-party plugin for DeepSeek Harness (DSH), forked from [Quill](https://github.com/yugyq/dsh-composer-quill). Pause mid-draft and see whether grey text can carry your meaning forward.

> **You write**　Turn these meeting notes into an action list, listing each task, its owner, and its due date. If the meeting did not decide who owns a task,
>
> **Grey suggestion**　put “To be decided” in the owner column; do not treat whoever spoke as the owner.

Press `Tab` to add the grey text to your draft. If you do not want it, press `Esc` to dismiss it without changing the draft. When several next-message candidates are available, use `←` and `→`, or `Alt+↓` / `Alt+↑`, to switch between them. **You can still edit accepted text, and you send the message yourself.** The suggestion above is illustrative; the actual suggestion depends on the model and context.

![Animated demo in DSH: type a build-log request, pause for a grey completion, press Tab to accept it, then Undo to restore the original draft.](docs/assets/en/demo.gif)

*Type a draft, pause for a grey suggestion, press `Tab` to add it, then choose **Undo** to restore the original draft and suggestion.*

[Install](#install) · [First use](#first-use) · [Settings when you need them](#settings-when-you-need-them) · [Usage and privacy](#usage-and-privacy) · [Troubleshooting](#troubleshooting) · [All settings](#all-settings-and-defaults) · [Credits and license](#credits-and-license)

## Install

**Desktop:** open **Plugins** in the left sidebar, choose **Add plugin**, and enter `dsh-better-composer`. If the `dsh` command is available, you can also run:

```bash
dsh plugin --profile desktop add dsh-better-composer
```

**Web:** on the computer running DSH, where the `dsh` command is available, run:

```bash
dsh plugin --profile web add dsh-better-composer
```

Use the instructions for the version you run. After installing or updating, quit the desktop app completely and reopen it; for Web, restart the DSH service and reload the page.

**Compatibility:** the compatibility declaration covers DSH from `0.4.0-rc.1` up to, but not including, `0.5.0`. `0.5.0` and higher are not included and require explicit support later. [Changelog](CHANGELOG.md) · [npm](https://www.npmjs.com/package/dsh-better-composer)

> **Know what a suggestion costs**　Automatic suggestions are on by default. Even before you send a message, Better Composer may submit your draft, relevant conversation, and model-supported attachments to the model resolved by its auxiliary-model task card, which may incur charges. To decide when to request a suggestion, first choose **Manual only** under **Settings → Better Composer → Mode**.

## First use

1. **Check that the plugin loaded.** Open **Settings → Better Composer**, click **Copy diagnostics** under **Diagnostics**, and paste the result somewhere you can read the versions and load status.
2. **Try a completion.** Open a new session, choose a configured model, and type the example above, stopping at “who owns a task,”. Put the caret at the end without selecting text. Wait for grey text, or press `Ctrl+Shift+Space` to request a suggestion now.
3. **Check the accepted draft.** When grey text appears, press `Tab` or click the accept action on the right side of the composer header. Make sure the added text is right before deciding to send it.

## Settings when you need them

Open **Settings → Better Composer** and choose when suggestions should appear:

| I want to | How to set it |
| --- | --- |
| Get suggestions only while writing a draft | Turn on **Completion** and turn off **Next message**. Completion may still offer a whole-draft rewrite. |
| Decide myself when to ask the model | Choose **Manual only** under **Mode**, then press `Ctrl+Shift+Space` when needed. |
| Pick the model suggestions use | Open **Plugins → Better Composer → Settings** and use the auxiliary-model task card in the **Model** section: by default it follows the shared auxiliary model, and you can switch it to the main conversation model or a fixed route. The shared auxiliary model itself is configured under **Settings → Models**. |

### Model and context: the Better Composer task card

Model selection is handled by DSH's official auxiliary-model task card instead of the plugin's own settings. DSH renders the card in **Plugins → Better Composer → Settings**, in the **Model** section of the plugin's settings page. The card is labelled **Better Composer** (更好的输入框 in the Chinese UI):

- **Shared auxiliary model (default).** Suggestions follow the shared auxiliary model configured under **Settings → Models**.
- **Main conversation model.** Follow the model of the session you are writing in.
- **Fixed route.** Pin a specific provider and model.

The task card also owns the thinking-effort level, which defaults to the lowest level. Suggestions can include recent conversation turns, a short digest, a style summary, the latest assistant reply, and recent tool calls and their results from the current session. The plugin no longer has its own **Model used by the plugin** or **Thinking** settings.

### What changes when I accept?

| Suggestion shown | Change after accepting |
| --- | --- |
| Grey-text completion | Adds the suggestion at the end of your draft. |
| Whole-draft rewrite | Replaces the draft with the revised version; review it first. |
| Next message | Previews the prediction in the empty composer’s own placeholder. If the prediction is long, the bar above the composer wraps to show the full message before you accept it. It enters the draft only when accepted. Older hosts without this slot use an overlay. Use `←` and `→`, or `Alt+↓` / `Alt+↑`, when several predictions are offered. |
| History completion | If your draft starts like a message you sent in this session, adds the rest of that message. |

For English drafts, Better Composer checks some explicit limits such as “only explain”, “do not run the tests” and “keep the cache disabled”. Suggestions may appear later while Better Composer checks the full reply. Review the wording before accepting, especially when an instruction contains several clauses.

For Chinese drafts, Better Composer may withhold a continuation that sounds like an assistant replying, repeats a request, or adds an unrequested edit after you asked for analysis only. Better Composer also checks for wording that reverses a backup-first instruction, including requests for a full backup, and allows first-person examples when you ask for a sample reply. In those cases a preview may wait for the full reply. Some rewrites that turn a short acknowledgement into a refusal are also filtered. Review any proposed action before accepting.

When **Undo** appears in the composer header, click it to revert that acceptance. It is normally available for about 8 seconds and disappears if the draft or attachments change. With inline file references or quoted messages, Better Composer appends at the end and skips whole-draft rewrites. Undo removes only the inserted text. If Better Composer cannot safely identify the range, it leaves the draft untouched. While text is selected in the composer, Better Composer pauses acceptance for both `Tab` and clicks, leaves `Tab` to DSH, and records no acceptance; after the selection collapses, a still-valid suggestion can be accepted. While DSH's native `/` or `@` candidate menu is open for the current Session, Better Composer yields `Tab`, `Shift+Tab`, `Enter`, `Escape`, and arrow keys to that native menu; after it closes, a still-valid suggestion can be used again. While DSH is submitting the message or running a claimed command and the composer is read-only, Better Composer hides suggestions and ignores acceptance and Undo attempts, so the draft being sent is not changed. Check line breaks after undoing edits in multi-paragraph drafts.

## Usage and privacy

Open **Suggestion activity** under **Usage** in settings. Choose the last 24 hours, 7 days or 30 days to see impressions, acceptance, manual follow-through, dismissals, plugin undos, cancelled streams and time to the first model response. Switching periods uses the same snapshot. Select **Refresh** to read the logs again.

Only retained local records are counted. Mixed-version impressions are excluded. Acceptance divides acceptances by visible suggestions, including cache restores and later undos. A dash means there are no impressions or all outcomes are unknown. Log rotation may shorten coverage. Clearing usage resets the reporting window and keeps diagnostic logs.

- **History completion itself does not call a model.** Automatic mode may still request model suggestions separately for the same input.
- **One completion request may make several model calls.** If the first reply is unusable, Better Composer may submit the same attachments again. Costs in the usage panel are estimates; your provider’s bill is authoritative.
- **Calls and acceptances are separate counts.** Cached suggestions can be accepted without a new call. Today uses UTC. Recent session totals survive a restart, with missing historical details marked. Estimates use USD rates converted at a fixed exchange rate.
- **Local diagnostics** record when suggestions are produced, displayed, taken, dismissed or undone with Better Composer’s Undo button. These events work with suggestion text capture off. Clearing usage totals leaves diagnostic logs and local preferences intact.
- **Usage and logs are stored locally.** Usage statistics retain model names, usage modes, daily totals, session IDs, and timestamps. Clearing local usage stats resets calls, tokens, estimated costs, and acceptances for today, lifetime, and every session. This cannot be undone; it does not delete chats or change your provider bill.
- **Suggestion text is not logged by default.** If you turn on **Record suggestion snippets**, local logs also store up to 60 characters of the suggestion tail plus the draft length and hash. Better Composer masks common credential patterns first, but the excerpt may still contain sensitive text. Draft text is not written directly to the log, although a rewritten suggestion’s tail may repeat some of it. The log rotates at 8 MB and keeps one backup.
- **Only limited redaction happens before requests.** Drafts, relevant conversation, filenames, and text excerpts are masked for common credential patterns, which may miss sensitive content. Images are not redacted as text. What the model receives depends on which attachments it accepts.
- **Local caches may retain suggestion text.** Browser storage keeps only appended completion text and next-message candidates; the Host’s disk cache may still contain full rewrites. Inspect and remove private content before sharing diagnostic logs or cache files. [Security notes](SECURITY.md)

## Troubleshooting

**Cannot find the settings?** Check whether you installed the Desktop or Web version, then fully restart that version of DSH.

If the session stays unavailable (409), Better Composer retries a prediction at most six times after the initial request. Once retries stop, request a suggestion manually, edit the draft or reopen the session.

**The settings appear, but there is no grey text?** While a dialog covers the composer, Better Composer leaves Tab available for navigation and ignores clicks on the suggestion. Close the dialog to use the suggestion if it still applies. Check that **Completion** is on. In **Manual only** mode, press `Ctrl+Shift+Space` or click Retry to request a suggestion. Then check that the model resolved by the Better Composer task card is available. An occasional reply with nothing suitable to add does not mean the installation failed.

If the problem persists, include the DSH and Better Composer versions, how you installed Better Composer, and its load status. You can copy this from **Settings → Better Composer → Diagnostics**. Open an issue in the [Better Composer repository](https://github.com/gezi-wen/dsh-better-composer/issues) · [Screenshot gallery](docs/DETAIL.en.md#screenshots) · [Development guide](docs/DEVELOPMENT.md) · [Changelog](CHANGELOG.md)

## All settings and defaults

<details>
<summary>Show shortcuts and every setting</summary>

| Key | Effect |
| --- | --- |
| `Tab` | Accept the current suggestion into the editable draft. |
| `←` `→` | Cycle through next-message candidates when several are available. `Alt+↓` and `Alt+↑` do the same. |
| `Esc` | Dismiss the current suggestion without changing the draft. Use the manual shortcut to ask again for the same draft. |
| `Ctrl+Shift+Space` | Request a suggestion now. With an empty composer, it asks for a next-message prediction. With a draft, it asks for completion. |

Change the accept, dismiss, and manual request shortcuts in **Settings → Better Composer → Shortcuts**. The immediate request uses the same rebindable shortcut: it defaults to `Ctrl+Shift+Space`, and you can record another combination such as `Ctrl+Alt+Enter`. Better Composer asks for confirmation before saving a non-default shortcut and waits for the input method to finish composing. During IME composition, Better Composer pauses previews and acceptance. When a long prediction disappears as you start composing, the input field stays in place. Cancelling composition without changing your message keeps the selected prediction. If the editor is replaced mid-composition, suggestions can resume in the new editor. Dismiss a suggestion with `Esc` before using `Tab` for focus navigation.

| Setting | Default | Meaning |
| --- | --- | --- |
| Next message | on | Predicts your next message in an empty composer using conversation history. |
| Completion | on | Continues or rewrites the draft. |
| Keyboard: accept / dismiss / manual | `Tab` / `Esc` / `Ctrl+Shift+Space` | Recordable. Better Composer asks for confirmation before saving a non-default shortcut. |
| Mode | automatic | In manual mode, request model suggestions with the shortcut. |
| Ignore limit | 1 ignore | After consecutive dismissals, Better Composer temporarily offers only tail completions. One acceptance restores rewrites. Off / 1 / 2. |
| Record suggestion snippets | Off | No suggestion text is logged by default. When on, local logs record up to 60 characters of the suggestion tail, draft length, and hash. Common credential patterns are masked, but excerpts may still contain source text or private details. The log rotates at 8 MB and keeps one backup. |
| Language | follow system | Sets the suggestion language. A draft in another language may receive a whole-draft translation. |
| Pause | 120 ms | Pause before an automatic completion, 80–2000 ms. Drafts of 1–3 characters wait at least 450 ms. With the default setting, steady typing on longer drafts can wait up to 300 ms to reduce requests for unfinished drafts. |
| Timeout | 20000 ms | Browser wait of 3000–60000 ms. Streaming resets this timer between responses; the host also limits a request to 30 seconds. |

**Model choice is not in this table.** The model and thinking effort come from the official **Better Composer** auxiliary-model task card rendered in **Plugins → Better Composer → Settings** (see [Model and context](#model-and-context-the-better-composer-task-card)). The shared auxiliary model it can follow is configured under **Settings → Models**.

</details>

## Development

CI runs offline unit tests and browser scenarios covering streaming completion, keyboard acceptance, undo, session switching, dock layout, and narrow layouts.

```bash
npm test          # Offline unit tests
npm run test:ui   # Browser regression scenarios
```

Browser tests require the simulator dependencies, Python Playwright, and Chromium. [Development](docs/DEVELOPMENT.md) · [Architecture](docs/ARCHITECTURE.md) · [Protocol](docs/PROTOCOL.md) · [MIT license](LICENSE)

## Credits and license

Better Composer is a fork of [yugyq/dsh-composer-quill](https://github.com/yugyq/dsh-composer-quill) at version `0.35.17`, used and redistributed under the MIT License. The original copyright notice, Copyright (c) 2026 yugyq, is kept in [LICENSE](LICENSE).

It also incorporates three ideas from Stijnus's [dsh-composer-predictions](https://github.com/Stijnus/dsh-composer-predictions) (MIT, Copyright (c) 2026 dsh-composer-predictions contributors):

- `Alt+↓` / `Alt+↑` to cycle through next-message candidates, alongside `←` / `→`.
- Recent tool calls and their results are included in the prompt context.
- Immediate requests use this plugin's rebindable shortcut: it still defaults to `Ctrl+Shift+Space` and can be bound to something like `Ctrl+Alt+Enter`.

Better Composer itself is released under the MIT License. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the full notices.
