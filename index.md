# AI Portal Privacy Policy

Effective date
: 2026-11-22

This policy covers "AI Portal: private chat and documents" and its optional "AI Portal Pro" add-on (together, "AI Portal"), a Windows 11 app from the Microsoft Store.

## The short version

- By default your chats, answers and documents stay on your PC and are handled by Portal AI Host on this PC. No analytics, no ads, no tracking.
- Features that use the internet are optional and off until you turn them on. Cloud models and web search can be turned off at any time in Settings.
- Cloud models (your own Anthropic, OpenAI or Google key): when you choose one, that chat's messages, and any document passages or attached text sent with them, go to the provider you chose, under their terms.
- Web search: only the search words you confirm go to your search service (Brave or your own SearXNG server); up to 2 result websites are contacted directly and can see your PC's address.
- There is no account, no ads, no analytics and no tracking.
- Crash reports are on by default and can be turned off with one click. They never contain your chats, documents, file names, folder paths, account name, PC name or IP address.
- Your chat history is encrypted on disk.

## What we collect

Only crash reports, and only while they are switched on. Nothing else is sent to us or to any third party: not your chats, answers, documents, translations, settings or usage statistics.

**What a crash report holds:** the error type, a short cleaned-up error message, the technical stack trace (function names and line numbers), the AI Portal version and the Windows version.

**What a crash report never holds:** chats, answers, documents, file names, folder paths, your Windows account name, your PC name or your IP address. Reports are cleaned on your PC before they are sent.

**Turning them off.** Crash reports can be turned off in the welcome (one click) or at any time in Settings › Privacy › Send crash reports. Once you turn them off, AI Portal never asks again.

**Where they go and how long they are kept.** Reports are sent over HTTPS to Sentry (sentry.io), our error-reporting service, and stored in the European Union. IP address storage is switched off. Reports are deleted after 90 days. Sentry has its own privacy policy.

## What stays on your PC

AI Portal stores the following in its local app data folder on your PC:

- Your chat history, encrypted on disk with a key protected by Windows data protection and tied to your Windows account.
- The search index for the document folders you add: text taken from your files, so AI Portal can find the right passages. For sources shown with an answer, the chat history keeps only the file location, page and heading, not the text itself.
- Your settings, Quick ask settings and, if you start it, the Pro trial record.

**Your documents are read only.** AI Portal never changes, moves or deletes the files in the folders you add. Windows itself may record when a file was last read. Files that are only in the cloud (not downloaded to your PC) are skipped, so AI Portal does not cause them to download.

**You control this data.**

- Temporary chats are never saved.
- Deleted chats wait 30 days in Recently deleted so a slip can be undone, then are removed for good. You can empty it sooner.
- Removing a document folder removes its index. Your files are not touched.
- Any chat can be exported to Markdown, text or HTML in a place you choose.
- Uninstalling the app removes its local data folder, but not exports you saved elsewhere.

## Network use

AI Portal connects only for these reasons:

1. **Portal AI Host.** AI Portal sends your questions, and the document passages needed to answer them, to Portal AI Host on the same PC over the loopback address (127.0.0.1). This traffic never leaves your PC. Portal AI Host has its own privacy policy; it runs the AI model on your PC.
2. **Crash reports**, while they are switched on, as described above.
3. **Microsoft Store licensing.** The app asks the Microsoft Store whether you own Pro. Windows and the Store handle this under Microsoft's privacy statement.

Apart from these, AI Portal works with the network switched off.

## Permissions the app asks for

**Full trust (runFullTrust).** Windows uses this label for a desktop app that is not confined to a sandbox. AI Portal needs it for the Quick ask hotkey (Ctrl+Alt+Space) that works in every app, to keep running in the notification area, to read the document folders you choose and to reach Portal AI Host. It is not used to collect information. AI Portal only reads the folders you add and the files you pick.

## AI answers

Answers are produced by an AI model running on your PC and can be wrong. Check important facts.

## Children

AI Portal is a general-purpose tool and is not directed at children under 13. We do not knowingly collect personal information from anyone, including children.

## Changes to this policy

If this policy changes, we will update the date above and describe the change in the app's release notes. Any change that adds data collection will be described here first.

## Contact

Questions about privacy: email [mindthaapp@gmail.com](mailto:mindthaapp@gmail.com)
