# Legal and privacy log

Weekly review by the legal agent. I am not a licensed lawyer: anything that needs one is in `HUMAN_TODO.md` → Legal. Risks: High / Medium / Low.

## 2026-11-11 (first review)

**What the app does with data:** see `docs/PRIVACY.md` (new). Accounts via Sign in with Apple, household data in Postgres on Railway, clips and snapshots in an S3 bucket (7 days), live video through LiveKit Cloud (not stored), Apple push and StoreKit. No analytics or crash SDKs. On-device analysis.

**Fixed this week**
1. Added `DELETE /me` (backend, tested): deletes the account, phones and push tokens, and for a lone owner the whole household with events, summaries and stored files.
2. Wrote `docs/PRIVACY.md` (true data map and a list of protections that do not exist), English and Hebrew privacy policy and terms (drafts in `docs/legal/`), in-app notice texts, and a draft App Store label (`docs/APP_STORE_PRIVACY.md`).
3. Microphone usage string now says clips include sound (English and Hebrew).
4. Vendored the `legal` and `gdpr-compliant` skills.

**Open risks**
- **High:** No in-app account deletion. Apple rejects apps that create accounts without it (5.1.1(v)); also GDPR Art. 17 and Israeli access/erasure rights. Backend is ready; iOS button is a backlog task.
- **High:** Privacy policy and terms are not published, and the operator is not named. Needed for the App Store and for any real user. HUMAN_TODO.
- **High:** Camera records video and sound of other people (guests, walkers, cleaners) with no notice to them or the owner. Draft notices written; iOS task open. Lawyer should review the sound-recording angle.
- **Medium:** Data regions are not pinned or documented (Railway, bucket, LiveKit); international transfers and DPAs unsigned.
- **Medium:** Events and daily summaries never expire (storage limitation).
- **Medium:** Apple sign-in token is not revoked at deletion (Apple requirement).
- **Medium:** Server logs contain invite tokens in URL paths and IP addresses.
- **Low:** No data export; no stated breach process; Israeli Amendment 13 database duties not assessed (lawyer).

**Checked, fine:** training-data sharing is opt-in and off by default; clips auto-delete; presigned links are short-lived; the camera shows when someone is watching or talking; no tracking, so no ATT prompt.

### 2026-11-11 (follow-up, "closing corners")

Fixed: events and daily summaries now expire after 365 days (`EVENT_RETENTION_DAYS`); request logs no longer contain invite tokens, query strings or IP addresses; owners can delete a household without deleting their account (`DELETE /household`). All with tests. Policy and `PRIVACY.md` updated to match.
Still open: in-app delete-account and notices (iOS), publishing the texts (owner details), regions and DPAs, Apple token revocation, data export. Medium risks "events never expire" and "logs contain tokens" are closed.

Also done: "Delete account" in the app (Household settings and the create-household screen), with confirmation, both languages, and `DogMonitorAPI.deleteAccount()` with tests. The High risk "no in-app account deletion" is closed once CI confirms the Swift builds (no Swift toolchain in this environment).

Also done: camera-setup notice about guests and sound (both languages); `GET /me/export` (JSON of the account, household, dogs, devices, events, summaries; no clips, secrets or keys), tested. Open and now only waiting on you or on the pages going live: publishing the texts, regions and DPAs, Apple token revocation, sign-in footer links, export button in the app.

## 2026-11-15 (weekly review 2)

**What changed in the app this week (from `git log`):** end-to-end encrypted live view with a household key and key rotation, daily highlight reel (stored video), weekly insights and the vet PDF, Lifetime Premium, plan-based clip retention (free 1 day, Premium 30 days, only when `ENFORCE_PLAN_LIMITS` is on), invite preview (inviter's first name), pre-launch waitlist with a landing page (`/join`), security-audit fixes (rate limits, race fixes, household storage prefix deletion). CI on `main` is green (core, iOS, backend), which also confirms the Swift for in-app account deletion and data export built.

**Fixed**
1. `PRIVACY.md` and both privacy policies now cover the highlight reel, the waitlist, the invite preview and the plan-based retention (policy keeps 7 days until paid plans start, with a bracket to update).
2. Waitlist addresses are deleted after 18 months (`purgeOldWaitlist`, tested); unsubscribe already deletes the row at once.
3. Landing page note now says we keep only the email and that the message has a leave link (English and Hebrew).
4. Account deletion and data export are confirmed built on `main` (CI green): High risk "no in-app account deletion" closed.

**Open risks**
- **High:** Policy and terms are still unpublished and the operator is unnamed (HUMAN_TODO). Needed before App Store submission and before any real user.
- **Medium:** Waitlist email: Israeli Spam Law consent and sender identity, and a sending service with a DPA, are needed before the first email (HUMAN_TODO).
- **Medium:** Recording of third parties and sound: notice exists on the camera setup screen, but a lawyer should review consent for sound recording.
- **Medium:** Data regions and DPAs (Railway, bucket, LiveKit) not decided or signed.
- **Medium:** Sign in with Apple token not revoked on account deletion (blocked on the owner's key).
- **Low:** Landing page and sign-in screen have no privacy-policy link until `/privacy` is published.

**Checked, fine:** E2EE claim appears only where true (live view, not clips); marketing waits for the real-phone check; no analytics or ad SDKs; clips and reels expire; export and deletion work; rate limits on public endpoints.

## 2026-11-22 (weekly review 3)

**What changed in the app this week:** nothing. `main` has no new commits since 2026-11-13 (CI green on b0c5a94); the agent loop, daily reel and the old lawyer loop were switched off on 2026-11-13, and the backlog is waiting on the owner. The legal branch still has last week's commits unmerged (waitlist purge, landing note, policy updates).

**Fixed**
1. Privacy policy (English and Hebrew) now has a California section: no sale or sharing, categories, rights to know, delete and correct (CCPA/CPRA notice).
2. App Store label draft lists the daily highlight reel under Photos or Videos.

**Open risks** (unchanged, all waiting on the owner or a lawyer)
- **High:** Policy and terms unpublished; operator unnamed.
- **Medium:** Waitlist email needs Spam Law consent wording, a sender identity and a sending service with a DPA before the first email.
- **Medium:** A removed member or revoked camera may stay in the live room (not evicted from LiveKit). Owner check is in HUMAN_TODO.
- **Medium:** Lawyer review of recording other people's sound.
- **Medium:** Data regions and DPAs (Railway, bucket, LiveKit); Sign in with Apple token not revoked on deletion (needs the owner's key).
- **Low:** No policy link on the landing page and sign-in until `/privacy` is published; `request.ip` and X-Forwarded-For check on Railway.

## 2026-11-29 (weekly review 4)

**What changed in the app this week:** nothing. `main` is still at b0c5a94 (2026-11-13, CI green); no commits, no new data handling, nothing changed in `HUMAN_TODO.md`. This branch still has 2 commits that are not in `main` (waitlist purge, landing note, privacy policy updates, California section).

**Fixed:** nothing new.

**Open risks** (unchanged from 2026-11-22)
- **High:** Policy and terms unpublished; operator unnamed.
- **Medium:** Waitlist email (Spam Law consent, sender identity, sending service with a DPA); removed members may stay in the live room; lawyer review of recording other people's sound; data regions and DPAs; Sign in with Apple token not revoked on deletion.
- **Low:** No policy link on the landing page and sign-in until `/privacy` is published; X-Forwarded-For check on Railway.

Nothing here can move until the owner fills the operator fields (`docs/legal/*`) and the `HUMAN_TODO.md` Legal items, and merges this branch.

## 2026-12-06 (weekly review 5)

**What changed in the app this week:** nothing. `main` is still at b0c5a94 (2026-11-13, CI green). This branch is 3 commits ahead of `main`.

**Fixed:** nothing new.

**Open risks:** unchanged since 2026-11-22. High: policy and terms unpublished, operator unnamed. Medium: waitlist email consent and sender DPA; removed members may stay in the live room; lawyer review of sound recording; data regions and DPAs; Sign in with Apple token not revoked on deletion. Low: no policy link on the landing page and sign-in; X-Forwarded-For check.

These wait on the owner (`HUMAN_TODO.md` → Legal) and on merging this branch into `main`. Consider switching this review to monthly while nothing changes.

## 2026-12-13 (weekly review 6)

**What changed in the app this week:** nothing. `main` is still at b0c5a94 (2026-11-13, CI green). This branch is 4 commits ahead of `main`.

**Fixed:** nothing new.

**Open risks:** unchanged since 2026-11-22 (7 open). High: policy and terms unpublished, operator unnamed. Medium: waitlist email consent and sender DPA; removed members may stay in the live room; lawyer review of sound recording; data regions and DPAs; Sign in with Apple token not revoked on deletion. Low: no policy link on the landing page and sign-in; X-Forwarded-For check.

Waiting on the owner (`HUMAN_TODO.md` → Legal) and on merging this branch into `main`.

## 2026-12-20 (weekly review 7)

No change since 2026-12-13: `main` is still at b0c5a94 (CI green), nothing new in the app, backlog or `HUMAN_TODO.md`. Fixed: nothing. Open: the same 7 risks (see 2026-11-22). This branch is 5 commits ahead of `main`, unmerged.
