# Public beta release notes

## v1.6.1 — current downloadable package

- Supports standard ChatGPT conversation links and additional custom GPT conversation route variants.
- The manifest is version 1.6.1; the embedded optional feedback version remains 1.6.0.
- Download remains the existing package. An updated safety-reviewed release is not yet available.

**Safety review in progress:** use native ChatGPT controls for important conversations. Do not use bulk deletion until the revised build is verified. Test with disposable examples only. Removing a row from the sidebar does not establish server-side deletion.

## v1.6.0 — historical beta

**Free, unpacked Chrome extension.** This is a public beta, not a Chrome Web Store installation.

### Included
- Visible checkboxes beside loaded ChatGPT sidebar chats
- Title filtering and multi-select
- Sequential Archive and Delete using ChatGPT's native menus
- Safe stop if an options menu or confirmation cannot be identified
- Optional imported content/date search
- Optional quick feedback after a batch, addressed to ops.by.amber@gmail.com

### Important beta limitations
- The email feedback destination is configured through FormSubmit but **live delivery has not been verified and requires recipient activation**.
- Existing conversations must be loaded in the sidebar to be selected.
- ChatGPT interface changes can break the extension.
- “Removed from sidebar” is not server-side deletion verification.
- Deletions are permanent. Test on one disposable conversation.
- Developer Mode and Load unpacked are required; this GitHub beta does not auto-update.

[Installation guide](https://github.com/ops-by-amber/chat-cleaner-free-beta/blob/main/INSTALL.md) · [Privacy information](https://github.com/ops-by-amber/chat-cleaner-free-beta/blob/main/PRIVACY.md) · [Report a bug](https://github.com/ops-by-amber/chat-cleaner-free-beta/issues/new)
