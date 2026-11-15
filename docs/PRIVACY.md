# Privacy: what Dog Monitor does with data

Source of truth for the privacy policy, the App Store privacy label and the legal review. It describes what the code does **today** (2026-11-11). If the code changes, change this file in the same commit. Do not claim a protection that is not listed under "Protections that exist".

## Who is involved

| Role | Who |
|---|---|
| Controller / operator | The owner of Dog Monitor (company details: see `HUMAN_TODO.md`, not yet filled in) |
| Processors | Railway (API + Postgres), the S3-compatible bucket provider (Cloudflare R2 or Railway bucket), LiveKit Cloud (live video relay), Apple (Sign in with Apple, push, subscriptions) |
| Data subjects | The signed-in household members, and anyone the camera happens to see or hear |

## Data map

| Data | Why | Where it lives | How long | Who can see it |
|---|---|---|---|---|
| Apple user id (`apple_sub`) and name (only if Apple shares it; email is not requested or stored) | Sign in | Postgres `users` | Until the account is deleted | Backend only |
| Household name, members and roles | Family sharing | Postgres | Until the account / household is deleted | Household members |
| Dog name, life stage, traits, alert style, dog photo (JPEG) | Personalisation, notifications | Postgres `dogs`, `dog_photos` | Until the dog or account is deleted | Household members |
| Camera and viewer phones: name, model, app version, push token, battery, charging, thermal state, dog state, time zone, last-seen time | Pairing, push, "camera offline / low battery" alerts | Postgres `devices` | Until the account is deleted or the phone is removed (removal clears the push token) | Household members (name, status) |
| Zones drawn on the camera view (door, forbidden, bed) | Event detection | Postgres `zones` | Until the camera is deleted | Household members |
| Events: type, dog state, start/end, confidence, right/wrong feedback | Timeline, notifications | Postgres `events` | 365 days (`EVENT_RETENTION_DAYS`, min 30), deleted daily once their files are gone | Household members |
| Daily summaries: rest minutes, bark count, activity per hour, minutes per dog state | Daily summary | Postgres `daily_summaries` | 365 days (`EVENT_RETENTION_DAYS`), deleted daily | Household members |
| Event snapshots (JPEG) and clips (video **with audio** when microphone is allowed) | Show what happened | Bucket, keys on `events` | `CLIP_RETENTION_DAYS` (default 7 days) while plan limits are off. With `ENFORCE_PLAN_LIMITS=true`: free plan 1 day, Premium 30 days (`PLAN_FEATURES`). Deleted daily. Labeled clips of households that opted in to "help improve detection" are kept up to 90 days | Household members through short-lived links (10 min) |
| Live video and audio, and talk-back audio | Watch live | Streamed through LiveKit Cloud, end-to-end encrypted (LiveKit can't decrypt); not stored by Dog Monitor | Not stored | Household members who press "watch live" |
| Household live video key (32 random bytes) | End-to-end encryption of live view | Only in the Keychain of the household's phones (this device only). Never sent to the server; the server stores only `households.live_encrypted` and a random key id (`live_key_id`, made separately from the key, so it reveals nothing about it) | Until the app is deleted, or the account is deleted | The household's phones |
| Daily highlight reel (video stitched on the camera phone from that day's clips; Premium) | Daily summary | Bucket, key on `daily_summaries` | Same as clips: counted from the end of the summary's day, deleted daily | Household members through short-lived links |
| Waitlist (pre-launch landing page `/join`): email, language, source tag, unsubscribe token | One launch email | Postgres `waitlist` | Until the person unsubscribes (one click, deletes the row) or asks for deletion. Deleted after 18 months (`WAITLIST_RETENTION_DAYS`) | Operator (admin stats are counts only) |
| Invite preview: the inviter's first name and the household name, shown to whoever holds an invite token before joining | "Join <household>?" | Read from Postgres, not stored again | Token lifetime | The invite holder |
| Weekly insights and the 30-day vet PDF | Premium insights | Computed on the phone from the summaries; the PDF is created on the phone and shared by the user | Not stored by us | The user |
| Notification settings (per event type, quiet hours) | Pushes | Postgres | Until the account is deleted | The user |
| Live Activity push tokens | Dynamic Island updates | Postgres | Until the activity ends or the account is deleted | Backend |
| Subscription: plan, product id, expiry, original transaction id, environment | Premium | Postgres `households` | Until the household is deleted | Backend |
| Invites: token, 6-digit code, expiry | Add family | Postgres | Until used / expired / household deleted | Backend |
| Server logs: request method, URL path (invite tokens and query strings removed), status, errors. The app does not log IP addresses; Railway's own proxy logs may | Operation and security | Railway logs | Set by Railway (not configured by us) | Operator |

## Analysis happens on the phone

Bark detection, dog detection, motion and zone logic run on the camera phone. Only the events they produce, a snapshot and a clip go to the server. No third-party analytics or crash-reporting SDK is in the app or backend (checked 2026-11-11: the only SDKs are LiveKit and Apple frameworks). No advertising, no tracking, no data sale or sharing for advertising. Therefore no App Tracking Transparency prompt.

## People other than the owner

A camera can see and hear guests, dog walkers and cleaners. Today: the camera screen shows how many people are watching and when someone is talking through the phone (SPEC §10). There is no sign-off or notice text for the people being recorded, and the owner is not told to inform them. Tracked in `LEGAL_LOG.md` and `BACKLOG.md`.

## Protections that exist

- Traffic to the API, LiveKit and the bucket uses TLS. Live video uses WebRTC (DTLS-SRTP) between the phones and LiveKit.
- **End-to-end encrypted live view** (since 2026-11-11, SPEC §10): every video and audio frame, including talk-back, is encrypted on the sending phone with LiveKit frame encryption (AES-GCM) under the household's shared key, which reaches other phones only in the invite QR code and the invite link fragment. LiveKit relays ciphertext. Limits: phones on an older app version, or households whose owner hasn't opened the new version yet, still watch in the clear (TLS + DTLS-SRTP only); when a member is removed or a device revoked, the owner's phone makes a new key the next time it loads the household, and the other phones and cameras scan the owner's invite code once (until then they can't watch live; the removed person keeps the old key, which no longer opens new video); clips and snapshots are not end-to-end encrypted.
- Every API route is scoped to the caller's household; presigned media links are short-lived (upload 15 min, download 10 min).
- Device secrets are stored hashed; devices can be revoked; removing a member revokes their phones and clears push tokens.
- Training data sharing is **off by default** and chosen by the household owner.
- Account deletion: `DELETE /me`; household deletion: `DELETE /household` (owner). In-app: "Delete account" in Household settings and on the create-household screen. The household-deletion button is not built yet. Deleting a household also deletes its whole storage prefix (`households/<id>/`), and records a tombstone that the daily retention job uses to delete the prefix again (late uploads with a URL presigned before the deletion), so a clip uploaded during the deletion is not left behind.
- Data export: "Download my data" in Household settings (`GET /me/export`, JSON without clips).
- Request logs carry only method and path; invite tokens, query strings and IP addresses are not logged by the app.

## Protections that do NOT exist yet (never claim these)

- **End-to-end encryption of clips and snapshots.** Only live view is end-to-end encrypted. Uploaded clips and snapshots are readable by the operator and the bucket provider.
- **A specific server region.** Railway, the bucket and LiveKit Cloud regions are not pinned or documented. Data may be processed outside the EU and Israel.
- **Encryption of the database or bucket beyond what the providers do by default.**
- **Revocation of the Sign in with Apple token on account deletion.**
