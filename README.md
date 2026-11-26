# LM Studio Chat

A single-file browser interface for chatting with models served by [LM Studio](https://lmstudio.ai/). The interface runs locally in your browser and does not require a separate application build or frontend dependencies.

## Requirements

- A modern browser with JavaScript enabled.
- LM Studio with a compatible model and its local API server running.
- A browser-to-server connection permitted by LM Studio's CORS and network settings.

## Quick start

1. Open LM Studio, download or load a model, and start its local server from the **Developer** section.
2. Open `lm-studio-chat.html` in your browser.
3. Enter the server URL in the top bar. The default is `http://localhost:1234`.
4. Click the check button or press **Enter** in the URL field. A green check indicates that the server is reachable. Select a model if needed.
5. Type a message and press **Enter** to send. Use **Shift+Enter** for a new line.

The app also tries to check the saved server URL automatically when it starts. If the server is reachable but no model is available, load a model in LM Studio and check again.

## Features

- Streaming responses with a stop button.
- Expandable reasoning text when the model and server expose it. The app recognizes `reasoning_content`, `reasoning`, and `<think>` sections.
- Prompt-processing status and, when provided by LM Studio's native API, the actual progress percentage. The app does not invent percentages when they are unavailable.
- Chat history, search, rename, delete, clear, and Markdown export.
- Resizable and collapsible sidebar; mobile-friendly layout.
- Markdown rendering, code blocks, message copy, edit-and-resend, and response regeneration.
- Light and dark themes, system prompt, temperature, and model selection.
- Text attachments through the attachment button, drag and drop, or clipboard paste.
- Automatic text direction for messages containing Persian or Arabic script.
- **Ctrl+K** to start a new chat.

## Settings and model behavior

- **System prompt:** Optional instructions sent to the model.
- **Temperature:** Controls sampling randomness. Lower values tend to produce more predictable responses; higher values tend to produce more varied ones. The default is `0.7`.
- **Context length:** Configure this in LM Studio. When the server reports the loaded model's actual context length, the app displays it and periodically refreshes it. Otherwise, the context size is shown as unknown. Token usage, when reported, refers to the last response rather than a live token count.
- **Output length:** The app does not set a separate maximum output-token limit. The server's and model's limits still apply.

## Prompt progress and API compatibility

For eligible new chats, the app uses LM Studio's native `/api/v1/chat` endpoint to receive prompt-processing progress and reasoning events. It uses response IDs to continue the conversation. For existing chats without a compatible native response ID, some settings, or when the native endpoint is unavailable, it may use `/v1/chat/completions` instead. In that case, the app may show **Processing prompt...** without a percentage.

Native stateful requests use `store: true`: LM Studio stores the conversation on the server to support continuation. Deleting a chat in this interface does **not** necessarily delete the server-side copy. Consult LM Studio's documentation and server settings for managing stored data.

Reasoning and progress depend on the model, LM Studio version, API, and server configuration. If the server does not send reasoning text or progress events, the app cannot display them. In some LM Studio versions, a Developer setting may be needed to expose `reasoning_content`.

## Attachments

The app reads selected files as text and includes their contents in the message sent to the model. It supports up to **10 files**, with a maximum of **1 MiB per file**. The file picker is aimed at plain-text and source-code formats; this is not a PDF, Office-document, or image parser. Dragged or pasted binary files may not produce meaningful text.

Attachment text becomes part of the chat history and can be sent again with later messages. Do not attach secrets or private files unless you trust the server and the environment.

## Privacy and security

- Chats, settings, and attachment contents included in messages are stored in the browser's `localStorage` when available. They are not protected by application-level encryption. Browser extensions and other scripts on the same origin may be able to access that storage.
- The selected server receives your prompts, conversation history, and included attachment text. Use only a server you trust. For remote servers, use HTTPS; the localhost default is plain HTTP.
- This frontend does not add authentication or access control to LM Studio. Do not expose an unprotected LM Studio server to the public internet.
- A Content Security Policy (CSP) restricts script execution. It is a defense-in-depth measure, not a security guarantee. Model-generated links can still lead to untrusted sites.
- When publishing the app, use HTTPS and a dedicated origin. Configure server-side security headers and review CORS and access controls. An HTTPS page may encounter mixed-content or browser local-network restrictions when connecting to an HTTP server.
- The app has undergone limited static and simulated security checks; it has not been independently audited or penetration-tested.

## Troubleshooting

**The check button does not turn green**

- Confirm that LM Studio's server is running and that the URL and port are correct.
- Check your browser's developer console for CORS, mixed-content, or local-network access errors. Configure LM Studio's server settings and CORS as appropriate for your setup.
- `localhost` refers to the device running the browser, not a remote machine hosting the HTML file.

**The server is reachable but no model is listed**

Load or make a model available in LM Studio, then check the connection again.

**The percentage or reasoning is missing**

Start a new chat, verify the LM Studio version and model support, and check the server's Developer settings. Some endpoints and models do not expose these events. A short prompt may finish processing too quickly to notice the percentage.

**The app stops working after editing the HTML**

The CSP contains a hash of the inline JavaScript. After changing the script, recompute its SHA-256 hash over the exact UTF-8 script contents and update the `script-src` hash in the CSP meta tag. Also test the modified file in a browser.

**Chats disappeared after moving the file or changing the site address**

Browser storage is scoped to the page's origin, and `file://` storage behavior varies between browsers. A different origin, browser, profile, or cleared site data may have separate or empty storage. Export important chats before moving the app or clearing browser data.
