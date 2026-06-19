# Privacy Policy

**Last updated: 2026-06-19**

ScholarHub is built with a privacy-first philosophy. This document explains exactly what data is collected, where it's stored, and who can see it.

## The Short Version

**ScholarHub has no backend. There is no server. We cannot see your data.**

Everything you do in ScholarHub happens in your browser. Your scholarship data, your profile, your chat history, and your API keys are all stored locally in your browser's `localStorage`. They never touch any server controlled by the ScholarHub maintainer.

## What Data Does ScholarHub Store?

All of the following are stored only in your browser's `localStorage` on your device:

| Data | Storage Key | Purpose |
|------|-------------|---------|
| Scholarship entries | `scholarhub_data` | Your tracked scholarships (name, country, deadline, status, notes, history) |
| AI chat history | `scholarhub_chat` | Last 10 messages of conversations with the AI advisor |
| AI provider API keys | `scholarhub_apikeys` | Your API keys for Anthropic / OpenAI / Gemini / Z.AI |
| Default provider | `scholarhub_default_provider` | Which AI provider you've selected as default |
| Your profile | `scholarhub_profile` | Field of study, degree, country, GPA, etc. for the AI Matcher |

## Where Does Your Data Go?

### Scholarship data, profile, chat history
- **Stored**: Only in your browser's `localStorage`
- **Sent to**: Nobody. This data never leaves your browser.
- **Exception**: When you use an AI feature (chat, essay review, matcher, planner), relevant data from your scholarships/profile is included in the prompt sent to your selected AI provider. This is necessary for the AI to give contextual advice.

### AI provider API keys
- **Stored**: Only in your browser's `localStorage`
- **Sent to**: Only the official API endpoint of the corresponding provider:
  - Anthropic keys → `api.anthropic.com`
  - OpenAI keys → `api.openai.com`
  - Gemini keys → `generativelanguage.googleapis.com`
  - Z.AI keys → `open.bigmodel.cn`
- **Never sent to**: Any third-party server, analytics service, or the ScholarHub maintainer

### AI prompts and responses
- When you use an AI feature, your prompt (which may include scholarship data or essay text) is sent **directly from your browser** to the AI provider's API endpoint
- The AI provider's response is also received directly by your browser
- Chat history is stored locally in `localStorage`; you can clear it anytime

## How To Delete Your Data

### Clear chat history
- Chat history is automatically cleared if you clear your browser's localStorage for this site

### Clear API keys
- Go to **AI Settings → Clear All Keys**

### Clear everything
- Use your browser's "Clear site data" or "Clear browsing data" feature for this site
- Or open DevTools → Application → Local Storage → right-click → Clear

## Third-Party AI Providers

ScholarHub integrates with four AI providers. Each has its own privacy policy that governs how they handle your prompts and API keys:

- **Anthropic**: https://www.anthropic.com/legal/privacy
- **OpenAI**: https://openai.com/policies/privacy-policy
- **Google Gemini**: https://policies.google.com/privacy
- **Z.AI (Zhipu)**: https://open.bigmodel.cn/en/privacy-policy

When you use an AI feature, your prompt and any contextual data (scholarship info, essay text, profile) are sent to the provider you've selected. Their privacy policies apply to that data.

## Cookies

ScholarHub does **not** use cookies. All persistence is via `localStorage`.

## Analytics & Telemetry

ScholarHub does **not** include any analytics, telemetry, or tracking. There are no scripts loaded from third-party domains (except Google Fonts for typography).

## Open Source

ScholarHub is open source. You can read the entire source code in `index.html` and verify all of these claims yourself. There is no minified or obfuscated code.

## Contact

For privacy questions, please open an issue on the GitHub repository.

## Changes To This Policy

If we ever change this privacy policy, we will update this file and bump the "Last updated" date. Since ScholarHub has no backend, no auto-update mechanism, and no telemetry, you will always see the version bundled with your local copy of `index.html`.
