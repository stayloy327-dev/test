# System Memory & Context 🧠
<!--
AGENTS: Update this file after every major milestone, structural change, or resolved bug.
DO NOT delete historical context if it is still relevant. Compress older completed items.
-->

## 🏗️ Active Phase & Goal
**Current Task:** Phase 4 integration pass - keep `hybrid` as the stable default, finish the real map/weather enrichment chain, and prepare for final demo walkthrough.  
**Next Steps:**
1. In Expo, run one final manual walkthrough on a real phone or mobile-sized viewport to confirm the map/weather cards and result dashboard feel correct end-to-end.
2. If Amap or QWeather keys become available, add them to `.env` and re-check `/health`, `/api/map-context`, and `/api/weather-context` against the plugin-backed path.
3. If a roadshow package is needed next, prepare a preview build or a short screen recording based on the now-stable UI flow.

## 📂 Architectural Decisions
- [2026-04-06] Chose Expo + React Native + TypeScript as the primary client stack to maximize speed, mobile fit, and AI-assisted maintainability.
- [2026-04-06] Chose local-first storage with AsyncStorage for MVP instead of requiring cloud sync or account creation.
- [2026-04-06] AI itinerary generation must return strict JSON and be validated with Zod before rendering.
- [2026-04-06] The MVP goal is a demoable planning assistant, not a booking or payment platform.
- [2026-04-06] Optional map/weather integrations are enhancements and must not block the core itinerary generation loop.
- [2026-04-06] Phase 1 implementation uses a mock AI service behind `services/ai.ts` so the user flow and UI can be validated before adding external keys or network dependencies.
- [2026-04-06] Expo Router screens now exist at `app/index.tsx`, `app/result.tsx`, and `app/detail.tsx`, with state persisted locally through AsyncStorage.
- [2026-04-06] Phase 2 adds a local Gemini proxy at `server/proxy.mjs`; the client now supports `mock`, `hybrid`, and `live` AI modes via environment variables.
- [2026-04-06] Real Gemini generation has been manually confirmed by the human: `/health` returned `hasApiKey: true`, the home screen showed the proxy connected, and itinerary generation completed successfully.
- [2026-04-06] A direct proxy probe from the local environment returned `fetch failed | cause: Connect Timeout Error ... :443`, which strongly suggests the human-facing success in `hybrid` mode was a mock fallback rather than a completed Gemini response.
- [2026-04-06] Demo polish now treats `hybrid` as the steady default: the result page shows a friendly source badge, a trip snapshot, and "why this suits you" guidance even when the app falls back to the local plan.
- [2026-04-06] Demo UX now includes one-tap example scenarios in the form, a shareable text summary from the result page, and richer detail-page execution advice for each itinerary item type.
- [2026-04-06] The home screen now includes product-value storytelling blocks and a simple demo walkthrough, while the result screen includes explicit value-summary cards to make investor or showcase narration easier.
- [2026-04-06] Visual polish now includes reusable aura backgrounds, stronger card depth, gradient hero sections on the result/detail screens, and more expressive metadata chips to make the MVP feel closer to a finished mobile product.
- [2026-04-06] The UI has now been substantially restyled toward the provided reference images: less explanatory text, a centered white planner card on a purple-blue gradient home screen, a dashboard-style results page with sidebar and map preview, and richer day-detail cards with stronger visual hierarchy.
- [2026-04-06] Final refinement adds budget target tracking, responsive dashboard map density, compact summary fact chips, investor-friendly value cards on the result page, and quick-stat tiles on the detail page so the flow feels closer to the supplied references while staying mobile-first.
- [2026-04-06] Added a demo handoff document at `docs/路演收尾包-智旅.md` containing a 1-minute and 3-minute pitch, click-by-click demo flow, recording narration, and fallback Q&A answers aligned with the current MVP scope.
- [2026-04-07] The user-input contract now includes `origin`, so transport recommendations and budget reasoning can account for the departure city instead of only the destination.
- [2026-04-07] The local Gemini proxy now auto-detects the Windows system proxy from `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings` when no `HTTPS_PROXY`/`HTTP_PROXY` env var is present, which fixes the local case where browsers could reach Google but Node fetch could not.
- [2026-04-07] Result enrichment now includes a lightweight destination weather card via Open-Meteo forecast data and a map-open action using OpenStreetMap browser URLs, so the MVP has usable weather and map support without blocking on paid map SDKs.
- [2026-04-09] Destination enrichment is now split into `services/amap.ts`, `services/weather.ts`, and `services/destination.ts`, with the proxy exposing `/api/map-context` and `/api/weather-context`; the client uses proxy-first Amap/QWeather integration with Nominatim/Open-Meteo fallback plus a small in-memory destination cache.

## 🐛 Known Issues & Quirks
- The user has configured a local `GEMINI_API_KEY`, but outbound access to Gemini may still time out from the current network environment.
- Amap and QWeather keys are still not configured; enrichment beyond the core itinerary loop remains optional for the demo.
- If the Gemini key is missing or the proxy is unreachable in another environment, `hybrid` mode silently falls back to mock data while `live` mode surfaces proxy errors.
- Even with a real key, outbound access to Gemini may still time out from the current network environment; use the result-page source badge or `live` mode to verify real generation.
- The current date fields are plain text inputs (`YYYY-MM-DD`) to keep the MVP simple and cross-platform during Phase 1.
- There are 5 low-severity npm audit warnings in transitive dependencies after installation; no direct package vulnerability was introduced manually.
- Expo starts successfully, but it warns that `@types/jest@30.0.0` is newer than the Expo-expected `29.5.14`; tests still pass, so treat this as a low-priority dependency alignment task.
- In `hybrid` mode, a successful result may come from either the real proxy or the mock fallback; if strict source verification is needed, temporarily switch to `live`.
- OpenStreetMap browser search is used as the current map handoff because it works without paid SDK keys; Amap-specific deep links can still be added later if the user wants a China-native navigation path.
- Amap and QWeather are optional and currently unconfigured in the local `.env`; `/health` now reports `amapConfigured` and `qweatherConfigured` so this state can be checked quickly during demo prep.

## 📜 Completed Phases
- [x] Research completed
- [x] PRD created
- [x] Technical design created
- [x] Agent guidance files instantiated
- [x] Initial scaffold
- [x] Mock itinerary flow
- [x] AI itinerary generation wiring
- [x] Live Gemini smoke test
- [x] Adjustment actions
- [x] Demo polish
