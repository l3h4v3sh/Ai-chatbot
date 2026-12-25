# BJ_DEVS AI chat frontend

A single-page chat interface with a responsive layout, file attachment picker, browser speech input, and spoken responses. The page sends messages to an external chat endpoint.

## Run locally

Open `index.html` in a modern browser. The interface itself needs no build step. Sending messages requires the configured backend at `https://bj-tricks-ai.vercel.app/chat` to be available and to allow requests from the page's origin.

## Backend contract

The page sends a `POST` request with `FormData`:

- `text`: the message text
- `file`: an optional attachment

It expects JSON with a `result` string for a successful reply or an `error` string for an error. Update the URL in `index.html` if you run your own compatible backend. Do not place private API keys in client-side code.

## Browser features

Speech recognition depends on browser support and microphone permission. Speech output depends on the browser's speech synthesis support. If speech recognition is unavailable, the voice button is hidden.

## Security

Chat messages, backend replies, and attachment names are escaped before being inserted into HTML. The page supports only a small amount of display formatting for code blocks, inline code, bold text, and line breaks. Treat the backend as an external service and avoid sending sensitive files unless you trust its handling of them.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow. Issues and focused pull requests that fix real problems are welcome.
