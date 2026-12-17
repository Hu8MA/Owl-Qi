# OwlQi privacy policy

Effective: December 18, 2026

OwlQi is a browser extension that translates academic text with an AI model chosen by you. This policy
explains what the extension handles, where it goes and what is never collected.

## In short

- **OwlQi has no server.** The developer receives nothing: no text, no API keys, no usage data.
- **Your text goes only to the AI provider you choose**, directly from your browser. With a local model
  (Ollama, LM Studio) it never leaves your computer.
- **Everything else stays in your browser**: settings, your API key and saved translations.
- No accounts, no analytics, no tracking, no advertising, and nothing is sold or shared.

## What the extension handles, and where it goes

| Data | When | Where it goes | How long it is kept |
| --- | --- | --- | --- |
| **Text you ask to translate**: a selection, a web page, a PDF selection, a `.md` file, or text you paste | Only when you start a translation | Sent directly to the AI provider set in Settings (for example OpenAI, Google Gemini, DeepSeek, OpenRouter, or your own or local server), together with the page title and, if *Use surrounding context* is on, the previous paragraph | The provider handles it under its own privacy policy. Some free tiers may use submitted text to train their models. Settings shows where your text goes |
| **Your API key** | When you enter it in Settings | Stored only in your browser's local extension storage; sent only to that provider, to authorise your requests. Never synced, never visible to web pages | Until you delete it or remove the extension |
| **Settings, glossary and custom instructions** | When you change them | Your browser's local extension storage | Until you change them or remove the extension |
| **Saved translations** (*Remember translations*) | After each translation, if the option is on | Your browser's local extension storage, so the same text isn't paid for twice | Until you click **Forget all** in Settings or remove the extension |
| **Text in an open translation window or file job** | While it is open | Your browser's temporary session storage | Cleared when the browser closes |
| **Clipboard** | Only when you use *Paste & translate* or the "translate what you copied" command | Used as the text to translate (see the first row) | Not stored separately |

Web pages are read only when you ask for a translation on that page. The extension does not read or monitor
pages in the background. Images in a translated page are shown from their original web addresses, the same
way your browser loads them when you visit the page.

## What is never collected

The developer of OwlQi does not collect, receive, store, sell or share any personal data, browsing history,
text or usage information. The extension contains no analytics, tracking or advertising code.

The use of information received by the extension adheres to the
[Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq),
including the Limited Use requirements.

## Permissions

| Permission | Why it is needed |
| --- | --- |
| `activeTab`, `scripting` | To read the selection or page you ask to translate, and show the translation card on it, only when you ask |
| `contextMenus` | The right-click *Translate selection* item |
| `storage`, `unlimitedStorage` | To keep your settings and saved translations in your browser |
| `clipboardRead` | *Paste & translate* in the translation window |
| Access to the built-in providers' addresses | To send your translation requests to the provider you chose |
| Optional access to other addresses | Asked only when you set a custom or local server, for that server alone |

## Your control

- Change provider, or switch to a local model, at any time in Settings.
- Delete saved translations with **Forget all** in Settings.
- Removing the extension deletes everything it stored in your browser.

## Changes

If this policy changes, the new version will be published at this address with a new effective date.

## Contact

Questions about this policy: **hussein.mahdifa@gmail.com**

