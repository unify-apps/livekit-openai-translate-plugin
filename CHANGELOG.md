# Changelog

## v1.0.1 — livekit-agents 1.9.0

- Imports `_MessageGeneration` and `_ResponseGeneration` from
  `livekit.agents.llm._realtime.openai`. From livekit-agents 1.9, `livekit-plugins-openai`'s
  `realtime_model` module no longer re-exports them, so 1.0.0 fails at import.
- `TranslationModel.session()` accepts `turn_detection_disabled`, which the agent framework
  passes to every realtime model since livekit-agents 1.8.
- Dependencies: `livekit-agents>=1.9.0,<1.10`, `livekit-plugins-openai>=1.9.0,<1.10`,
  `openai>=3.19,<4`. The cap is deliberate: the session subclass depends on private types.
- The repository moved to `unify-apps/livekit-openai-translate-plugin`.

## v1.0.0

Initial release.
