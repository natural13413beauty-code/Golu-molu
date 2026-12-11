# Golu Molu — end-to-end encrypted build

This build encrypts **message text and voice-note bytes in the browser before they reach Supabase**.

## What encryption means here

- AES-256-GCM authenticated encryption using the browser's Web Crypto API.
- A 256-bit AES key is derived locally from a shared room passphrase with PBKDF2-HMAC-SHA-256 (600,000 iterations).
- Each message/voice note uses a fresh random 96-bit AES-GCM nonce.
- Sender, recipient and message type are authenticated as additional data.
- Supabase stores ciphertext and small encryption metadata, not readable message text or playable voice audio.
- The room passphrase and derived key are not sent to Supabase and are not stored in browser local storage. The key stays in page memory and is cleared on sign-out/page reload.

## Important limitations — please read

This is a **shared-passphrase E2EE design**, not the Signal protocol:
- It does not provide forward secrecy or automatic key rotation. If the shared passphrase is exposed, stored messages may be decryptable.
- Either authorised participant knows the shared secret and can create valid encrypted content.
- It has not had an independent security audit. Do not treat it as suitable for high-risk or life-critical communications.
- A compromised phone/browser, screenshots, screen recordings, notification previews, copied text, or someone looking at an unlocked device can expose messages.
- Deleting a row/object does not guarantee immediate removal from provider backups.
- The server still sees account IDs, sender/recipient IDs, timestamps, message sizes, and traffic patterns.

## Passphrase setup

Before using chat, create one **unique, high-entropy room passphrase** and share it with the other person in person or through a trusted channel separate from this website. Use at least 20 characters; six randomly chosen words are a better target. Do not reuse an email, social, or banking password.

Both people must type the exact same passphrase each time they unlock the room. If it is forgotten, encrypted messages cannot be recovered. Do not put it in GitHub, Vercel environment variables, Supabase, or this README.

## 1. Supabase account identities (administrator setup only)

The two people do **not** enter email addresses or passwords in Golu Molu. Supabase Auth still uses two internal user identities behind the scenes so that database row-level security and authenticated sessions work. Create or keep two confirmed Supabase Auth users in the dashboard, then copy their UUIDs. Their internal email addresses are not shown in the app login screen and no email is sent during PIN login.

## 2. Create the database and private storage

1. Open Supabase **SQL Editor**.
2. Run the complete `supabase/setup.sql` file from this ZIP.
3. At the bottom of that SQL, uncomment and edit the `insert into public.allowed_users` statement with the two real Auth UUIDs and display names, then run it.

The room requires exactly two rows in `public.allowed_users`.

**Use a fresh Supabase project for this schema if you previously ran the earlier non-E2EE Golu Molu SQL.** The earlier schema allowed plaintext voice metadata rules and has a different table constraint. Do not assume rerunning this new setup file safely migrates an existing database.

## 3. Configure Vercel

In Supabase Project Settings → API, copy the Project URL and the public anon/publishable key. Never use the `service_role` or secret key in frontend code.

In Vercel → Project → Settings → Environment Variables, add:
- `VITE_SUPABASE_URL` = your Supabase project URL
- `VITE_SUPABASE_ANON_KEY` = your public anon/publishable key

Add to Production (and Preview if needed), save, then redeploy.

Vercel build settings:
- Framework: Vite
- Root: `./`
- Build: `npm run build`
- Output: `dist`

## 4. Deploy from GitHub

Upload the contents of this folder to the root of the GitHub repository (not the enclosing folder). The root should contain `index.html`, `package.json`, `src/`, `supabase/`, and `vercel.json`.

## 5. Optional local development

```bash
npm install
npm run dev
```

## Message behaviour

- Text is encrypted locally before insertion into the database.
- Voice is encrypted locally before upload to the private storage bucket.
- The receiver decrypts messages only after entering the room passphrase.
- Recipient taps **Seen · delete** to delete a text message. A voice note is deleted after playback finishes.
- Unread messages remain until the recipient deletes/plays them.
- Encryption requires a modern browser and HTTPS (Vercel provides HTTPS).

## Testing before real use

1. Test with two separate browsers/devices and the two separate Supabase accounts.
2. Enter the exact same room passphrase on both.
3. Send a text; confirm it decrypts on the other device.
4. Send a voice note; confirm it plays on the other device.
5. Enter a wrong passphrase on one device; decryption should fail rather than show plaintext.
6. Inspect Supabase `messages.body`: it should contain JSON encryption metadata and base64 ciphertext, not readable text.
7. Download a voice object from Storage: it should be ciphertext, not a playable audio file.
8. Test deletion and verify the row/object disappears.

If you previously tested the non-encrypted app with real messages, those old rows may still contain plaintext. Do not reuse them; create a fresh Supabase project or securely remove the old database rows and voice objects before use.


## Presence, typing and emojis (added)

- Online indicator uses Supabase Realtime Presence while the chat is unlocked.
- Last seen is a best-effort timestamp updated every 30 seconds while the room is open. Browser/app termination and network loss can delay the final timestamp; it is not a forensic activity record.
- Typing status uses Realtime Broadcast and is temporary. It is not stored as a message.
- Emoji picker inserts emoji characters into the message composer. The message is still encrypted as a whole before upload.
- Presence and typing metadata are not message content and are not end-to-end encrypted. Supabase can observe presence/typing events and approximate activity.
- The SQL now adds `last_seen_at`, an own-account update policy, and Realtime publication for `allowed_users`. If using an existing project, apply the added column/policy/publication statements carefully; the complete setup SQL is intended for the project schema described above.

## Version 2 feature pack

This update adds the following UI and database features:

- **Message reactions:** ❤️ 😂 👍 reactions. The emoji reaction records are metadata in Supabase, not encrypted message content.
- **Replies:** messages can reference the message being answered.
- **Edit:** the sender can edit their own text messages; the replacement text is encrypted before saving. An `edited_at` timestamp is stored.
- **Encrypted photo sharing:** images up to 8 MB are AES-GCM encrypted in the browser and uploaded as ciphertext to the private storage bucket. The receiver decrypts locally when opening the photo. The opened photo is removed from the message list after being seen.
- **Disappearing timer:** choose Off, 1 minute, 10 minutes, 1 hour or 24 hours for new text, voice and photo messages. Expired rows/files are purged when either participant opens the unlocked room; this is best-effort client cleanup, not a guaranteed server-side scheduled deletion.
- **Themes:** Midnight, Rose, Ocean and Light. The theme choice is stored locally in that browser.
- **Notification sound / mute:** a short incoming-message chime can be muted. Browser audio restrictions may prevent a sound until the page has been interacted with.
- **Voice playback speed:** 0.75×, 1×, 1.25×, 1.5× and 2×.

### Database requirement for this version

The SQL in `supabase/setup.sql` is for a **fresh Supabase project**. It includes the new `image` message kind, `reply_to`, `edited_at`, `expires_at`, and `message_reactions` table. If you already created the earlier Golu Molu schema, do not blindly rerun the whole setup file: back up first and apply a reviewed migration, or create a fresh Supabase project and configure its two users again. Existing messages may remain encrypted, but the new UI expects the updated schema.

### Feature limitations to understand

- Reply references are stored as message IDs; the interface currently displays a simple reply marker rather than quoting/decrypting the original message text inside the reply header.
- Reactions, reply IDs, edit timestamps, expiry timestamps, presence and typing are metadata visible to Supabase. Only message text and media bytes are encrypted by the browser.
- Expiry cleanup is best effort and only runs when a participant opens the unlocked room. It is not a guaranteed timer running on the server while both devices are offline.
- Photo and voice storage share the private `voice-messages` bucket; uploaded media is ciphertext. The UI limits selected photos to 8 MB.
- The chime is a simple browser-generated tone, not a custom uploaded sound file.
- This remains a shared-passphrase encryption design, not Signal protocol, and has not been independently audited.


## V3 additions
- Local message search, starred and pinned messages (stored in this browser).
- Local draft persistence, message forwarding for text, encrypted photo captions, connection indicator.
- Server-verified individual 8-digit PIN login (see V3.1 setup below).
- Existing themes, mute, reactions, replies, edits, photo/voice encryption and disappearing-message options remain.

### Important limitations
The server-verified PIN login protects account access, but a compromised or unlocked device can still expose an active session or decrypted messages. Pinned/starred state and drafts are local to each browser. Browser online/offline status is not proof that Supabase is reachable. Message search searches decrypted messages currently loaded in this browser. Text forwarding creates a new encrypted message. This app does not provide a guaranteed push notification service or remote device-session revocation.


## V3.1 — Server-verified two-PIN login

The login screen asks the person to choose **Golu** or **Molu** and enter their own 8-digit PIN. No Google login or email/password entry is shown. The PIN is checked only inside the Supabase Edge Function. A successful check creates a one-time Supabase magic-link token internally, which the browser exchanges for a normal authenticated Supabase session. The internal Auth email is never sent a message.

### Important distinction

- Each person has a separate 8-digit PIN.
- The shared E2EE room passphrase remains separate and is still entered after PIN login.
- The server stores a keyed HMAC of each PIN, not the PIN itself. The HMAC pepper is a server-only secret.
- Five failed PIN attempts trigger a 15-minute lock for that account. This protects against guessing but can also temporarily lock out the account if someone deliberately enters wrong PINs.
- The app signs out after 30 minutes without detected activity.
- This is a custom authentication flow and has not received an independent security audit. Use strong, non-obvious PINs and keep both phones protected.

### V3.1 setup (do this before deploying the new frontend)

1. Keep the two existing Supabase Auth users and the two matching `allowed_users` rows. You do not need to create new Auth users if the existing two are correct.
2. In Supabase SQL Editor, open `supabase/pin_auth.sql`. Replace `FIRST_AUTH_USER_UUID` and `SECOND_AUTH_USER_UUID` with the same UUIDs already used in `allowed_users`, then run the SQL. The mapping is `golu` to the first UUID and `molu` to the second UUID.
3. In Supabase → Edge Functions, create a function named `golu-pin-auth` and deploy the source from `supabase/functions/golu-pin-auth/index.ts`. Turn **Verify JWT OFF** for this function; the function itself validates the PIN before issuing a session.
4. In Edge Function Secrets, set:
   - `PIN_PEPPER` — a newly generated random secret of at least 32 characters. Keep it private and stable; changing it invalidates both stored PIN verifiers.
   - `PIN_SETUP_SECRET` — another separate random secret, used only while enrolling or changing PINs.
   - `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` if they are not already available to Edge Functions in your project. The service-role key must remain server-side.
5. From the Edge Function dashboard's test/invoke panel, enrol Golu using this JSON body (replace the example PIN and secret):

```json
{ "action": "enrol", "account": "golu", "pin": "YOUR_8_DIGIT_PIN", "setupSecret": "YOUR_PIN_SETUP_SECRET" }
```

6. Repeat for Molu with `"account": "molu"` and a different 8-digit PIN. Never use the same PIN for both people.
7. After both enrolments succeed, **remove `PIN_SETUP_SECRET` from Edge Function Secrets**. Keep `PIN_PEPPER`. To change a forgotten PIN later, temporarily add a new setup secret, enrol the replacement PIN through the dashboard, then remove the setup secret again.
8. Keep the existing Vercel environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. Do not add the service-role key, PIN pepper, setup secret, or room passphrase to Vercel.
9. Upload the project files to the root of the GitHub repository and redeploy Vercel. On each device, the first launch after upgrade will sign out the old persisted email/password session and show the new PIN login.
10. Test each account on a separate device. Confirm that the correct PIN signs in, a wrong PIN fails, the fifth failed attempt temporarily locks that account, the shared room passphrase still unlocks E2EE, and both users can exchange encrypted messages.

**Do not run the entire original `setup.sql` again on an existing V3 database.** For an existing V3 installation, run only the new `pin_auth.sql` after filling in the UUIDs. The full `setup.sql` remains the fresh-install schema and also contains the same V3.1 additions near its end.

### Account recovery

There is no public “forgot PIN” flow. If a PIN is forgotten, the project administrator must use the protected dashboard enrolment process to set a new one. This does not recover a forgotten E2EE room passphrase.
