# Slice Spec: `wallet/onboarding`

- **App:** `wallet`
- **Domain:** Wallet
- **Wave:** `1`
- **Status:** `Draft`
- **Baseline:** `next` (`2bcb57f4`). Backend citations are relative to `backend/src/` unless noted.
- **Backend controllers:** `controller/user-controller.ts` (`/users/:id/settings`, `/users/:id/authenticators`, `/users/:id/authenticator/pin` only). Read-only context: `controller/user-controller.ts` (`/acceptTos`), `entity/user-setting.ts`, `user-settings/`.
- **Domain docs:** module JSDoc in `entity/user-setting.ts:21-43` (user settings), `entity/user/user.ts` (terms of service), `backend/docs/content/general/1-core-concepts.md` (accounts and user types). The general docs say nothing about first sign-in; see section 7.
- **Backend nuance audit checked:** `docs/backend-nuance-audit.md` + fresh-context Nuance Auditor run (`docs/nuance-auditor-prompt.md`) on 2026-12-21 against `upstream/next@04575881`. Confirmed findings are folded into sections 2, 4, 5, 6, 8 and 9.
- **Related work:** [GEWIS/sudosos#156](https://github.com/GEWIS/sudosos/issues/156) (the idea, approved for the wallet on 2026-12-20). Builds on `specs/wallet/session.md` (the terms gate) and `specs/wallet/profile.md` (PIN change). The closed dashboard PRs #245 and #255 are not a source; only their three backend commits are reused (section 8).

> **Quarantine rule:** Author and implement this slice strictly from backend sources, `specs/` and the new apps. Do not read or copy legacy `frontend/`.

## 0. Intent

Today a new user's first visit ends after accepting the terms. Most people sign in for the first time while standing at the bar, so they still do not know how to pay there (#156). This slice makes the first visit three steps:

1. **Read the terms.** The accept button fills up while the member scrolls through the terms and can be pressed once the end is reached.
2. **Set your PIN** for the till. Skippable.
3. **A short tour** of the wallet. Skippable, shown once, replayable from the profile.

```text
/login -> /tos -> accept -> refresh
            |
            +-- onboarding not done ----------> /welcome: PIN step (if no PIN) -> tour -> next
            +-- onboarding done, no PIN ------> /welcome: PIN step only -----------------> next
            +-- onboarding done, has a PIN ---------------------------------------------> next
```

## 1. User Stories (Parity Checklist)

- [ ] A new member can accept the terms only after reading to the end; the accept button fills while they read (`S1`).
- [ ] A new member is led from the terms to setting a PIN and a short tour (`S2`).
- [ ] A new member can skip the PIN and the tour, and is not asked again (`S3`).
- [ ] A returning member accepts new terms without the tour, and gets the PIN step only if they have no PIN (`S4`, `S5`).
- [ ] A member who leaves halfway picks up where they left off on the next visit (`S6`).
- [ ] A member confirming a till's QR sign-in is never held up by the onboarding (`S7`).
- [ ] A member can replay the tour from their profile (`S8`).
- [ ] A bad PIN is refused before it is sent, and a failed save keeps what was typed (`S9`).
- [ ] An inactive account gets the same onboarding (`S10`).
- [ ] A failed save or maintenance never locks a member out of the wallet (`S11`, `S12`).

## 2. Auth Surface & Account-State Eligibility

| Dimension | Rule for this slice | Backend evidence (`file:line`) |
|---|---|---|
| **Auth surface** | **Step 1** stays in the `pre-tos` tree (`/tos`, owned by `wallet/session`); only the accept button changes. **Steps 2 and 3:** route `/welcome` in the `authenticated` tree: full wallet token, terms accepted. All four endpoints mount after `TokenMiddleware`. | `index.ts:219`, `:338`; `controller/user-controller.ts:196-211`, `:448-457` |
| **RBAC permissions** | `get:own:User:settings` and `update:own:User:settings` (`User` role). `get:own:Authenticator:*` (`User` role) for `GET /users/:id/authenticators`. `update:own:Authenticator:pin` (`Buyer` role, or `Super admin`, which holds every checked permission) for the PIN step. Step 1 is unchanged: `acceptToS:own:User` (`specs/wallet/session.md` 1a). | `rbac/default-roles.ts:71-120` (grants at `:78-80`, `:89-91`), `:137-146`, `:214-216`; `controller/user-controller.ts:198-208`, `:450-455` |
| **Allowed `UserType`s** | Everyone who reaches the authenticated wallet: `MEMBER`, `LOCAL_USER`, `LOCAL_ADMIN`. `INVOICE` and `ORGAN` have no wallet sign-in since PR #364 (`specs/wallet/session.md` 1a). The PIN step needs the `update:own:Authenticator:pin` capability, never a type check (`specs/wallet/profile.md` section 0). | `rbac/default-roles.ts:72-73`, `:137-138` |
| **`active: false` behavior** | Allowed. None of the four handlers checks `active`. An inactive account can set a PIN, but the till refuses purchases by inactive buyers, so the copy never promises that paying works right away. Exception: an inactive `LOCAL_ADMIN` counts as deleted and cannot use the wallet at all. | `controller/user-controller.ts:640`, `:2191-2262`; `service/transaction-service.ts:330`; `middleware/token-middleware.ts:110-115` |
| **`acceptedToS: NOT_ACCEPTED`** | Steps 2 and 3 are blocked: all four endpoints keep the default `acceptedTOS` restriction, so they start only after the terms are accepted and the token is refreshed (`specs/wallet/session.md` S3). Sessions with `NOT_REQUIRED` never get steps 2 and 3 (D6). | `middleware/restriction-middleware.ts:150` |
| **`deleted: true` behavior** | Cannot sign in; `TokenMiddleware` rejects the token before any handler runs. | `middleware/token-middleware.ts:110-115`, `:171-174` |
| **Maintenance mode (`503`)** | All four endpoints return 503 unless the token has `overrideMaintenance`. The onboarding check fails open: no redirect, the member sees the maintenance notice as today (S12). `/tos` already shows only the maintenance notice (`specs/wallet/session.md` 1c). | `middleware/restriction-middleware.ts:108-111` |
| **Client-enforced-only rules** | (1) Accepting needs the end of the terms to have been on screen; the backend cannot know this (S1). (2) The backend only stores `onboardingCompleted`; when to show the onboarding is decided by the wallet. (3) The onboarding never stands between a member and a QR confirm or a payment return (D2). (4) The PIN form checks four digits before sending, for instant feedback; the backend checks the same since `BE-pin-format` was fixed. | `entity/user-setting.ts:23`; `controller/request/validators/update-pin-request-spec.ts`; `apps/wallet/src/features/profile/hooks/pin-form.pure.ts:3` |

## 3. Scope & Non-Goals

- **In scope:**
  - The read-to-end accept button in the shared terms gate (`packages/auth/src/components/TermsOfServiceGate.tsx`), with two new `@sudosos/ui` parts (section 6). This changes `wallet/session` S3 (section 9).
  - Route `/welcome` with the PIN step and the tour, using the search params `step` and `next`.
  - The check that sends a member to `/welcome` (section 6, "When steps 2 and 3 show").
  - Writing `onboardingCompleted: true` when the tour is finished or skipped.
  - A "Show the tour again" row on the profile.
  - Moving the PIN form and its schema to `packages/auth`, so profile and onboarding share one form without a cross-feature import.
- **Out of scope:**
  - Login, refresh and the rest of the terms flow (`wallet/session`).
  - Linking an NFC card (stays at the till, `specs/wallet/profile.md` N3).
  - Any onboarding in `apps/pos`. `/backoffice/tos` gets the new accept button only because it shares the gate (N1).
  - The backend setting and its migration: a separate `develop` PR (`BE-onboarding-setting`, section 8).

## 4. Acceptance Scenarios

Each story maps to a test in `e2e/specs/wallet/onboarding.spec.ts`. Phone stories run at 390 x 844, because most first sign-ins happen at the bar.

Scenario notes:
- `arrange-user` marks the onboarding done for every user it arranges, new or reused (D8). This slice's helpers in `backend/cli/scenario/wallet-onboarding.ts` change that per user: `set-onboarding --email <email> --completed <true|false> [--without-pin]` (through `UserSettingsStore`; `--without-pin` removes the PIN) and the read-only `inspect-onboarding --email`, which prints `onboardingCompleted` and whether a PIN exists.
- Members have no local password, so `MEMBER` stories sign in with `signInMock(id, path)` (`e2e/drivers/session-drivers.ts:107-121`). Local login only takes `LocalUserTypes` (`controller/authentication-controller.ts:342`).
- Every story that accepts the terms scrolls the terms box to the end first.

### Story S1: The accept button fills while reading and unlocks at the end
- **Actor:** new member (`MEMBER`, terms not accepted)
- **Precondition (Scenario CLI):** `arrange-user --email s1@sudosos.test --type MEMBER --skip-tos`.
- **Action:** On a phone, opens `/tos` and presses the accept button before scrolling. Scrolls the terms halfway, then to the end, then back to the top. Presses the button. A second run does the same with the keyboard only: Tab to the terms box, End, Tab to the button, Enter.
- **Visible outcome:** Before the end, the button reads "Read to the end to accept", is announced as unavailable and fills about halfway at the middle. At the end it fills completely, lights up, reads "Accept", and "You can accept the terms now." is announced. Scrolling back up does not empty it. Pressing it accepts.
- **Backend side effect:** No `POST /users/acceptTos` before the end was reached; exactly one after.

### Story S2: A new member goes from the terms to a PIN and a short tour
- **Actor:** new member (`MEMBER`, active, terms not accepted, no PIN)
- **Precondition (Scenario CLI):** `arrange-user --email s2@sudosos.test --type MEMBER --skip-tos`, then `set-onboarding --email s2@sudosos.test --completed false --without-pin`.
- **Action:** On a phone, signs in, reads and accepts the terms, enters 1357 twice in the PIN step, saves, then reads the tour cards with "Next" and presses "Done".
- **Visible outcome:** After the terms, the PIN step, not the home page. After saving, the tour opens with "Your PIN is set." After "Done", the home page (`/`) with no reload.
- **Backend side effect:** `PUT /users/:id/authenticator/pin` 204; `inspect-credentials --pin 1357` matches. Exactly one `PATCH /users/:id/settings` with `{ onboardingCompleted: true }`. `inspect-onboarding` reports `true`.

### Story S3: A new member skips both steps and is not asked again
- **Actor:** new member (`MEMBER`, active, no PIN)
- **Precondition (Scenario CLI):** as S2, with `s3@sudosos.test`.
- **Action:** Accepts the terms, presses "Skip for now" on the PIN step and "Skip tour" on the first card. Reloads `/`.
- **Visible outcome:** The home page after skipping, and again after the reload. No `/welcome`.
- **Backend side effect:** No PIN request; `inspect-onboarding` reports `true` and no PIN.

### Story S4: A returning member with a PIN accepts new terms and goes straight on
- **Actor:** member whose onboarding is done and who has a PIN, but has not accepted the current terms (the state everyone is in after a new terms version)
- **Precondition (Scenario CLI):** `arrange-user --email s4@sudosos.test --skip-tos` (onboarding done by D8, PIN 2468 by default).
- **Action:** Signs in and accepts the terms.
- **Visible outcome:** Lands on `next` or `/`, as in `specs/wallet/session.md` S3.
- **Backend side effect:** One `GET /users/:id/authenticators`. No settings `PATCH`, no PIN request.

### Story S5: A returning member without a PIN gets only the PIN step after new terms
- **Actor:** member whose onboarding is done, without a PIN, terms not accepted
- **Precondition (Scenario CLI):** `arrange-user --email s5@sudosos.test --skip-tos`, then `set-onboarding --email s5@sudosos.test --completed true --without-pin`.
- **Why:** answers the open question on #156 (N2): a new terms version is a good moment to offer the PIN to people who never set one.
- **Action:** Signs in, accepts the terms, then presses "Skip for now". Signs out and in again.
- **Visible outcome:** After the terms, the PIN step without any tour. After skipping, `next` or `/`. After signing in again, no PIN step: it is offered only right after accepting terms.
- **Backend side effect:** No PIN request, no settings `PATCH`.

### Story S6: A member who leaves halfway picks up where they left off
- **Actor:** new member (`MEMBER`, no PIN)
- **Precondition (Scenario CLI):** as S2, with `s6@sudosos.test`.
- **Action:** Accepts the terms, sets a PIN, closes the tab on the first tour card. Later opens `/activity` in a new tab.
- **Visible outcome:** The tour, not the PIN step, because a PIN now exists. After "Done", `/activity`.
- **Backend side effect:** One PIN `PUT`. `GET /users/:id/authenticators` reports `pin: true` before the tour shows. One settings `PATCH`.

### Story S7: Confirming a till's QR sign-in is never held up
- **Actor:** new member at the bar (`MEMBER`, no PIN)
- **Precondition (Scenario CLI):** as S2, with `s7@sudosos.test`, plus `arrange-qr-session` (a `PENDING` session for a till).
- **Why:** QR sessions expire after 5 minutes (`config.ts:268`); a PIN step and a tour in between could make the member miss it.
- **Action:** Signs in with the QR confirm page as `path` (`signInMock(id, '/auth/qr/confirm?sessionId=<id>')`), accepts the terms, confirms, then opens `/`.
- **Visible outcome:** The confirm page straight after the terms. On `/`, the PIN step.
- **Backend side effect:** `inspect-qr-session` reports `CONFIRMED`; `onboardingCompleted` stays `false` until the tour ends.

### Story S8: A member replays the tour from the profile
- **Actor:** member whose onboarding is done
- **Precondition (Scenario CLI):** `arrange-user --email s8@sudosos.test`.
- **Action:** On `/profile`, presses "Show the tour again", steps through the cards and presses "Done".
- **Visible outcome:** The tour without the PIN step, then back on `/profile` with focus on "Show the tour again".
- **Backend side effect:** No settings `PATCH` (the flag is already `true`), no PIN request.

### Story S9: A bad PIN is refused before it is sent, and a failed save keeps the input
- **Actor:** new member (`MEMBER`, no PIN)
- **Precondition (Scenario CLI):** as S2, with `s9@sudosos.test`. The first PIN `PUT` fails with a 500 (route intercept).
- **Action:** Enters `12a4`, then `123`, then 1357 and 1358, then 1357 twice and saves twice.
- **Visible outcome:** "Use exactly 4 digits." twice, then "The PINs do not match." (the same copy as `specs/wallet/profile.md` S4). After the 500, the step stays with both fields filled and the save-failure copy; the second save moves on to the tour.
- **Backend side effect:** No request for the invalid PINs. One failed and one 204 `PUT`. (A real 500 can come after the PIN was stored, `BE-pin-notify-after-commit`; saving again sets the same PIN.)

### Story S10: An inactive account gets the same onboarding
- **Actor:** inactive local account (`LOCAL_USER`, `active: false`, no PIN)
- **Precondition (Scenario CLI):** `arrange-user --email s10@sudosos.test --inactive --skip-tos`, then `set-onboarding --email s10@sudosos.test --completed false --without-pin`.
- **Action:** Signs in with the local form, accepts the terms, sets a PIN, finishes the tour.
- **Visible outcome:** Same as S2.
- **Backend side effect:** PIN `PUT` 204 although `active` is `false`; `active` is still `false` afterwards.

### Story S11: A failed save of "tour done" still lets the member in
- **Actor:** new member
- **Precondition (Scenario CLI):** as S2, with `s11@sudosos.test`. `PATCH /users/:id/settings` fails with a 500 (route intercept on `PATCH` only).
- **Action:** Skips the PIN, presses "Done" on the last card, opens `/activity` from the menu, then reloads.
- **Visible outcome:** The home page after "Done" and `/activity` after that, with no loop back to `/welcome`. After the reload, the tour again (the flag was never saved).
- **Backend side effect:** `inspect-onboarding` reports `false`.

### Story S12: Maintenance never traps a member in the onboarding
- **Actor:** new member, terms accepted, signed in before maintenance
- **Precondition (Scenario CLI):** `arrange-user --email s12@sudosos.test --type MEMBER`, then `set-onboarding --email s12@sudosos.test --completed false --without-pin`, then `set-maintenance --on`.
- **Action:** Opens `/`. Maintenance ends; reopens `/`.
- **Visible outcome:** During maintenance, only the maintenance notice, no `/welcome`. Afterwards, the PIN step.
- **Backend side effect:** The settings `GET` returns 503 once and is not retried. No writes. Teardown: `set-maintenance --off`.

## 5. Maintainer Nuance Questions (Stage A Sign-Off)

| ID | Nuance / edge case (with `file:line`) | Proposed behavior | Maintainer call |
|---|---|---|---|
| `N1` | #156 asks that the terms are read before accepting. On 2026-12-15 the terms became one page-level document with the accept bar pinned to the bottom, replacing a bordered box inside a card (`6abbc809`, `specs/wallet/session.md` S3). The same gate serves `/backoffice/tos`. | Keep the pinned bar, but put the terms back in a scroll box that fills the screen between the title and the bar, and make the accept button fill up with reading progress (S1, section 6). For both `/tos` and `/backoffice/tos`. If you prefer the one-document layout, the same button can follow the page scroll instead of a box. | Pending |
| `N2` | Should existing users who have no PIN see the PIN step after a new terms version? (Asked on #156, not answered yet.) | Yes, the PIN step only, right after accepting, skippable (S5). It costs one `GET /users/:id/authenticators` per terms acceptance. | Pending |
| `N3` | The backend part was written for the dashboard in `25ce486c`, `4b0d851a` and `6b8cf863`. The migration marks everyone with a `terms_of_service_acceptance` row as done; the versioning migration created those rows for everyone who had accepted (`migrations/1781691836923-terms-of-service-versioning.ts:110-111`). Someone who signs up in the legacy dashboard after the migration runs but before the wallet goes live still sees the onboarding once in the wallet. | Port the three commits to `develop` as one PR (`BE-onboarding-setting`): same key, same rule, a new migration timestamp. Accept the gap rather than run the backfill again at go-live: the onboarding is skippable. | Pending |
| `N4` | The check reads `GET /users/:id/settings` once per page load, before the first signed-in page (section 6). Profile S15 asserts that a plain member's profile sends no `/settings` request (`e2e/specs/wallet/profile.spec.ts:468`). | Accept one read per page load, and change profile S15 to allow exactly this read. | Pending |
| `N5` | `PUT /users/:id/authenticator/pin` stores the PIN and then sends the mail; an error in the mail step returns 500 although the PIN changed (`controller/user-controller.ts:647-657`). | Fix on `develop` (`BE-pin-notify-after-commit`): a failing notification does not fail the request. The wallet does not work around it. | Pending |

### Decisions taken without a question (review in the PR)

| ID | Decision | Why (`file:line`) |
|---|---|---|
| `D1` | The slice is `wallet/onboarding`, the feature folder `features/onboarding`, the route `/welcome` in the `authenticated` tree. | PIN and settings writes need an accepted-terms token (`middleware/restriction-middleware.ts:150`). |
| `D2` | The check never redirects `/welcome` itself, `/auth/qr/confirm` or a Stripe return (`/?depositId=`). The onboarding shows on the next signed-in page instead. | QR sessions expire after 5 minutes (`config.ts:268`); a payment result must not wait behind a tour. |
| `D3` | The PIN step shows only when `can('update', 'own', 'Authenticator', 'pin')` and `GET /users/:id/authenticators` reports `pin: false`. `/welcome` waits for the session to be hydrated, because a JWT-only session has no permissions yet. If the authenticator read fails, a new member still gets the PIN step (setting it again is harmless); the PIN-only step after new terms is skipped. | `rbac/default-roles.ts:137-146`; `service/user-service.ts:489-498`; `packages/api/src/session-state.ts` (`permissions: []`, `hydrated: false` before hydration) |
| `D4` | `onboardingCompleted: true` is written once, when the tour is finished or skipped. Skipping only the PIN writes nothing. A replay from the profile and the PIN-only step after new terms write nothing. | Keeps S6 (resume) possible and S5, S8 free of writes. |
| `D5` | Fail open, and never loop. The settings read does not retry (the default retries network errors and 500s twice, `packages/api/src/query-client.ts:5-10`); if it fails, there is no redirect. The redirect happens only when `onboardingCompleted` is exactly `false`; a missing key counts as done. A failed `PATCH` still continues to `next` and marks the onboarding as dismissed until the page is reloaded, so the check does not send the member back (S11). | The wallet must never depend on a preference. The cached flag stays `false` after a failed `PATCH`. |
| `D6` | Sessions with `acceptedToS: NOT_REQUIRED` never get steps 2 and 3. | They never pass `/tos`, so nothing marks them as new, and the migration never marks them done (`migrations/1781691836923-terms-of-service-versioning.ts:110-111` only backfilled `ACCEPTED`). |
| `D7` | The PIN form and `pinFormSchema` move from `features/profile` to `packages/auth`, with their EN and NL strings, like the password schema. Profile and onboarding both use them. | `apps/AGENTS.md` bans cross-feature imports; `packages/auth/src/schemas.ts` already holds the shared password schema. |
| `D8` | `arrange-user` marks the onboarding done for every user it arranges, new or reused. This slice's stories opt in with `set-onboarding`. | Every user created after the migration starts with `false`, so otherwise every wallet story would land on `/welcome`. `arrange-user` also reuses existing users (`backend/cli/scenario/users.ts:83-86`). |
| `D9` | Setting a first PIN sends the mandatory "Your PIN has changed" mail and writes a notification log row. That is acceptable for a first PIN. | `controller/user-controller.ts:649-653`; `notifications/notification-registry.ts:42-46`; `notifications/notifier.ts:145` |
| `D10` | The tour fits the account: the "Top up" card shows only when the home page offers top-up (`can('create', 'all', 'StripeDeposit', '*')`). No card promises a debt mail, because it goes only to some account types and only when a purchase crosses €0.00. | `apps/wallet/src/features/balance-and-topup/views/BalanceAndTopupView.tsx:48`; `subscriber/transaction-subscriber.ts:147-158` |
| `D11` | The tour is a set of cards on `/welcome`, built from `@sudosos/ui` parts. No `driver.js` and no pop-ups over the home page (asked on #156). | `driver.js` needs a CSS import, which `apps/AGENTS.md` bans in features, and hooks inside other slices' components. Cards work the same on a phone. |
| `D12` | "Just accepted the terms" is known from `TermsOfServiceGate`'s existing `onAccepted` callback. `TosGateView` records it in a per-router `OnboardingState` in the router context (like `CredentialHandoff`); the check reads it once. The same object holds the "dismissed" mark of D5. Both are lost on reload, on purpose. | `packages/auth/src/components/TermsOfServiceGate.tsx:14-16`; `packages/auth/src/credential-handoff.ts`; `apps/AGENTS.md` bans module-level stores |

## 6. Design & Data Contract

### Step 1: the accept button that fills

Changes to `TermsOfServiceGate` (shared by `/tos` and `/backoffice/tos`). The public `/terms` page stays one plain document without a button.

- **Layout.** Title, then the terms in a bordered scroll box, then the pinned bar with the consent checkbox and the accept button. The box takes the height left on the screen, so a phone has one scroll area, not a page scroll around a box scroll.
- **The box** is a focusable region named "Terms of Service", so keyboard users can scroll it with the arrow keys, Page Down and End.
- **The button fills.** A fill grows from left to right inside the button with the furthest point read: how far the box has been scrolled, from 0 to 100%. It never shrinks. The fill eases to each new value over about 150 ms, so fast scrolling still looks smooth.
- **Locked.** Until the end, the button reads "Read to the end to accept", stays focusable with `aria-disabled="true"`, and points to that hint with `aria-describedby`. Pressing it sends nothing.
- **Unlocked.** When the bottom of the box is reached (within 2 px, for zoom and rounding), the fill completes, the button turns fully primary and lights up once: a soft glow that fades in over about 300 ms on the shared spring curve. The label becomes "Accept", and a polite live region says "You can accept the terms now."
- **Short terms.** When everything fits without scrolling, the button starts unlocked.
- **Resize.** The end is checked again when the box or its content changes size: the Markdown loading, rotating the phone, zooming.
- **Reduced motion.** No glow and no easing; the fill and colour change with the shared 120 ms fade.
- **New version.** When the D2 re-prompt of `wallet/session` loads a newer version, the fill starts at zero again.
- The consent checkbox works at any time. Errors and the withdraw warning stay as in `specs/wallet/session.md`.

### When steps 2 and 3 show

The `authenticated` tree's `beforeLoad` (`apps/wallet/src/route-trees.tsx`) runs one more check after `guardRouteTree`, for sessions that are `authenticated` with `acceptedToS: ACCEPTED`:

1. If the target is exempt (D2), do nothing.
2. If the terms were just accepted (D12) and the onboarding is done, read `GET /users/:id/authenticators`; with no PIN and the capability (D3), redirect to `/welcome?step=pin&next=<href>`.
3. Otherwise read the settings with `queryClient.ensureQueryData` (no retry); if `onboardingCompleted === false` and the onboarding is not dismissed (D5), redirect to `/welcome?next=<href>`.

The decision is a pure function in `apps/wallet/src/layouts/route-access.pure.ts`, unit-tested for every row of D2, D3, D5 and D6.

### `/welcome`

| `onboardingCompleted` | `step` | Just accepted terms | PIN step allowed (D3) | Shows |
|---|---|---|---|---|
| `false` | none or `pin` | any | yes | PIN step, then the tour |
| `false` | none or `pin` | any | no | the tour |
| `false` | `tour` | any | any | the tour |
| `true` | `pin` | yes | yes | PIN step only, then `next` |
| `true` | `tour` | any | any | the tour (replay, no write) |
| `true` | anything else | any | any | redirect to `next` |

`next` is sanitized like the session slice (`safeNext`, `apps/wallet/src/layouts/route-access.pure.ts`). After a replay from the profile, focus returns to "Show the tour again".

### Proposed EN copy

| Place | Copy |
|---|---|
| Terms box | Region name "Terms of Service". Button "Read to the end to accept", then "Accept". Live region "You can accept the terms now." |
| PIN step | Title "Set your PIN". Text "At the bar you pay by typing your number and this PIN on the till. You find your number on your profile." Fields and errors as the profile's Change PIN dialog. Buttons "Save PIN" (primary) and "Skip for now". |
| Tour card 1 | "Your balance": "This is the money on your SudoSOS account. What you buy at GEWIS is paid from it." |
| Tour card 2 (D10) | "Top up": "Add money on the home page. Your balance goes up as soon as the payment is confirmed." |
| Tour card 3 | "Paying at the bar": "Type your number and PIN at the till. You can also link your card there and pay by tapping it." |
| Tour card 4 | "Your activity": "Every purchase and top-up is listed under Activity in the menu." |
| Tour controls | "1 of 4", "Back", "Next", "Skip tour", and "Done" on the last card. After a saved PIN: status "Your PIN is set." above the first card. |
| Profile row | "Tour", value "Show the tour again". |

NL copy is written in Stage B, with the EN/NL parity check.

### Contract

- **Generated operations:** `getUserSettings`, `patchUserSettings` (with `onboardingCompleted` after `BE-onboarding-setting` and `pnpm generate:api`), `getUserAuthenticatorStatus`, `updateUserPin`, `acceptTos` (unchanged).
- **Domain wrappers:**
  - `packages/api/src/domains/settings.ts`: `onboardingStatusOptions(userId)` on `getUserSettingsOptions` with `retry: false`, and `useCompleteOnboarding(userId)`, which sends `{ onboardingCompleted: true }` and writes the response into the settings query on success. It shares the query key with the colour theme; the theme's own `useQuery` may still refetch, because `staleTime` is 0. No money here.
  - `packages/api/src/domains/profile.ts`: `useAuthenticatorStatus(id)` and `authenticatorStatusOptions(id)` on `getUserAuthenticatorStatusOptions`. `useChangePin` also invalidates that key.
  - Settings and authenticator status stay session-scoped (`isSessionScopedQuery`), so sign-out clears them.
- **Form schemas:** `pinFormSchema` (four digits plus repeat) from `packages/auth` (D7).
- **Client state:** `step` and `next` in the search params; the current tour card in component state; `OnboardingState` in the router context (D12). No store libraries, no raw `useEffect`.
- **New `@sudosos/ui` parts (small prep PR, Storybook and a11y tests):** a read-progress button (fill, locked and unlocked states, glow, reduced motion) and a scroll region that reports the furthest point read and re-checks on resize. The tour itself uses `Card`, `CardTitle` and `Button`.

## 7. Verification Checklist (Stage B Definition of Done)

- [ ] Fresh-context Nuance Auditor (`docs/nuance-auditor-prompt.md`) ran on this spec; all `N*` questions resolved and merged on `next`.
- [ ] `BE-onboarding-setting` merged on `develop`, `develop` merged into `next`, `@sudosos/api` regenerated.
- [ ] Doc-only nuance backported: a short "First sign-in" paragraph in `backend/docs/content/general/` saying that `onboardingCompleted` is a wallet preference the backend only stores.
- [ ] Playwright specs in `e2e/specs/wallet/onboarding.spec.ts` (S1-S12) using ARIA handles; phone viewport for S1, S2 and S7.
- [ ] Unit tests for the redirect decision (D2, D3, D5, D6), the `/welcome` table, the read-progress maths (short terms, 2 px tolerance, never shrinking) and the shared PIN schema.
- [ ] Storybook stories with interaction and a11y tests for the read-progress button (0%, half, unlocked, reduced motion) and the scroll region; stories for the PIN step and a tour card in every state (loading, failed save, long Dutch text, 320 px).
- [ ] `pnpm check` and `pnpm build:apps` pass.
- [ ] `pnpm verify wallet/onboarding` passes, and so do the stories changed in section 9.
- [ ] GitHub Project Draft card moved to `In Review`.

## 8. Backend Defects Observed (Perfect-World Policy)

| ID | Tier | Defect & Evidence (`file:line`) | Action |
|---|---|---|---|
| `BE-onboarding-setting` | Blocker | No user setting remembers that someone finished the onboarding (`entity/user-setting.ts:67-72`, `user-settings/user-settings-defaults.ts:29-34`). Without it the wallet cannot tell a new user from a returning one after a new terms version. | Port `25ce486c`, `4b0d851a` and `6b8cf863` to `develop` by hand (they no longer apply, because `themeChoice` was added to the same files): add `onboardingCompleted: boolean` (default `false`) to `IUserSettings`, the defaults, `toResponse`, `PatchUserSettingsRequest` and `UserSettingsResponse`; a migration with a new timestamp that sets it to `true` for every user with a `terms_of_service_acceptance` row; tests; regenerate `@gewis/sudosos-client`. |
| `BE-pin-notify-after-commit` | Hardening | `updateUserPin` stores the PIN, then awaits the `ChangedPin` notification inside the same `try`, so a failing notification turns a stored PIN into a 500 (`controller/user-controller.ts:647-657`). Also affects `wallet/profile`. | Let a notification failure be logged without failing the request (N5). |

Stale statements found elsewhere (not changed by this spec): `specs/wallet/profile.md` section 2 still says the backend accepts `-123` as a PIN, fixed since `BE-pin-format`. `specs/wallet/session.md` 1d.1 and `docs/backend-nuance-audit.md` say the sliding refresh re-signs the old claims; since `8ed46117` it re-derives them (`docs/frontend-decisions.md`, Tokens).

## 9. Changes to other slices

| Slice | Change |
|---|---|
| `wallet/session` | S3's layout sentence changes from "one page-level document … accepting never needs a scroll to the end" to the scroll box with the read-progress button (N1). Every story that accepts the terms scrolls the box first, through one shared driver helper: S3, S10, S10b, S16, S17. S10's new GEWIS member is not made by `arrange-user`, so after the terms they now land on `/welcome`. Update the Terms entry in `docs/frontend-decisions.md`. |
| `wallet/balance-and-topup` | S8a accepts the terms, so it uses the same driver helper. |
| `wallet/profile` | The PIN form moves to `packages/auth` (D7). The settings card gets the "Tour" row linking to `/welcome?step=tour&next=/profile` (S8). S15 allows the one onboarding settings read (N4). `e2e/specs/wallet/beta-preference.spec.ts:28` fails the next `/settings` call of any method once; limit it to `PATCH`, so the onboarding read cannot take the failure. |
| `backoffice/shell` | `/backoffice/tos` shares the gate (N1); its S8 accepts the terms, so it uses the driver helper. |
| App shell | The check in the `authenticated` tree and `OnboardingState` in the router context (section 6, D12). |
| Scenario CLI | `arrange-user` marks the onboarding done (D8); new `backend/cli/scenario/wallet-onboarding.ts`. |

## 10. Proposed board cards (SudoSOS v2)

Not created; the maintainer creates them.

| Card | Scope | Depends on |
|---|---|---|
| Remember finished onboarding (backend, `develop`) | `BE-onboarding-setting` | none |
| Keep a stored PIN from failing on the mail (backend, `develop`) | `BE-pin-notify-after-commit` | none |
| Accept the terms after reading to the end | S1, the two `@sudosos/ui` parts, the session and backoffice test changes | none |
| Share the PIN form | D7 | none |
| Onboarding after the terms | S2-S7, S9-S12 | backend setting card, PIN form card |
| Replay the tour from the profile | S8 | onboarding card |
