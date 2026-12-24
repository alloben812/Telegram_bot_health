# AGENTS.md

This repository is developed with multiple LLM agents. This file is the shared entry point for all agents, regardless of role.

Always communicate with the user in Russian unless the user explicitly asks otherwise.

## Source of Truth

Read these files before making product or architecture decisions:

- `docs/PRODUCT.md` - product vision, MVP scope, user flows.
- `docs/ARCHITECTURE.md` - target architecture, data model direction, deployment.
- `docs/AGENT_ROLES.md` - responsibilities for architect, developer, QA, and reviewer agents.
- `CLAUDE.md` - current repository mechanics and legacy implementation notes.

If documents conflict with code, inspect the code and report the mismatch before changing behavior. Do not silently rewrite product decisions.

## Current Product Direction

The project starts as a personal Telegram health and training assistant for one athlete. The target product is a multi-user platform for athletes and coaches.

MVP priority:

1. Daily assistant.
2. Goal planner.
3. AI chat with quick actions.

The first MVP must focus on daily recommendations and today's planned workout, based on connected device data and saved user profile settings.

## Working Rules

- Prefer small, explicit changes over broad rewrites.
- Split work into reviewable tasks that can be reverted independently. Avoid both tiny noisy PRs and large multi-system rewrites.
- Before starting git-backed work, ask whether to create a new branch from `main` or continue from the current git state.
- Each implementation task should have a clear verification point: command, local flow, or documented manual check.
- Each branch must be tested before PR. At minimum run the baseline check; if Telegram or web UI behavior changed, also run the app locally, inspect terminal logs, and have the user verify the UI in Telegram/browser with screenshots or a clear report.
- Keep future multi-user support in mind, but do not overbuild before MVP behavior works.
- Do not hard-code new single-user assumptions unless explicitly marked as MVP-only.
- Preserve encrypted credential/token handling.
- Do not change `SECRET_KEY` semantics. Changing it makes encrypted fields unreadable.
- Store raw device payloads fully and encrypted where appropriate.
- Normalize device data separately for calculations and UI.
- AI output must be structured JSON validated by backend schemas before being saved or shown.
- Backend calculates facts; AI interprets facts and proposes recommendations.
- Keep provider-specific AI SDK code behind an `AIProvider` abstraction.

## Max HR Detection Rule

When determining the user's max HR from device data:

- Take the **absolute maximum** value recorded across **all available snapshots** (not just today's).
- Check all providers: WHOOP (`whoop_max_hr`), Garmin (when available), and any future sources.
- Use the highest value seen across all days as the best proxy for true max HR.
- Store both the value and the source (`whoop`, `garmin`, `manual`).
- This applies during onboarding and whenever the system auto-updates max HR from device data.
- Only values above 150 bpm are considered valid device-recorded max HR (avoids resting HR noise).

## Important Current Gaps

The existing code and README still describe a Claude/Anthropic, polling, SQLite-first bot. The target MVP now uses:

- OpenAI as the first AI provider behind a provider abstraction.
- Telegram webhook instead of polling for production.
- Web Connect UI for device connections.
- Neon Postgres in production.
- Render Free Web Service for MVP hosting.
- GitHub Actions cron for scheduled sync/recommendation endpoints.

Agents should treat the current implementation as a starting point, not as final architecture.

## Git and Safety

- Do not revert user changes.
- Do not remove local files such as databases, caches, or `.env` files unless explicitly asked.
- `.garth_cache/`, local SQLite databases, virtual environments, and secrets should not be committed.
- Before substantial code changes, check `git status --short --branch`.
- When making code changes, update docs if product or architecture behavior changes.

<!-- harness-kit:start -->
## Харнесс-кит (версия 1.2.1-lab.1)

Следуй девяти правилам из блока «Харнесс-кит» в `CLAUDE.md` с учётом местной политики. До работы запиши контракт, до каждой волны и продолжения проверь согласованный остаток и резерв через `.claude/harness-kit/runtime/budget.py`. Подготовь четыре блока передачи и открой результат до независимой проверки. До сдачи и PR нужен PASS оценщика, перед отчётом перепроверь квитанцию. Для влития нужен ОК на PR, цель и проверенный SHA. Правки головы требуют нового ОК. Квитанция прав не даёт.

Codex проверяет бюджет по инструкции. Опциональный `--codex-guard` запрашивает запрет поддерживаемых операций слияния и записи в базу. До живой пробы считай защиту неподтверждённой. См. `.claude/harness-kit/README.md`.

Локальные хуки проверяют отдельные формы Git, gh и GitHub MCP. Веб, оболочки, произвольные вызовы API и внешние процессы требуют отдельной проверки по правилам проекта.
<!-- harness-kit:end -->

## Обратная связь по пилоту

При сбое кита или передаче окна отметь событие локально один раз по [HARNESS-PILOT.md](HARNESS-PILOT.md), если записи разрешены. При пропущенном запрете, ложной приёмке, нарушении лимита, приватности или выборе несогласованной модели останови затронутый шаг и сообщи владельцу. Не отправляй журналы наружу.
