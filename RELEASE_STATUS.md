# NOVA release candidate: status

**Status: NOT READY for production; source-level release candidate for staging work.**
It has *not* been run as an app. The build environment has no network (the npm registry returns HTTP 000), no Expo / React Native / Next.js installed, and no Android SDK, so the mobile app and the admin app could not be launched here and no lockfile could be generated. Everything below says exactly what was and was not verified.

## NOVA RELEASE CANDIDATE

| Item | Status |
|---|---|
| Mobile app launched | **NOT RUN** (no registry, no Expo/RN, no Android SDK/emulator/device) |
| Admin app launched | **NOT RUN** (no Next.js installed, no registry) |
| Preview available | **VERIFIED IN PREVIEW** (limited): `preview/index.html` is a real browser page that plays the app's own frame, gift, sticker and splash data with the repaired assets. It is **not** the React Native app and it does not show the app's screens. |
| Tests | **PASS**: shared 77/77, mobile 151/151, admin 12/12 = **240 passing, 0 failing**. All 103 pre-existing tests still pass; in two of them (`phase2_security_hardening`: ban flow and third-strike flow) the *mock data* was extended so the mocked database answers the route's new target lookup. No assertion was changed or removed, and 5 executed-route tests were added. |
| TypeScript | **PARTIAL**: shared package `tsc --noEmit` **PASS** (exit 0, TypeScript 6.0.3 + zod 3.25.76 from the offline tool dir; repo pins ^5.5.4); strict typecheck of the 9 new pure modules **PASS**; all 13 changed/new `.ts/.tsx` files **parse with 0 syntax errors**; full `npm run typecheck` for mobile and admin **NOT RUN** (their dependencies cannot be installed here) |
| Mobile build / Expo | **NOT RUN** |
| Admin build | **NOT RUN** (`npm run build:admin` needs Next.js) |
| Database / migrations | **NOT RUN against Postgres** (none available). Static audit of all 32 migrations: all 31 tables have RLS, 22 SECURITY DEFINER functions all set `search_path`; new migration 032 closes 9 HIGH static findings. Live apply and `supabase/tests/*.sql` **need Supabase staging** |
| Security checks | **PASS (static/unit only)**: see "Security". Not a penetration test. |
| Runtime verification | Browser preview only (above) |
| Lint | **NOT RUN**: the repo has no ESLint configuration or `lint` script |
| Dependency vulnerability audit | **NOT RUN** (`npm audit` needs the registry) |
| Final ZIP | `NOVA_RELEASE_CANDIDATE.zip` (SHA-256 provided with the delivery) |

## Commands run (exact, from `bash scripts/verify-offline.sh`)

| Result | Exit | Command |
|---|---|---|
| PASS | 0 | `node scripts/audit-deps.mjs` (every bare import is declared by its own workspace) |
| PASS | 0 | `node scripts/audit-sql.mjs --json` (no HIGH finding) |
| PASS | 0 | `node scripts/audit-routes.mjs` (28 screens, 20 literal routes, 0 dead) |
| PASS | 0 | `npm --workspace=@nova/shared run test` (77/77) |
| PASS | 0 | `npm --workspace=@nova/mobile run test` (151/151) |
| PASS | 0 | `npm --workspace=@nova/admin run test` (12/12) |
| PASS | 0 | asset extraction reproducibility: fresh run of the committed scripts equals all 95 shipped PNGs byte-for-byte |
| PASS | 0 | `cd packages/shared && node ../../scripts/run-bin.mjs typescript tsc --noEmit` (with `zod`/`typescript` symlinked temporarily) |
| PASS | 0 | strict `tsc` over the new pure modules (frame/gift/sticker motion data, geometry, config resolver, chunk storage, economy constants, admin guards) |
| NOT RUN | - | `npm ci` / `npm install` (no registry; **no `package-lock.json` exists**, it can only be generated online), `npm run typecheck`, `npm run build:admin`, `expo start`, EAS/Android build, `npm audit`, `supabase db reset`, SQL tests, lint |

The tests were run with Node 22.23.5. They also pass with Node's built-in `.ts` support disabled (the harness uses the project's `typescript` package via `scripts/lib/load-ts.mjs`).

## What was verified in source (not at runtime)

* **Economy/rules, by importing the real code and parsing the SQL** (`packages/shared/src/__tests__/rules-parity.test.mjs`): 50 level thresholds equal the product rule in TypeScript and SQL (L2-15 +1M, L16-30 +3M, L31-50 +15M, L50 = 359M); level input is lifetime *earned* coins only (spending cannot lower it); tasks 10 per 12h cycle, 2,000 coins each, 20,000 per cycle, 40,000 per 24h, `UNIQUE(user_id, task_id, cycle_bucket)` and wallet row lock; calls 2,000 per started minute, 0% commission; gifts 100% to the creator (`v_creator_earn := v_total_cost`), no 70/30 left in force (older migrations are historical and superseded), payout functions dropped, no payment SDK in any manifest; English and Hindi are the only selectable languages; 18+ check.
* **Screens/navigation:** 28 screens present; every literal route resolves. No dedicated screen was missing except **Gift history, which did not exist and was added in this release** (see below).
* **Features present in code** (by search, not by running): phone/OTP/Google login, age gate, onboarding, discover, random match, messages/chat with typing + read receipts, live rooms, 1:1 calls and call history, LiveKit token Edge Function (server-side), wallet + coin history, task claiming, levels/frames, notifications settings, privacy/safety, report/block, appeals (banned screen), account deletion RPC, legal pages (terms, privacy, child safety, grievance).
* **No service-role or LiveKit secret** in mobile/admin client code or in any `EXPO_PUBLIC_`/`NEXT_PUBLIC_` variable (test-enforced).

## Features verified by runtime preview

Only the browser preview: level frames (50, animated), gifts (60) and stickers (35) with their motion, chat/reaction demo, startup reveal. Screenshots: `docs/preview-screenshots/`.

## What changed in this final consolidation

1. **Gift and sticker artwork repaired (95 files)** from the original sheets; contact sheets, before/after, audit CSV and report in `docs/asset-review/`; reproducible scripts; objective asset-quality tests (96).
2. **Gift History** added to the wallet screen (sent / received, server-recorded amounts, loading/empty/error/retry, English + Hindi strings). Read-only; relies on the existing RLS policy `gift_tx_select_involved_or_admin`.
3. **Security fixes:**
   * **Migration 032 (HIGH):** service-role-only RPCs (`send_virtual_gift`, `claim_task_reward`, `revoke_user_sessions`, `issue_moderation_strike`, `reverse_virtual_gift`, `recalculate_eligible_level`, `bill_call_started_minute`, `admin_review_appeal_tx`, `check_edge_rate_limit`) were only revoked `FROM PUBLIC`. On Supabase, `anon` and `authenticated` also hold default direct EXECUTE grants, and these functions take caller-supplied user ids with no in-body check, so any client could probably have called them through `/rest/v1/rpc`. Migration 032 revokes anon/authenticated and grants service_role only (plus tidier grants for authenticated RPCs and trigger functions, and stricter default privileges). **Not yet applied to any database; verify with `supabase/tests/verify_function_privileges.sql` on staging.**
   * **Admin action API:** `suspend_user` used to clear `is_permanently_banned` (a moderator could un-ban a permanently banned user); a moderator could ban/suspend/strike a super_admin; `Boolean("false")` coercion on toggles; unknown appeal decisions silently became rejections; client-controlled audit `targetTable` and a payload spread that could overwrite audit fields. All fixed. Evidence: pure-function tests (`apps/admin/src/__tests__/admin-guards.test.mjs`) and 5 tests in `packages/shared/src/__tests__/phase2_security_hardening.test.mjs` that **execute the real route source** against a mocked Supabase (denials write nothing and create no audit row; a moderator can still ban an ordinary user). The route inside a real Next.js server was **NOT RUN**.
   * **Supabase clients:** no placeholder hosts (they pointed at a real-looking `placeholder.supabase.co` namespace); production with missing/insecure config throws; dev uses an unresolvable `.invalid` host; a service-role key given as a client key is rejected everywhere; SecureStore sessions are chunked so values over 2 KB are safe; web `localStorage` cannot crash server rendering; token refresh runs only in the foreground; logout clears the local session even when the network sign-out fails; admin cookie writes cannot crash Server Components.
4. **Reproducibility:** `engines` + `.nvmrc`; admin `react`/`react-dom` aligned to 18.2.0 to match the mobile app (a hoisted workspace install would otherwise put React 18.3.1 at the root next to React Native's 18.2.0 and risk two React copies); admin scripts run through `scripts/run-bin.mjs` (avoids `.bin` shim permission problems, the likely cause of "next: Permission denied"; the original failure could not be reproduced here, so this is a mitigation, not a confirmed root-cause fix); devcontainer for Codespaces; CI workflow.

## Known issues found but NOT fixed (be aware)

Admin action API, from reading the code (Medium):
* No rate limiting on `/api/admin/action`.
* Raw database error messages are returned to the (authenticated, MFA) admin client.
* Audit is written *after* the action for suspend, unban, role changes and gift/config toggles (failure is reported as a partial failure, but the action is not rolled back). Ban and strikes already write a pending audit first.
* `finance_admin` and `support_agent` can open the abuse reports / user detail / live-room pages (least privilege).
* `publish_translation_pack` accepts unvalidated locale/translations JSON (super_admin only).
Other:
* `@livekit/react-native-expo-plugin` and `@config-plugins/react-native-webrtc` are not in `app.json`; LiveKit's Expo guide asks for them. If the first EAS dev build fails around WebRTC/audio session, add them (`npx expo install ...`). Needs a real build to confirm.
* Static SQL audit leaves MEDIUM/LOW items for the policy-helper functions (`is_admin`, `is_blocked_between`, `is_eligible_india_adult`), which must stay executable for RLS; `is_eligible_india_adult` / `is_blocked_between` take arbitrary user ids (low information-disclosure risk).
* `claim_task_reward` idempotency keys are globally unique, not per user (negligible).
* The existing `economy.test.mjs` re-implements helpers instead of importing them; the new `rules-parity.test.mjs` covers the real code.
* Residual asset issues are listed in `docs/asset-review/NOVA_ASSET_REMEDIATION_REPORT.md`.

## Needs external setup (cannot be done here)

| Needs | Checks |
|---|---|
| Registry access (Codespaces / your machine) | `npm install` then commit `package-lock.json`; `npm run typecheck`; `npm run build:admin`; `npm audit` |
| Supabase **staging** project | apply migrations 001-032 to an empty database; run `supabase/tests/verify_function_privileges.sql` and the other SQL tests; RLS tests with two real users; Edge Function deploy; gift/task/call transactions end to end |
| LiveKit credentials (Edge Function secrets) | real calls, rooms, token grants, reconnection |
| Physical Android device + EAS dev build | everything in "First-run checklist" in `docs/NOVA_PREMIUM_MOTION.md`, gifts/stickers on device, performance |
| Counsel / company details | DPDP Act, MeitY, store-policy review (see `docs/INDIA_COMPLIANCE.md`); no compliance is claimed |

## Run it: Android phone + GitHub Codespaces

1. Open this repository in Codespaces (the devcontainer runs `npm install`). Commit the generated `package-lock.json`.
2. `cp apps/mobile/.env.example apps/mobile/.env` and fill `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY` (anon/public key only), `EXPO_PUBLIC_LIVEKIT_URL`; keep `EXPO_PUBLIC_DEV_MODE=false` for staging. To explore the UI with **no backend**, set `EXPO_PUBLIC_DEV_MODE=true` (only works in development builds; it is a clearly labeled demo session and does not fake calls).
3. **Expo Go cannot run NOVA** (LiveKit/WebRTC and a custom native module). Build a development client once: `cd apps/mobile && npx eas login && npx eas build --profile development --platform android`; install the APK from the link on your phone.
4. `cd apps/mobile && npx expo start --dev-client --tunnel`, then open the dev client on the phone and scan the QR code (Codespaces: use `--tunnel`).
5. Real calls need LiveKit secrets set as Edge Function secrets (`supabase secrets set LIVEKIT_API_KEY=... LIVEKIT_API_SECRET=... LIVEKIT_WS_URL=...`). Never put them in the app.

## Run it: admin

`cp apps/admin/.env.example apps/admin/.env.local`, fill `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` (server-only), `ADMIN_ALLOWED_ORIGIN` (your Codespaces URL for port 3000). Then `npm run dev:admin` and open the forwarded port 3000 (`/login`). You need an admin account with MFA enrolled (aal2 is enforced).

## See what exists right now (no install)

Open `preview/index.html` in a browser: tabs for 50 level frames, 60 gifts, 35 stickers (with a chat/reaction demo) and the startup reveal. Rebuild with `node scripts/build-preview.mjs`.

## Archive contents

Complete project; excludes `node_modules`, build caches, any `.env`, and credentials (none were present). `docs/CHANGED_FILES.md` lists every change versus the previous archive.
