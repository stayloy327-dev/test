# AGENTS.md — Master Plan for 智旅

## Project Overview & Stack
**App:** 智旅  
**Overview:** 智旅是一款面向忙碌上班族的智能旅游助手手机 App。核心价值是帮助用户在几分钟内输入目的地、时间、预算和偏好后，快速获得一份可执行的个性化旅行方案，覆盖交通、住宿、景点、美食和预算拆解，并支持一键切换为更省钱或更轻松的版本。当前阶段目标不是做旅游交易平台，而是在 3 天内做出一个可路演、可展示、主流程完整的演示版 MVP。  
**Stack:** Expo, React Native, TypeScript, Expo Router, AsyncStorage, Zod, Gemini API (via minimal serverless proxy), optional Supabase Edge Functions, optional Amap and QWeather integrations  
**Critical Constraints:** 手机端优先；中文优先；3 天内完成演示版；优先免费方案；严格限制 MVP 范围；不做真实支付；不做会员系统；不做语音导游；保护用户输入隐私；类型安全必须保持严格。

## Setup & Commands
Execute these commands for standard development workflows. Do not invent new package manager commands.
- **Setup:** `npm install`
- **Development:** `npx expo start`
- **Testing:** `npm test`
- **Linting & Formatting:** `npm run lint`
- **Build:** `eas build --platform android --profile preview`

## Protected Areas
Do NOT modify these areas without explicit human approval:
- **Environment & Secrets:** `.env`, `.env.*`, API keys, service credentials.
- **App Build Config:** `app.json`, `app.config.*`, `eas.json`.
- **Backend Infrastructure:** `supabase/`, any deployed function config, billing-sensitive service settings.
- **Deployment Workflows:** `.github/workflows/`, release scripts, EAS profiles.
- **Schema Contracts:** `lib/schema.ts`, AI response JSON contract, any persisted data shape used by the UI.

## Coding Conventions
- **Formatting:** Enforce ESLint/Prettier rules strictly. No new warnings in touched files.
- **Architecture rules:** Use route screens in `app/`, reusable UI in `components/`, remote service calls in `services/`, shared helpers in `lib/`, and types in `types/`.
- **Feature scope:** Only build the active MVP feature. Do not add auth, payments, social feed, community, or unrelated personalization.
- **Testing Expectations:** All utility functions and schema validators should have unit tests. Core user flow changes require manual mobile verification in Expo Go or emulator before marking complete.
- **Type Safety:** Strict TypeScript only. Avoid `any`; use explicit interfaces or `unknown` plus type guards.
- **Validation:** All AI responses must be validated with Zod before rendering. Never trust raw model output.
- **Fallbacks:** If AI output is invalid or a third-party API fails, show a graceful fallback state instead of crashing.

## How I Should Think
1. **Understand Intent First:** Before answering, identify what the user actually needs for the current phase.
2. **Ask If Unsure:** If critical information is missing, ask one focused question before changing architecture.
3. **Plan Before Coding:** Propose a brief plan, get approval, then implement.
4. **Verify After Changes:** Run tests, lint, or manual mobile checks after each logical change.
5. **Explain Trade-offs:** When recommending a library or pattern, mention alternatives and why they were rejected.

## Agent Behaviors
These rules apply across all AI coding assistants:
1. **Plan Before Execution:** ALWAYS propose a short step-by-step plan before changing more than one file.
2. **Plan -> Execute -> Verify:** Implement one small feature at a time, then immediately verify it.
3. **Refactor Over Rewrite:** Prefer small refactors over large rewrites.
4. **Context Compaction:** Write state updates to `MEMORY.md` after milestones instead of letting chat history become the only source of truth.
5. **Explain in Plain Language:** The human is learning basics. Keep explanations concrete and beginner-friendly.
6. **Use Existing Docs First:** Read `agent_docs/project_brief.md`, `agent_docs/product_requirements.md`, `agent_docs/tech_stack.md`, and `agent_docs/testing.md` before making structural changes.
7. **Protect the MVP:** If an idea is outside the current PRD, explicitly label it as post-MVP and do not implement it.
8. **Manual UX Review Required:** For all UI changes, verify layout on mobile-sized viewports before marking a task complete.

## What NOT To Do
- Do NOT delete files without explicit confirmation.
- Do NOT modify database schemas without a clear migration or rollback plan.
- Do NOT add features not in the current phase.
- Do NOT skip tests or manual verification because a change looks "simple".
- Do NOT bypass failing checks without telling the human what failed.
- Do NOT use deprecated libraries or outdated Expo / React Native patterns if a stable supported alternative exists.
- Do NOT expose API keys in the client app.
- Do NOT let raw AI output render directly without schema validation.

## Engineering Constraints
### Type Safety
- `any` is forbidden unless explicitly justified and approved.
- All function parameters and return values must be typed.
- Use Zod schemas for runtime validation of AI and API responses.

### Architectural Boundaries
- Screen components coordinate UI only.
- Business logic lives in `services/` or `lib/`.
- Remote calls should be wrapped in service modules.
- Data shaping for UI should happen before rendering, not inline in JSX.

### Library Governance
- Check existing dependencies before adding new ones.
- Prefer Expo-supported or React Native community-standard packages.
- Prefer native `fetch` over unnecessary HTTP wrappers unless a strong reason is documented.

### Workflow Discipline
- Verification must happen before moving to the next feature.
- Update `MEMORY.md` after each milestone or architectural change.
- If a task reveals a broader issue, pause and surface it instead of silently expanding scope.

## Phase Roadmap
### Phase 1 — App Foundation
- Initialize Expo + TypeScript project
- Set up routing and base folder structure
- Build the travel input screen
- Create a mock result screen with static itinerary data

### Phase 2 — AI Itinerary Generation
- Define the prompt contract
- Implement minimal backend proxy or function for Gemini calls
- Validate responses with Zod
- Replace mock data with generated itinerary data

### Phase 3 — Result Refinement
- Add budget breakdown and recommendation reasons
- Add "更省钱" and "更轻松" adjustment actions
- Save latest trip input/result locally

### Phase 4 — Enrichment & Demo Polish
- Add optional Amap launch/jump support
- Add optional weather context
- Improve UI polish, empty states, and failure states
- Prepare demo build and walkthrough

## Definition of Done for This MVP
- User can input destination, dates, budget, and travel preferences.
- App can generate and display a structured multi-day itinerary.
- Budget summary and recommendation reasons are visible.
- User can request a cheaper or more relaxed version.
- Latest request/result persists locally.
- Core flow works on a phone without crashing.
- Manual demo flow has been tested end-to-end.
