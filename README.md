# Voice Agent

A Bun and TypeScript voice interface with microphone capture, speech recognition, a language model, and spoken responses.

## Preview

![Offline Voice Agent interface](screenshots/preview.jpg)

The screenshot shows the idle interface. No microphone, live speech service, or model was used.

## Local development

Run `bun install`, then `bun run build` to compile the browser client. Start the server with `bun run dev`. Configure model and speech providers locally before starting a conversation.

Run `bun run typecheck` for TypeScript checks and `bun test` for tests.
