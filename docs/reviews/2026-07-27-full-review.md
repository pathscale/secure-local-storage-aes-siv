# secure-local-storage-aes-siv Review: full-crypto-focused

**Date:** 2026-07-27
**Scope:** entire repo. `src/*.ts` (all 6 files + `global.d.ts`, 893 lines total), `README.md`, `package.json`, `bun.lock`, `rslib.config.ts`, `tsconfig.json`, `biome.json`, `.npmignore`, `AGENTS.md`, `CLAUDE.md`, `.claude/settings.json`, plus git history including the reverted `6ec7dc4`.
**Commit:** `6e0d567` (clean tree, no uncommitted work)
**Reviewer slice:** full-crypto-focused. I am the only reviewer on this repo, so this document is intended to be complete rather than a slice.

## Summary

- This package does not deliver the security property its name, README, and npm keywords advertise. The headline defect is that **a 64-byte secret key is compiled into the published tarball** (`src/encryption.ts:8-13`) and is used **silently** whenever the caller-supplied `hashKey` is not exactly 64 bytes. The README's own environment-variable examples (`README.md:100,108,116,124`) and the built-in default (`SecureLocalStorage.ts:228`) both land on that fallback. I verified this by re-implementing `tryParseRawKey` and running the documented values through it: `'your-secret-key'` and `'secure-local-storage-default-key'` are both rejected and fall back to the hardcoded key. Everything encrypted by a default-configured consumer is decryptable by anyone who runs `npm pack`.
- **Answering the two questions from the nofilter.io sibling review, both affirmatively.** (a) Yes, the API and docs actively invite the sessionStorage mistake: the key is a `string` field named `hashKey` sitting between `prefix` and `debug` in a plain config object, the only post-construction entry point is `updateConfig`, the singleton is built at import time so the key must be re-supplied on every page load, the README never says "do not persist this", and the fail-open default means a missing key is indistinguishable from a correct one. nofilter.io's own source carries the matching TODO (`src/stores/secureStore.ts:13-15`: "no default/fallback key", "if key is missing, return something that lets us know"). (b) Yes, `debug: true` prints key material. `SecureLocalStorage.ts:39` and `SecureLocalStorage.ts:213` both `console.log` the whole `this.config` object, and `this.config.hashKey` is the raw key string. nofilter.io calls `updateConfig({ hashKey, prefix, debug: true })` on every login, which hits line 213, which prints the user's per-session AES-SIV key to the production browser console. Lines 68, 88 and 105 additionally print every decrypted plaintext.
- The associated data is a constant (`['AES-256-SIV', '3.1.0']`, `encryption.ts:29-32`). It is not bound to the storage key, so the cross-key swap attack named in the brief works exactly as described: copy `localStorage['sls_role']` into `localStorage['sls_isAdmin']` and it authenticates and decrypts. AAD was added in `c06730b` and binds only two compile-time constants, so it buys nothing an attacker cannot reproduce.
- There is **no KDF of any kind**. The `hashKey` string is used as raw key bytes. A 64-character passphrase is accepted verbatim as an "AES-256-SIV key" with no stretching and no warning.
- **Zero tests exist.** More painfully, commit `6ec7dc4` ("finish AES-SIV layer with 64-byte key contract, memory-only key injection, and tests") added 297 lines of tests and a fail-closed design with `MissingEncryptionKeyError` / `InvalidEncryptionKeyError` / `hasKey()` / no default key, and it was reverted wholesale by `ff98649` the same day. The current HEAD then re-applied only the cosmetic half of that work. Restoring `6ec7dc4` is the single highest-leverage action available.
- Supply chain is clean. `@noble/ciphers` and `@biomejs/biome` both resolve to the intended packages in `bun.lock`; the `biome`-instead-of-`@biomejs/biome` squat found in a sibling repo is **not** present here. No postinstall scripts, no git-ref dependencies, `files` correctly whitelists `dist` only.
- Top three things to do, in order: (1) delete `DEFAULT_SECRET_KEY` and make a missing or malformed key throw; (2) stop logging `this.config` and every plaintext under `debug`; (3) bind the storage key into the AAD.

## Findings

### [SEV-1] Hardcoded secret key ships in the published package and is the silent fallback for every malformed key

- **ID:** `slsaes-crypto-01`
- **Severity:** Critical
- **Category:** Security
- **Confidence:** High
- **Location:** `src/encryption.ts:8-13` (the key), `src/encryption.ts:107-110` (`loadSecretKey`), `src/encryption.ts:112-132` (`tryParseRawKey`), `src/encryption.ts:34-36` (constructor default `''`), `src/SecureLocalStorage.ts:226-233`, `src/index.ts:13`
- **What:** `DEFAULT_SECRET_KEY` is a 64-byte literal whose ASCII value is `"pathscale-sls-chacha20poly1305k1pathscale-sls-chacha20poly1305k1"`. `loadSecretKey` is `return this.tryParseRawKey(key) || DEFAULT_SECRET_KEY.slice()`. `tryParseRawKey` returns `null` for anything that is not exactly 128 hex chars, not base64 that decodes to exactly 64 bytes, and not exactly 64 UTF-8 bytes. There is no throw, no warning, no observable signal. The default `hashKey` (`SecureLocalStorage.ts:228`, the 32-byte string `'secure-local-storage-default-key'`) fails all three checks, so the module-level default export at `index.ts:13` is keyed with the hardcoded key at import time.
- **Why it matters:** I ran the parse logic against the values the README itself documents. Results: `'secure-local-storage-default-key'` REJECTED, `'your-secret-key'` (the README's env-var example at lines 100/108/116/124) REJECTED, a 32-byte base64 key (which `README.md:30,263` claims is the supported size) REJECTED. All three silently produce the hardcoded key. The attack is trivial and requires no XSS: `npm pack @pathscale/secure-local-storage-aes-siv`, read the constant out of `dist/encryption.js`, decrypt any `sls_`-prefixed localStorage blob from any user of any app that did not supply a 64-byte key. The three `// TODO: NUKE` comments (`encryption.ts:7`, `encryption.ts:108`, `SecureLocalStorage.ts:226`) show the authors know, but the package is published at 1.1.0 with the TODOs still in.
- **Fix:** Not mechanical, this is a breaking API change and it should be. Delete `DEFAULT_SECRET_KEY`, `generateDefaultHashKey`, and `generateSecretKey`. Make `EncryptionManager` hold `Uint8Array | null` and throw a typed `MissingEncryptionKeyError` from `encrypt`/`decrypt` when unkeyed, and a typed `InvalidEncryptionKeyError` when a supplied key is the wrong length. This is exactly what `git show 6ec7dc4:src/encryption.ts` already contains, so the fix is largely a revert-of-the-revert rather than new design work. Ship it as 2.0.0 and deprecate every 1.x on npm, because published 1.x data is retroactively compromised.
- **Effort:** M (the code exists in history; the work is reconciling it with `c06730b`'s 64-byte-only and AAD changes, plus consumer migration)
- **Blast radius:** Every consumer. Breaking. `nofilter.io/src/stores/secureStore.ts` is the known caller and is already waiting for this change.

### [SEV-2] `debug: true` prints the raw encryption key and every plaintext to the console

- **ID:** `slsaes-crypto-02`
- **Severity:** Critical
- **Category:** Security
- **Confidence:** High
- **Location:** `src/SecureLocalStorage.ts:38-40`, `src/SecureLocalStorage.ts:212-214` (key material), `src/SecureLocalStorage.ts:67-69,87-89,104-106,250-252` (plaintext)
- **What:** This is the direct answer to question (b) from the brief. `this.config` is `{ hashKey, prefix, disabledKeys, debug }` (`types.ts:4-13`), and `hashKey` **is the key**, not a hash of anything despite the name. Two call sites log that object whole:
  - `SecureLocalStorage.ts:39`: `console.log('SecureLocalStorage initialized with config:', this.config)` in the constructor.
  - `SecureLocalStorage.ts:213`: `console.log('Configuration updated:', this.config)` in `updateConfig`. Note the ordering: the merge at line 204 (`this.config = { ...this.config, ...newConfig }`) happens before the log, so it is the **new** key that gets printed.

  Separately, `setItem` logs the value being stored (line 68), and both `getItem` paths log the decrypted value (lines 88 and 105).
- **Why it matters:** nofilter.io's `setKey` calls `storage.updateConfig({ hashKey, prefix: "nf_", debug: true })` (`nofilter.io/src/stores/secureStore.ts:21`) on every login and on every re-run of the key effect. That is line 213 with `debug` already true, so the user's AES-SIV key is written verbatim to the production browser console, alongside every plaintext the app stores. Anything that scrapes `console` (a session-replay recorder, a third-party error reporter, a logging SDK, an extension, the brief's confirmed pattern 3 about third-party log sinks) exfiltrates the key without needing storage access at all. This makes the sessionStorage finding in the sibling review the *less* severe of the two key-exposure paths. Also note `environment.ts:21` hardcodes `debug: false`, so `debug` can only ever be turned on by an explicit config argument, which means every occurrence in the wild is a deliberate consumer call that the library's docs never warn about.
- **Fix:** Mechanical and should land today, independently of everything else. Never log the config object. Replace lines 39 and 213 with a keyed/unkeyed boolean, which is what the reverted commit did (`git show 6ec7dc4:src/SecureLocalStorage.ts:43` reads `console.log('SecureLocalStorage initialized (keyed:', this.encryption.hasKey(), ')')`). Reduce the value logs to key names and value types only, never values:
  ```ts
  if (this.config.debug) console.log(`sls: set ${key} (${typeof value})`);
  ```
  Add a line to the README saying `debug` must never be enabled in production, and consider gating it behind `process.env.NODE_ENV !== 'production'` so a consumer literally cannot ship it.
- **Effort:** S
- **Blast radius:** 6 log statements in one file. Not a breaking API change.

### [SEV-3] Associated data is a constant, so ciphertexts can be swapped between storage keys

- **ID:** `slsaes-crypto-03`
- **Severity:** Critical
- **Category:** Security
- **Confidence:** High
- **Location:** `src/encryption.ts:29-32` (the AAD getter), `src/encryption.ts:59,78,97` (its three uses), `src/SecureLocalStorage.ts:222-224` (`getStorageKey`, which is where the binding is missing)
- **What:** The AAD is `[ALGORITHM, this.version].map(s => textEncoder.encode(s))`, that is, the literal strings `'AES-256-SIV'` and `'3.1.0'`. Both are compile-time constants shared by every item, every key, and every consumer. The storage key is never passed into `EncryptionManager` at all: `SecureLocalStorage.setItem` calls `this.encryption.encrypt(value)` (line 61) and only afterwards computes `getStorageKey(key)` (line 62) for the localStorage write. The plaintext envelope (`EncryptedStorageItem`, `types.ts:77-82`) carries `data`, `type`, `timestamp`, `version`, and again no key name.
- **Why it matters:** This is the exact attack the brief asked me to test for, and it works. An attacker with write access to localStorage (XSS, a malicious extension, or physical access) can take the authenticated ciphertext stored at `sls_role` and copy it verbatim to `sls_isAdmin`. It authenticates, it decrypts, and the app reads a value the server never authorized for that slot. No key knowledge is required and AES-SIV's misuse resistance does not help, because the ciphertext is being replayed into a different context rather than forged. The same primitive also permits rollback: restore yesterday's `sls_session` blob and it validates, since `timestamp` is written (`encryption.ts:53`) but never read by `deserializeData` or anything else.
- **Fix:** Bind the fully-qualified storage key into the AAD, and pass it explicitly rather than deriving it inside `EncryptionManager`:
  ```ts
  // encryption.ts
  private aad(storageKey: string): Uint8Array[] {
      return [ALGORITHM, ENVELOPE_VERSION, storageKey].map(s => this.textEncoder.encode(s));
  }
  public encrypt(storageKey: string, data: StorageValue): string { /* aessiv(this.secretKey, ...this.aad(storageKey)) */ }
  public decrypt(storageKey: string, encryptedData: string): StorageValue { /* same */ }
  // SecureLocalStorage.ts:61-62
  const storageKey = this.getStorageKey(key);
  const encryptedValue = this.encryption.encrypt(storageKey, value);
  ```
  Use the prefixed key so that two instances with different prefixes cannot cross-contaminate either. Note this invalidates all existing ciphertexts, which is unavoidable and should be handled by the migration plan in `slsaes-crypto-10`. If rollback resistance is also wanted, bind an app-supplied epoch or the `timestamp` into the AAD and actually check it on read.
- **Effort:** M
- **Blast radius:** `EncryptionManager` public method signatures change (breaking for anyone importing `EncryptionManager` directly, which `index.ts:1` exports). All stored data becomes unreadable.

### [SEV-4] No key derivation function; any 64-character string is accepted as an AES-256-SIV key

- **ID:** `slsaes-crypto-04`
- **Severity:** High
- **Category:** Security
- **Confidence:** High
- **Location:** `src/encryption.ts:112-132` (`tryParseRawKey`), `src/SecureLocalStorage.ts:231-233` (`generateSecretKey`, which despite the name generates nothing)
- **What:** There is no KDF anywhere in the package. `grep -rn 'Math.random|getRandomValues|crypto\.' src/` returns nothing at all, which is correct for the deterministic SIV path but also confirms there is no PBKDF2, no HKDF, no Argon2, no salt, and no iteration count. `generateSecretKey` is `return this.config.hashKey || this.generateDefaultHashKey()`, a pass-through. The third branch of `tryParseRawKey` (lines 129-131) accepts any string whose UTF-8 encoding is exactly 64 bytes and uses those bytes as the key. `'a'.repeat(64)` is therefore an accepted "AES-256-SIV key" consisting of 64 copies of `0x61`.
- **Why it matters:** A user who reads "the key must be 64 bytes" will pad a passphrase to 64 characters, and the library will accept it with no warning and no stretching. Restricted to printable ASCII, 64 characters carries at most ~416 bits in theory but realistically far less for a human-chosen string, and with no KDF an offline attacker who obtains one ciphertext can guess candidate passphrases at raw AES-SIV speed with zero work factor. Separately, `README.md:82`'s own advanced-usage example is a 64-character hex string, which fails the 128-hex check, fails base64 (decodes to 48 bytes), and lands on the UTF-8 branch, so the documented example key is silently the *ASCII bytes of the hex digits* rather than the 32 bytes those digits encode. I verified all of this by executing the parse logic. It is not an exploit on its own, since a random 64-hex-char string still carries 256 bits, but it means the same string means different key bytes depending only on its length.
- **Fix:** Two parts. First, restrict the accepted key inputs to unambiguous ones: `Uint8Array` of exactly 64 bytes, or base64/base64url that decodes to exactly 64 bytes, and drop the raw-UTF-8 branch entirely. The reverted `6ec7dc4` already did exactly this (`normalizeKey`, base64 or `Uint8Array` only, throw otherwise). Second, if any consumer ever needs a password-derived key, do not let them pass the password here. Provide a separate, clearly named helper that goes through `crypto.subtle.deriveBits` with PBKDF2-SHA256 at 600k iterations (OWASP 2023 floor) or Argon2id, with a caller-supplied per-user salt, and returns 64 bytes. Do not add such a helper unless a consumer asks, since the current consumer gets its key from auth.
- **Effort:** S for the input restriction, M if a password path is genuinely needed
- **Blast radius:** Rejects previously-accepted key strings, so breaking. That is the point.

### [SEV-5] Rotating the key does not invalidate the plaintext memory cache

- **ID:** `slsaes-crypto-05`
- **Severity:** High
- **Category:** Security
- **Confidence:** High
- **Location:** `src/SecureLocalStorage.ts:202-215` (`updateConfig`), `src/SecureLocalStorage.ts:84-91` (the cache read in `getItem`), `src/SecureLocalStorage.ts:30` (the cache itself)
- **What:** `updateConfig` compares `oldConfig.hashKey !== this.config.hashKey` and, if the key changed, calls `this.encryption.updateSecretKey(...)`. It never touches `this.memoryCache`. `getItem` checks the cache first (line 85) and returns from it before ever consulting the storage engine or the cipher. So after a key change, every key already in the cache keeps returning the plaintext that was decrypted under the *previous* key.
- **Why it matters:** In an SPA where user A logs out and user B logs in on the same page load, `updateConfig({ hashKey: B })` installs B's key but leaves A's decrypted values in `memoryCache`. `getItem('profile')` returns A's profile to B. nofilter.io partially dodges this by calling `storage.clear()` before the first `setKey`, but it is guarded by a module-level `loaded` flag (`nofilter.io/src/stores/secureStore.ts:16-22`) that makes it run exactly once per page load, so the second and later key changes are unprotected. This is a library defect, not a consumer defect: an API that offers key rotation must make rotation mean something.
- **Fix:** Mechanical. In `updateConfig`, inside the `hashKey` changed branch, add `this.memoryCache.clear();`. Also consider dropping the plaintext cache entirely or making it opt-in, since holding every decrypted value in a long-lived `Map` on the module singleton is itself a weakening of the stated threat model.
- **Effort:** S
- **Blast radius:** One file, one line. Not breaking, though callers relying on the cache surviving a rotation would see extra decrypts.

### [SEV-6] Every decrypt failure is swallowed and returned as `null`, so tampering is indistinguishable from absence

- **ID:** `slsaes-crypto-06`
- **Severity:** High
- **Category:** Security
- **Confidence:** High
- **Location:** `src/encryption.ts:73-88` (the catch-all), `src/SecureLocalStorage.ts:93-112` (the second catch-all), `src/encryption.ts:97-99` returns `null` for a value that legitimately was `null`
- **What:** `decrypt` wraps everything in one `try`, and the `catch` at lines 84-87 does `console.warn(...)` and `return null`. That single handler covers malformed JSON, an unrecognized envelope, invalid base64, an authentication tag failure, and a JSON parse failure on the decrypted plaintext. `getItem` then has its own `try/catch` returning `null` (line 111). The caller sees `null` for: key absent, value genuinely `null`, wrong key, corrupted storage, and active tampering.
- **Why it matters:** The whole value of an AEAD is that it tells you when the ciphertext was touched. Collapsing that signal to `null` throws it away. A consumer cannot log a tamper event, cannot force a re-auth, and cannot distinguish "this user's key is wrong" from "this user has no data". It also creates a fail-open pattern in consumers: `const isAdmin = storage.getItem('isAdmin') ?? someDefault` behaves identically whether the ciphertext was authentic or attacked. nofilter.io's `secureStore.ts:14-15` TODO asks for exactly this signal. The `console.warn` at line 85 fires unconditionally, ignoring the `debug` flag, so the only feedback is console noise in production.
- **Fix:** Throw typed errors and let the caller decide. `git show 6ec7dc4:src/encryption.ts` already defines `DecryptionError`, `InvalidEncryptionKeyError` and `MissingEncryptionKeyError` for this. At the `SecureLocalStorage` layer keep `getItem` returning `null` for a genuinely absent key, but let `DecryptionError` propagate, or add `getItemResult(key): { ok: true, value } | { ok: false, reason: 'absent' | 'tampered' | 'wrong-key' }`. Keep the error *message* uniform across tamper and wrong-key so nothing oracle-ish leaks, but keep the *type* distinguishable from absence.
- **Effort:** M
- **Blast radius:** Breaking for callers that rely on `getItem` never throwing.

### [SEV-7] README security claims are contradicted by the code, including the key size

- **ID:** `slsaes-crypto-07`
- **Severity:** High
- **Category:** Docs
- **Confidence:** High
- **Location:** `README.md:16`, `README.md:30`, `README.md:152`, `README.md:157-176`, `README.md:261-273`; contradicted by `src/encryption.ts:5-6`, the absence of any test file, and `src/fingerprinting.ts` being unreferenced
- **What:** The brief asked whether the README overclaims. It does, in five separate places:
  1. `README.md:263` states **"Key size: 32 bytes (256 bits)"**. The code requires exactly 64 (`KEY_BYTES = 64`, `HEX_KEY_PATTERN = /^[0-9a-f]{128}$/i`). A reader who follows the README and supplies 32 bytes gets silently downgraded to the hardcoded key per `slsaes-crypto-01`. `README.md:30` repeats the error ("a raw 32-byte, base64, or hex key") and also calls the built-in key "32-byte" when it is 64.
  2. `README.md:16` claims **"Production Ready: Thoroughly tested"**. There are zero test files in the repo and no `test` script in `package.json`.
  3. `README.md:157-176` documents twelve fingerprint properties and warns that **"Disabling properties reduces the uniqueness of the browser fingerprint, potentially making encryption less secure"**. The fingerprint has no effect on encryption whatsoever. `BrowserFingerprinting` is never instantiated anywhere (`grep -rn 'BrowserFingerprinting' src/` shows only its own definition and the re-export at `index.ts:3`), and `disabledKeys` is parsed from env (`environment.ts:50-63`), merged into config (`SecureLocalStorage.ts:25`), and never read. This is a security claim for a mechanism that does not run.
  4. `README.md:152` documents the `hashKey` default as `'secure-local-storage-default-key'`. That value is accurate as a config default but misleading as a *key* default, because it is rejected by the parser and replaced by an entirely different hardcoded key the README never mentions.
  5. `README.md:265` presents determinism only as an upside ("secure even if the same plaintext is encrypted twice"). It never states the necessary caveat, which is that deterministic encryption leaks plaintext equality. See `slsaes-crypto-15`.

  Also `README.md:22-26` frames the threat model as protecting against "anyone with device access", which is precisely the attacker the hardcoded key does not stop.
- **Why it matters:** Overclaiming in a security library is not cosmetic. `AGENTS.md` states "Docs describe what is true now" as an invariant, and each of these claims is the kind a consumer makes an architecture decision on. Claim 1 in particular causes a silent security downgrade rather than a build error.
- **Fix:** Rewrite the security sections against the code. State the threat model explicitly and narrowly: this defends against a passive reader of localStorage at rest (someone with the disk, a backup, or a browser profile copy) **and only if the key lives outside localStorage/sessionStorage**. It does **not** defend against XSS, against a malicious extension with page access, or against anyone who can read the running page's memory. Add an explicit "where to keep the key" section (see `slsaes-crypto-08`) and an explicit "never enable `debug` in production" line. Delete the fingerprint section along with the dead code (`slsaes-crypto-13`). Note that `6ec7dc4` already cut the README by 426 lines in the right direction before it was reverted.
- **Effort:** M
- **Blast radius:** Docs only, but it is the artifact consumers actually read.

### [SEV-8] The only key-provisioning guidance in the README puts the key in the public client bundle

- **ID:** `slsaes-crypto-08`
- **Severity:** High
- **Category:** Security
- **Confidence:** High
- **Location:** `README.md:93-146` (env var config for React/Vite/Next.js/Node), `src/environment.ts:32-39` (`getHashKey`), `src/types.ts:20,25,30` (the `REACT_APP_`/`VITE_`/`NEXT_PUBLIC_` key names)
- **What:** This is the doc half of question (a). The README's only concrete instructions for supplying a key are `REACT_APP_SECURE_LOCAL_STORAGE_HASH_KEY`, `VITE_SECURE_LOCAL_STORAGE_HASH_KEY`, and `NEXT_PUBLIC_SECURE_LOCAL_STORAGE_HASH_KEY`. All three prefixes exist specifically to mark variables that the bundler **inlines into the client bundle at build time**. `README.md:129-146` goes further and shows a `vite.config.ts` `define` block that hardcodes the key into the output. The library reads them at `environment.ts:32-39`.
- **Why it matters:** This is strictly worse than the sessionStorage pattern the sibling review flagged. A build-time env key is a single shared secret, identical for every user, downloadable by anyone who fetches the JS bundle, and unrotatable without a redeploy. Every ciphertext ever written by the app is decryptable by any visitor. `README.md:30` does say "replace it with an auth-provided key in production", but it never explains how to hand a runtime key to a singleton constructed at import time, and the only mechanism the README actually demonstrates is the build-time one. A consumer following the documentation lands on the worst available option.
- **Fix:** Delete the entire env-var key path. Keep `SECURE_LOCAL_STORAGE_PREFIX` if it is useful, but a secret key must never come from a bundler-inlined variable, and removing `getHashKey` removes the temptation structurally. Replace that README section with a "Key handling" section that says, in order: the key must come from your auth flow at runtime; hand it to the library with `setEncryptionKey(bytes)` and hold it in a module-scoped variable or a closure; **do not** write it to `localStorage`, `sessionStorage`, a cookie, IndexedDB, or a bundler env var; on reload, re-fetch it from auth rather than persisting it; accept that this means the storage is unreadable until auth completes, which is the correct behavior and is what `hasKey()` is for.
- **Effort:** S for the code deletion, M for the doc rewrite
- **Blast radius:** Breaking for anyone using the env-var path. Given the fallback bug, most of them are not actually encrypting with the key they think they are.

### [SEV-9] Zero tests, and a commit that added 297 lines of them was reverted

- **ID:** `slsaes-crypto-09`
- **Severity:** High
- **Category:** Correctness
- **Confidence:** High
- **Location:** whole repo (no `tests/`, no `*.test.ts`, no `test` script in `package.json:41-48`); history at `6ec7dc4` (added) and `ff98649` (reverted)
- **What:** A published cryptographic library with no tests. `package.json` has no `test` script, though `.claude/settings.json` pre-allows `bun run test:*` for a script that does not exist, and `@types/bun` is a devDependency, so the harness was intended. Commit `6ec7dc4` added `tests/encryption.test.ts` (175 lines), `tests/SecureLocalStorage.test.ts` (100 lines) and `tests/encoding.test.ts` (22 lines), covering the key-length contract, roundtrips for every `StorageValue` type, unicode, determinism under a frozen clock, wrong-key rejection, tampered-ciphertext rejection, algorithm-mismatch rejection, version-mismatch rejection, malformed JSON, and key rotation. `ff98649` reverted all of it.
- **Why it matters:** Every finding above is a test that would have failed. Specifically, no test today would catch the hardcoded-key fallback, the AAD not covering the storage key, the config being logged, or the cache surviving rotation.
- **Fix:** Restore `git show 6ec7dc4:tests/` and add the gaps it did not cover. Concretely, the tests to have:
  - **RFC 5297 known-answer vectors, run directly against `aessiv` from `@noble/ciphers`.** Use Appendix A.1 ("Deterministic Authenticated Encryption Example": key `fffefdfcfbfaf9f8f7f6f5f4f3f2f1f0` + `f0f1f2f3f4f5f6f7f8f9fafbfcfdfeff`, AD `101112131415161718191a1b1c1d1e1f2021222324252627`, plaintext `112233445566778899aabbccddee`, expected output `85632d07c6e8f37f950acd320a2ecc9340c02b9690c4dc04daef7f6afe5c`) and Appendix A.2 ("Nonce-Based Authenticated Encryption Example", which exercises multiple AD components and is the case this library's variadic AAD actually uses). **Copy the hex from the RFC rather than from this document.** Note that both RFC vectors use a 32-byte key (AES-SIV-CMAC-256) while `KEY_BYTES = 64` forces AES-SIV-CMAC-512, so these vectors pin the *dependency*, not `EncryptionManager`. That is still worth doing: it is the only thing that will catch a `@noble/ciphers` regression or a wrong-import mistake. For the library's own 64-byte envelope, freeze a handful of self-generated vectors as a format-stability regression suite.
  - **Cross-key swap**, which currently has no coverage and currently *passes* the attack: encrypt under storage key `sls_role`, write the ciphertext to `sls_isAdmin`, assert `getItem('isAdmin')` rejects. This test must fail today.
  - **Truncated ciphertext**: lop the last 8 bytes off the base64 payload and assert rejection.
  - **Tag-boundary tamper**: flip a bit inside the first 16 bytes (the SIV) as well as in the body, since these are different code paths in the primitive.
  - **No default key**: `new EncryptionManager()` must throw, and a ciphertext produced by an unkeyed manager must not exist.
  - **`debug` output contains no key material**: capture `console.log` and assert the key string never appears in any argument. This is cheap and directly prevents `slsaes-crypto-02` from regressing.
  - **Rotation clears the cache**: set, rotate the key, assert the old plaintext is not returned.
- **Effort:** M (most of it is a `git checkout` from history)
- **Blast radius:** New files only.

### [SEV-10] The library version string is inside the AAD, so any version bump silently destroys all stored data

- **ID:** `slsaes-crypto-10`
- **Severity:** Medium
- **Category:** Correctness
- **Confidence:** High
- **Location:** `src/encryption.ts:26` (`private readonly version = '3.1.0'`), `src/encryption.ts:29-32` (version in AAD), `src/encryption.ts:169-177` (`isAesSivEnvelope` accepts any version string)
- **What:** `this.version` is both written into the envelope and fed to the cipher as associated data. Bumping it makes every previously written ciphertext fail authentication. `c06730b` did exactly that (3.0.0 to 3.1.0) *and* introduced AAD at the same time, so anyone who upgraded from published 1.0.8 to 1.1.0 had all their stored data become undecryptable. Because of `slsaes-crypto-06`, that surfaces as `getItem` returning `null` for everything with a `console.warn`, not as an error. `isAesSivEnvelope` checks only `typeof envelope.version === 'string'`, so a version mismatch is not even detected before the cipher fails.
- **Why it matters:** Silent total data loss on a minor version bump, with no migration path and no signal to the consumer. Note also that three unrelated version numbers coexist: `package.json` says 1.1.0, `EncryptionManager.version` says 3.1.0, and neither maps to the other.
- **Fix:** Separate the *format* version from the *package* version. Use a small monotonic integer constant (`const ENVELOPE_VERSION = 1`, which is what `6ec7dc4` did) that changes only when the wire format changes, and keep it out of the package's semver. When it does change, read the version from the envelope *before* decrypting, dispatch to a decrypt-with-old-format path, and re-encrypt under the new one. If migration is out of scope, at minimum detect the mismatch and surface a distinct, actionable error instead of `null`.
- **Effort:** M
- **Blast radius:** `EncryptionManager` internals plus a one-time migration for existing 1.0.x and 1.1.0 data.

### [SEV-11] The module-level singleton is constructed at import time and eagerly decrypts all storage with the default key

- **ID:** `slsaes-crypto-11`
- **Severity:** Medium
- **Category:** Design
- **Confidence:** High
- **Location:** `src/index.ts:8-15`, `src/SecureLocalStorage.ts:36` (`initializeFromStorage` in the constructor), `src/SecureLocalStorage.ts:235-256`, `src/SecureLocalStorage.ts:46-50` (`getInstance`)
- **What:** `index.ts:13` runs `SecureLocalStorage.getInstance()` at module evaluation with no config. That constructor builds an `EncryptionManager` with the hardcoded key (`slsaes-crypto-01`), then calls `initializeFromStorage()`, which enumerates every `sls_`-prefixed localStorage entry and synchronously decrypts each one into `memoryCache`. All of this happens the moment a consumer writes `import storage from '@pathscale/secure-local-storage-aes-siv'`, before they have any opportunity to supply a key.
- **Why it matters:** Three costs. Security: the singleton exists in a wrongly-keyed state for a window the consumer cannot close, and `getInstance(config)` (line 47) mutates the process-wide instance for every other importer, so two independently configured "instances" silently share one key and one cache. Performance: a synchronous AES-SIV pass over every stored item on the main thread during module evaluation, which is the most render-blocking moment in the page lifecycle. Correctness: `initializeFromStorage` goes through `getItem`, which populates the cache with the results of decrypting under the wrong key, and after a later `updateConfig` those entries are never re-read (`slsaes-crypto-05`).
- **Why the eager pass is not needed at all:** `getItem` already lazily decrypts and caches on miss (lines 93-108). `initializeFromStorage` is pure duplicated work.
- **Fix:** Delete `initializeFromStorage` and its call, and let the lazy path in `getItem` do the job. Make the default export lazy, either by exporting a factory or by having the singleton start unkeyed and throw `MissingEncryptionKeyError` until `setEncryptionKey` is called. `getInstance(config)` silently mutating a shared instance should also go: either make the constructor public and let callers own their instances, or make `getInstance` throw if called twice with different configs.
- **Effort:** M
- **Blast radius:** Changes import-time behavior for every consumer. Breaking in practice even if the type signatures hold.

### [SEV-12] Key format is length-ambiguous and resolves differently in browser and Node

- **ID:** `slsaes-crypto-12`
- **Severity:** Medium
- **Category:** Design
- **Confidence:** High (the parse-order behavior is verified; the `atob`/`Buffer` divergence is High confidence from the API contracts, worth a runtime check in a real browser)
- **Location:** `src/encryption.ts:112-132` (`tryParseRawKey`), `src/encryption.ts:192-201` (`decodeBase64`)
- **What:** The same string is interpreted as three different things depending on its length and content: 128 hex chars means hex-decode to 64 bytes; anything that base64-decodes to exactly 64 bytes means base64; anything exactly 64 UTF-8 bytes means raw. The branches are tried in that order and can shadow each other, which is how `README.md:82`'s 64-char hex string ends up on the raw branch (`slsaes-crypto-04`). Worse, `decodeBase64` uses `atob` when available and `Buffer` otherwise. `atob` rejects the base64url alphabet (`-` and `_`) by throwing, while `Buffer.from(x, 'base64')` accepts it. So a base64url-encoded 64-byte key is **accepted in Node and rejected in the browser**, where rejection means the silent fallback to the hardcoded key. I confirmed the Node side by execution.
- **Why it matters:** nofilter.io already had to write a `decodeKey` helper (`nofilter.io/src/stores/secureStore.ts:7-11`) that converts base64url to base64 and re-pads it, purely to work around this. That is consumer code compensating for library ambiguity, and if a consumer forgets it, the failure mode is not an error but silent encryption under the shipped default key.
- **Fix:** Accept `Uint8Array` as the primary form and exactly one string encoding as a convenience. Accept both base64 and base64url explicitly by normalizing the alphabet and padding inside `decodeBase64` before calling `atob`, since auth systems commonly emit base64url. Reject everything else with `InvalidEncryptionKeyError` naming the expected format and the length received.
- **Effort:** S
- **Blast radius:** `EncryptionManager` constructor and `updateSecretKey`. Breaking for hex-string and raw-UTF-8 callers.

### [SEV-13] The entire browser-fingerprinting subsystem is dead code shipped to every consumer

- **ID:** `slsaes-crypto-13`
- **Severity:** Medium
- **Category:** AI-smell
- **Confidence:** High
- **Location:** `src/fingerprinting.ts:1-181` (whole file), `src/index.ts:3` (re-export), `src/types.ts:9-10,41-55,85-100`, `src/environment.ts:50-63`, `src/SecureLocalStorage.ts:6,25`, `README.md:157-176`, `package.json:8` (the `browser-fingerprinting` keyword)
- **What:** `BrowserFingerprinting` is never instantiated. Its output is never fed into key derivation, the storage key, the AAD, or anything else. The `disabledKeys` option is parsed from four env var names, merged into config, and read by nothing. The class docstring on `SecureLocalStorage.ts:6` still describes the library as having "browser fingerprinting". Roughly 181 lines of implementation plus about 30 lines of types plus 20 lines of env parsing plus 20 lines of README exist to support a feature that does not run. It is 20% of the source by line count.
- **Why it matters:** Beyond the maintenance cost, `getCanvasFingerprint` (`fingerprinting.ts:152-175`) creates a canvas, draws to it, and calls `toDataURL`. Because `rslib.config.ts` builds with `bundle: false` and `index.ts` re-exports the class, this ships into consumer bundles as a reachable export. Canvas fingerprinting is a tracking technique with GDPR/ePrivacy consent implications and is flagged by privacy tooling and some app-store review processes. A library whose entire pitch is protecting user data should not carry a dormant tracking primitive that its own docs describe as a security feature. `getFonts` (lines 64-108) similarly runs 18 synchronous `measureText` passes.
- **Fix:** Delete `src/fingerprinting.ts`, the `index.ts:3` export, `FingerprintProperty` and `BrowserFingerprint` in `types.ts`, `disabledKeys` from `SecureStorageConfig`, `getDisabledKeys` in `environment.ts`, the `*_DISABLED_KEYS` env names, the README section, and the `browser-fingerprinting` npm keyword. If fingerprint-bound keys are genuinely wanted later, that is a design conversation, not a resurrection: fingerprints are low-entropy and unstable across browser updates, so binding a key to one guarantees periodic total data loss.
- **Effort:** S
- **Blast radius:** `BrowserFingerprinting` and the fingerprint types are public exports, so removing them is breaking. Nobody can be depending on the behavior, since there is none.

### [SEV-14] `prepublishOnly` runs a formatter that rewrites files, and skips the typecheck the repo calls its gate

- **ID:** `slsaes-crypto-14`
- **Severity:** Medium
- **Category:** Maintainability
- **Confidence:** High
- **Location:** `package.json:44` (`"lint": "biome check --write"`), `package.json:45` (`"prepublishOnly": "bun run clean && bun run lint && bun run build"`), `AGENTS.md` ("`bun run typecheck` must pass. It is the type gate for this repo")
- **What:** The publish pipeline is clean, then lint, then build. The lint step is `biome check --write`, which *fixes* what it can rather than failing on it, so it is a rewriter and not a gate. `bun run typecheck` (`tsc --noEmit`) is never invoked by `prepublishOnly`, despite `AGENTS.md` naming it the type gate and explicitly warning that "a build succeeding is not the same as types being sound". The net effect is that `bun publish` can silently reformat the working tree and then ship without a type check.
- **Why it matters:** For a published crypto package where `AGENTS.md` also notes "Publishing to npm is irreversible", the release path has no verification step at all. There is also no test step, because there are no tests. The brief asked me to check for the `biome`-instead-of-`@biomejs/biome` squat that disabled a sibling repo's lint gate: **that squat is not present here**, `bun.lock:40` resolves `@biomejs/biome@2.4.16` with a valid integrity hash and the correct platform-specific optional deps. The gate here is disabled by `--write`, not by a wrong package name.
- **Fix:** `"lint": "biome check"` for CI and a separate `"lint:fix": "biome check --write"` for humans, then `"prepublishOnly": "bun run clean && bun run lint && bun run typecheck && bun run test && bun run build"`. Add a CI workflow running the same, since `.gitignore` currently ignores `.github/` and there is no CI at all.
- **Effort:** S
- **Blast radius:** Build tooling only.

### [SEV-15] Deterministic encryption leaks plaintext equality, and the README frames determinism only as a benefit

- **ID:** `slsaes-crypto-15`
- **Severity:** Low
- **Category:** Docs
- **Confidence:** High
- **Location:** `README.md:265`, `src/encryption.ts:49-68`, `src/encryption.ts:53` (`timestamp: Date.now()`)
- **What:** The brief asked specifically whether the equality leak is documented. It is not. `README.md:265` says determinism means encryption is "secure even if the same plaintext is encrypted twice with the same key", which is true about *authenticity* and misleading about *confidentiality*. Identical `(key, AAD, plaintext)` triples produce byte-identical ciphertexts, so an observer of localStorage can tell that two entries hold the same value, and can tell when a value reverts to a previously-seen one, without any key.
- **Why it matters:** Real but bounded, hence Low rather than Medium. An attacker who can read localStorage can build a dictionary for low-cardinality fields: a boolean `sls_isAdmin` has exactly two possible ciphertexts, so one known-plaintext observation classifies every user. The effect is partly and accidentally masked by `timestamp: Date.now()` being folded into the plaintext (line 53), which makes two writes a millisecond apart differ. That is not a mitigation, it is an accident: it makes the leak intermittent and therefore harder to reason about, and it disappears entirely once you compare the same slot across page loads where the timestamp is stable.
- **Fix:** Documentation first: state plainly that ciphertexts are deterministic and that equal plaintexts are visibly equal, so this is not suitable for low-cardinality secrets. If confidentiality of equality matters for a given field, the correct move is to bind the storage key into the AAD (`slsaes-crypto-03`), which at least prevents cross-slot comparison, and to stop relying on the incidental timestamp. Do not "fix" this by adding a random nonce, which would discard the misuse-resistance that is the entire reason to pick SIV.
- **Effort:** S
- **Blast radius:** Docs.

### [SEV-16] All crypto is synchronous on the main thread, with a per-call cipher construction

- **ID:** `slsaes-crypto-16`
- **Severity:** Low
- **Category:** Performance
- **Confidence:** Medium (High on the code shape, Medium on whether the magnitude matters for realistic payload sizes)
- **Location:** `src/encryption.ts:59,78,97` (`aessiv(...)` per call), `src/encryption.ts:29-32` (AAD getter allocates on every access), `src/SecureLocalStorage.ts:235-256`
- **What:** `@noble/ciphers` is a pure-JS implementation, so every `encrypt`/`decrypt` runs AES on the main thread with no Web Crypto offload. A fresh `aessiv` instance is built on every single call, which redoes the AES key schedule each time, and the `AAD` getter allocates two `Uint8Array`s per access. `initializeFromStorage` (`slsaes-crypto-11`) does this for every stored item during module evaluation.
- **Why it matters:** AES-SIV is two passes (CMAC then CTR), and pure-JS AES runs on the order of tens of MB/s. For the typical localStorage payload of a few KB this is sub-millisecond and genuinely does not matter, which is why this is Low. It becomes real if a consumer stores something large (a cached API response, a base64 image) or has many keys, because `initializeFromStorage` serializes all of them into the critical path before first paint. There is no size limit anywhere in the API.
- **Fix:** Deleting `initializeFromStorage` (`slsaes-crypto-11`) removes the only place where this compounds. Cache the constructed cipher and the encoded AAD on the `EncryptionManager` instance and invalidate on `updateSecretKey`, which is a few lines. Do not move to Web Crypto: `crypto.subtle` has no AES-SIV, so that would mean changing the algorithm. If large payloads become a real use case, that is a Web Worker conversation and an async API, which is a much larger change.
- **Effort:** S for the caching, M if the API needs to go async
- **Blast radius:** `EncryptionManager` internals only, not breaking.

## Answers to the two questions the brief singled out

Restating these together, since they are the deliverable.

**(a) Does this library's API design or documentation actively invite writing the key into `sessionStorage`?** Yes, on four counts, and the consumer's own source proves it was not a careless choice on their side.

1. **The key does not look like a key.** It is `hashKey: string` in `SecureStorageConfig` (`types.ts:5-6`, comment "Custom hash key for encryption"), sitting in the same flat object as `prefix` and `debug`. The name says *hash*, which is a derived, publishable digest, the opposite of what it is. Nothing in the type, the name, or the doc comment marks it as raw secret key material. A `Uint8Array` parameter named `secretKey` on a dedicated `setEncryptionKey` method would have communicated the opposite.
2. **The lifecycle forces the consumer to store it somewhere.** The singleton is constructed at import time (`index.ts:13`) with no key, and the only way to install one afterward is `updateConfig({ hashKey })`. So on every page load the consumer must re-supply the key from somewhere. The library offers no key store, no `hasKey()`, no "unkeyed until auth completes" state, and no guidance. `sessionStorage` is the shortest path from "I received a key at login" to "the key is still available after a refresh". The library structurally creates that need and then does nothing to steer the answer.
3. **The documentation's only concrete answer is worse than sessionStorage.** `README.md:93-146` teaches `VITE_`/`NEXT_PUBLIC_`/`REACT_APP_` env vars, all of which are inlined into the public bundle (`slsaes-crypto-08`). In 388 README lines there is no threat-model section, no "where to keep the key" section, and not one sentence saying the key must not be persisted alongside the data. `README.md:30`'s "replace it with an auth-provided key in production" is the closest thing, and it gives no mechanism.
4. **Fail-open removes the feedback loop.** Because a malformed key silently becomes the hardcoded key (`slsaes-crypto-01`), a consumer gets identical behavior whether they wired the key correctly or not. There is no error, no `hasKey()`, no way to assert. nofilter.io wrote the ask down verbatim at `src/stores/secureStore.ts:13-15`: "TODO: change after @pathscale/secure-local-storage-aes-siv: 1. no default/fallback key 2. if key is missing, return something that lets us know that key is not set."

The reverted commit `6ec7dc4` fixed points 1, 2 and 4: it took `string | Uint8Array`, renamed the option to `encryptionKey`, added `setEncryptionKey`, added `hasKey()`, removed the default key, and threw `MissingEncryptionKeyError` when unkeyed. Reverting it (`ff98649`) is the specific decision that left the consumer with no correct option.

To be fair to the boundary: even a perfect API cannot stop a determined consumer from persisting the key, and against a live XSS attacker on the page nothing in a browser saves you, because the attacker can read the key out of memory or simply call `getItem` themselves. The honest claim is narrower: this scheme protects data **at rest** against someone who obtains the storage without executing script in the origin (a disk image, a profile copy, a backup, a shared machine). Storing the key in `sessionStorage` destroys exactly that property, because the disk image contains both halves. The README should say this in those words.

**(b) What does the `debug` option actually log, and could it print key material or plaintext?** It prints both. Six statements, all in `SecureLocalStorage.ts`:

| Line | Statement | Leaks |
| --- | --- | --- |
| 39 | `console.log('SecureLocalStorage initialized with config:', this.config)` | **the raw key** (`config.hashKey`), prefix, debug |
| 213 | `console.log('Configuration updated:', this.config)` | **the raw key**, and specifically the *new* one, since the merge at line 204 precedes the log |
| 68 | `console.log(\`Set item: ${key}\`, value)` | every plaintext written |
| 88 | `console.log(\`Get item from cache: ${key}\`, value)` | every plaintext read from cache |
| 105 | `console.log(\`Get item from storage: ${key}\`, decryptedValue)` | every plaintext read from storage |
| 251 | `console.log(\`Loaded ${this.memoryCache.size} items from storage\`)` | item count only |

Concretely for nofilter.io: `setKey` calls `storage.updateConfig({ hashKey, prefix: "nf_", debug: true })` (`secureStore.ts:21`). `updateConfig` merges (line 204), sees `hashKey` changed, rotates the cipher key (lines 207-210), then hits line 212's `if (this.config.debug)` with `debug` now `true` and logs the whole config at line 213. The user's per-session AES-SIV key is therefore printed to the console on every login and on every re-run of the key effect, in production. Because `setKey` is also called from `createRoot` on page load when a stored key exists (`secureStore.ts:26`), it fires on every visit. Combined with the sibling review's pattern 3 (third-party log sinks shipping debug output from production), this is a live key-exfiltration path that does not require the attacker to reach `sessionStorage` at all.

Note also that `environment.ts:21` hardcodes `debug: false`, so `debug` can never be enabled by environment. Every instance of it in the wild is an explicit consumer call, and the README documents the option at line 155 as "Enable debug logging" and demonstrates `debug: true` at line 84 with no warning whatsoever.

Fixes for both are in `slsaes-crypto-02`, `slsaes-crypto-01`, and `slsaes-crypto-08`.

## Supply chain and release: verified clean, with one gate problem

Reporting this positively since the brief asked for explicit confirmation either way.

- **Dependency names all resolve to the intended packages.** Runtime dependency is `@noble/ciphers@^2.2.0`, resolved in `bun.lock:66` to `@noble/ciphers@2.2.0` with an integrity hash. That is Paul Miller's noble-ciphers, which is the correct, audited, actively maintained package and a reasonable choice for AES-SIV in a browser (Web Crypto has no SIV mode). Version 2.2.0 is current. One runtime dependency total is a good posture for a crypto library.
- **The `biome` squat is NOT present.** `package.json:51` declares `@biomejs/biome@^2.4.16` (the correct scoped name), resolved at `bun.lock:40` with integrity and the eight expected platform binaries. The sibling repo's failure mode, where an abandoned unscoped `biome` silently disabled the lint gate, does not occur here. This repo's lint gate is disabled a different way, by `--write` (`slsaes-crypto-14`).
- **No postinstall or lifecycle scripts** in `package.json`, and none surfaced in `bun.lock`. **No git-ref dependencies.** No `resolutions`/`overrides`.
- **Published tarball contents are correct.** `files: ["dist", "README.md", "LICENSE"]` (`package.json:36-40`) is a whitelist, so `src/`, `tests/` (if restored), `docs/` (including this review), `AGENTS.md`, `CLAUDE.md`, `.claude/`, and `bun.lock` are all excluded. The `.npmignore` file is dead weight in the presence of `files` and lists tooling that does not exist here (`jest.config.js`, `rollup.config.js`, `.eslintrc.js`). No sources or tests leak.
- **`exports` is correct and minimal**: ESM-only with `types` before `import`, matching `"type": "module"`. There is no CJS build, which is a deliberate and defensible choice for a browser library.
- **I could not verify that `dist` matches `src`.** `node_modules` is not installed and the brief forbids mutating the tree, so I did not run `bun install` or `bun run build`. `rslib.config.ts` uses `bundle: false` with `outBase: './src'` and `autoExternal`, so `dist` should be a near one-to-one transpile of `src` with `@noble/ciphers` left external. That shape is very unlikely to diverge, but the published 1.1.0 tarball should be diffed against `6e0d567` before trusting it, particularly to confirm `DEFAULT_SECRET_KEY` is present in the shipped `dist/encryption.js` (it will be).
- **No CI exists.** `.gitignore:22` ignores `.github/`, so there is no workflow directory and nothing runs on push. For a published crypto package this is the missing structural control behind `slsaes-crypto-09` and `slsaes-crypto-14`.

## The API that would make misuse hard

Answering the brief's API-design question directly. The current shape is a mutable global singleton whose secret is one field in a config bag. The shape that resists misuse:

```ts
// 1. The key is bytes, not a string, and it is not "config".
export class SecureStorage {
  // No singleton. No import-time construction. No default key.
  constructor(opts: { prefix?: string; engine?: StorageEngine });

  // 2. Keying is an explicit, named, separate operation.
  setKey(key: Uint8Array): void;   // throws InvalidEncryptionKeyError unless 64 bytes
  clearKey(): void;                // zeroizes and returns to the unkeyed state
  get isKeyed(): boolean;          // the signal nofilter.io asked for

  // 3. Unkeyed is a real state that fails closed, loudly.
  set(key: string, value: StorageValue): void;      // throws MissingEncryptionKeyError
  get(key: string): StorageValue | undefined;       // undefined means absent, nothing else
  tryGet(key: string):
    | { ok: true; value: StorageValue }
    | { ok: false; reason: 'absent' | 'tampered' | 'wrong-key' };  // 4. tampering is observable

  // 5. debug takes a sink and is documented as dev-only; it never receives keys or values.
  onEvent(fn: (e: { op: 'set'|'get'|'remove'; key: string; ok: boolean }) => void): void;
}
```

The five properties that do the work: the key is a `Uint8Array` so it cannot be casually round-tripped through `JSON.stringify` into storage; there is no default key so "unconfigured" is a loud failure rather than a quiet downgrade; `isKeyed` gives the consumer something to branch on; `tryGet` makes tampering a first-class result rather than a `null`; and the observability hook is structurally incapable of emitting secrets because it only ever receives key names and a boolean. Add to that binding the prefixed storage key into the AAD (`slsaes-crypto-03`) so a value is cryptographically pinned to its slot. Most of this exists in `6ec7dc4` already.

## Cross-cutting recommendations

1. **Un-revert `6ec7dc4`, then re-apply `c06730b` on top of it.** The reverted commit is the correct design (no default key, typed errors, `hasKey()`, `Uint8Array` keys, memory-only key injection, 297 lines of tests, a 426-line-shorter README). The commit that followed the revert re-applied only the 64-byte restriction and the constant AAD. Doing them in the right order recovers `slsaes-crypto-01`, `-04`, `-06`, `-09` and half of `-07` in one move. What breaks: every consumer must supply a key or get an exception, which is the intended outcome, and `nofilter.io` is the only known consumer and is already waiting for it. Plan: `git revert ff98649`, resolve against HEAD keeping the 64-byte contract, add the storage-key AAD from `slsaes-crypto-03`, ship as 2.0.0.
2. **Deprecate the published 1.x line on npm and say why.** Data written by any 1.x consumer that did not supply an exactly-64-byte key is encrypted with a key that is in the tarball. That is not fixable forward; those ciphertexts are compromised for as long as they exist. Consumers need to be told to treat existing stored values as public, clear them, and re-encrypt under a real key. `npm deprecate` with a one-line reason is the mechanism. This is a disclosure decision, not an engineering one, so it needs a human.
3. **Ship the two one-line security fixes immediately, ahead of the 2.0.0 work.** Stop logging `this.config` (`SecureLocalStorage.ts:39,213`) and clear `memoryCache` on key rotation (`SecureLocalStorage.ts:207-210`). Both are non-breaking, both are minutes of work, and both close live exposure in a deployed consumer. Do not let them wait behind the larger redesign.
4. **Delete the fingerprinting subsystem and rewrite the README against the code.** About 250 lines of source and types plus 20 lines of README describe a feature that does not execute, including a false claim that disabling it weakens encryption. In the same pass, fix the 32-vs-64 byte key size, drop "thoroughly tested" until tests exist, delete the env-var key path, and add the threat-model and key-handling sections. `AGENTS.md` already makes this mandatory ("Docs describe what is true now"); it is simply not being followed.
5. **Add CI and make the release gate real.** `.gitignore` currently ignores `.github/`, so nothing runs on push. Add a workflow running `bun install --frozen-lockfile && bun run typecheck && bun run lint && bun run test && bun run build`, change `lint` to not use `--write`, and add all four to `prepublishOnly`. The brief's cross-repo pattern 6 (CI installing without a frozen lockfile) cannot be assessed here because there is no CI at all; when one is added, use `--frozen-lockfile` from the start.
6. **Decide and write down what this library is for.** Right now it claims to defend against device access, ships a public key, hands the key to the bundler, and prints it to the console. Pick one threat model, state it in the README's first paragraph, and delete every feature and claim that does not serve it. My recommendation: "encrypts localStorage at rest against an attacker who obtains the storage without executing script in your origin, given a 64-byte key that never touches persistent storage". That is a genuinely useful property and it is achievable with the fixes above.

## What I did not cover

- **I did not build, install, or run anything.** `node_modules` is absent and the brief forbids mutating the tree, so `bun install`, `bun run build`, and `bun run typecheck` were all skipped. Every claim about runtime behavior is from reading source, except the key-parsing behavior, which I verified by re-implementing `tryParseRawKey` verbatim in a standalone script and executing it. The cross-key-swap attack (`slsaes-crypto-03`) is a code-reading conclusion that I am confident in but did not execute; it should be confirmed with the test named in `slsaes-crypto-09` before anyone acts on it as fact.
- **I did not read `@noble/ciphers` source.** It is not installed. My statements that the tag is verified before the plaintext is returned, that comparison is constant time, and that `decrypt` throws rather than returning falsy on a bad tag come from the library's documented contract, not from inspection. The dead `if (!plaintext) throw` at `encryption.ts:80` is consistent with `decrypt` throwing. Someone should confirm this against the installed version, and the RFC 5297 vectors in `slsaes-crypto-09` are the right way to do it.
- **I did not verify the published tarball.** Everything is against the working tree at `6e0d567`. The npm 1.1.0 artifact was not fetched or diffed.
- **I did not audit `nofilter.io` beyond the two files needed to answer the brief's questions** (`src/stores/secureStore.ts` in full, and a grep for consumers). The sibling reviewer owns that repo. I did not search for other consumers of this package outside `/Users/revenge/code`.
- **`docs/frontend-conventions.md` I did not read.** `AGENTS.md` requires reading it before touching implementation files, but this is a read-only review of a non-SolidJS library and the file is about SolidJS/`@pathscale/ui` conventions. Flagging it as a possible mismatch: a crypto library's `AGENTS.md` pointing at a frontend-component convention doc looks like the working agreement was copied from a sibling repo without adjustment.
- **I did not assess browser-compat edges**: Safari private mode localStorage quota behavior, the `btoa`/`atob` availability assumptions in `encodeBase64`/`decodeBase64`, or SSR behavior under Next.js where `environment.ts:26` returns the full server `process.env`.

## Quick-start for the follow-up agent

Read in this order:

1. `src/encryption.ts` (202 lines). Lines 8-13 and 107-132 are the headline defect; lines 29-32 are the AAD defect. Everything else in this review is downstream of these two blocks.
2. `src/SecureLocalStorage.ts:38-40` and `:202-215`. The two `console.log(this.config)` calls and the missing cache invalidation. Smallest fixes, largest immediate payoff.
3. `git show 6ec7dc4` in full. This is the fix, already written, already tested, already reverted. Read it before designing anything new.
4. `nofilter.io/src/stores/secureStore.ts` (44 lines). The only known consumer, and its TODO at lines 13-15 is the acceptance criteria for the redesign.
5. `README.md:255-275` (the Security Features section). The concentrated overclaims, useful for calibrating how much of the doc needs rewriting.
6. `src/index.ts` (15 lines). Explains why the singleton is keyed with the default key before any consumer can intervene.

Commands to reproduce and verify:

```bash
cd /Users/revenge/code/secure-local-storage-aes-siv
bun install                 # node_modules is currently absent
bun run typecheck           # tsc --noEmit; the repo's stated gate, not wired into publish
bun run build               # rslib, bundle:false, mirrors src into dist
# no test command exists yet; restore it with:
git show 6ec7dc4:tests/encryption.test.ts        # 175 lines, the good ones
git show 6ec7dc4:tests/SecureLocalStorage.test.ts
git show 6ec7dc4:src/encoding.ts                 # the tests depend on this module, which HEAD lacks
# then add "test": "bun test" to package.json
```

To reproduce the key-fallback finding without installing anything, re-implement `tryParseRawKey` from `encryption.ts:112-132` in a scratch script and feed it `'your-secret-key'`, `'secure-local-storage-default-key'`, and a 32-byte base64 key. All three return `null`, which in `loadSecretKey` means the hardcoded key.

Surprises about the layout and conventions:

- **`AGENTS.md` is the working agreement; `CLAUDE.md` only imports it.** Do not add rules to `CLAUDE.md`.
- **`.claude/settings.json` pre-allows `bun run test:*`** for a script that does not exist, and `ask`-gates `bun publish` and `npm publish` behind a `PreToolUse` hook. Publishing needs a human, correctly.
- **`.gitignore:22` ignores `.github/`**, which is why there is no CI. This is easy to miss and will silently swallow a workflow file you add.
- **Three unrelated version numbers**: `package.json` 1.1.0, `EncryptionManager.version` 3.1.0 (which is inside the AAD and therefore part of the wire format), and the envelope's `version` field. Do not assume any of them track each other.
- **`git log` is misleading about intent.** The most important commit in the history is a revert (`ff98649`), and the commit it reverted (`6ec7dc4`) is better than HEAD. Reading only the current tree gives a worse impression of the team's understanding than is warranted.

<details>
<summary>Nits (one line each)</summary>

- `src/encryption.ts:80`: `if (!plaintext) throw new Error(...)` is unreachable, since `@noble/ciphers` throws on tag failure rather than returning falsy.
- `src/encryption.ts:93-105`: `isValidEncryptedData` is public, does a full decrypt, and is called by nothing in the repo.
- `src/encryption.ts:42`: `this.secretKey.fill(0)` in `updateSecretKey` is zeroization theatre, because the key also exists as an immortal JS string in `this.config.hashKey` and as whatever copy the cipher retained.
- `src/encryption.ts:85`: `console.warn` on every decrypt failure regardless of the `debug` flag, so production consoles fill with noise after any key change.
- `src/encryption.ts:26` vs `package.json:3`: version 3.1.0 vs 1.1.0, with no relationship documented.
- `src/types.ts:80-81`: `EncryptedStorageItem.timestamp` and `.version` are written on every encrypt and read by nothing.
- `src/SecureLocalStorage.ts:6`: class docstring still says "with browser fingerprinting" for a class that does no fingerprinting.
- `src/SecureLocalStorage.ts:46-50`: `getInstance(config)` silently reconfigures the process-wide singleton, so the second caller wins and the first is never told.
- `src/SecureLocalStorage.ts:56-58,80-82,119-121,141-143,175-177`: five identical `if (!this.isInitialized) throw` guards for a field set unconditionally at the end of the constructor, so it can never be false when a public method runs.
- `src/SecureLocalStorage.ts:231-233`: `generateSecretKey` generates nothing; it returns `this.config.hashKey`.
- `src/SecureLocalStorage.ts:281-284`: `MemoryStorage.key(i)` rebuilds the whole key array on every call, making enumeration O(n^2).
- `src/environment.ts:21`: `debug: false` is hardcoded in the env config while every other field is read from the environment.
- `src/environment.ts:26`: `process.env` is checked before `import.meta.env`, so under SSR the server environment wins over the client one.
- `rslib.config.ts:7`: `define: { 'import.meta.env': 'import.meta.env' }` is an identity mapping; if it is load-bearing against bundler inlining it deserves a comment, since `git log` shows it was added as a fix.
- `README.md:10,270-271`: "Type Preservation" is claimed unconditionally, but `serializeData` uses `JSON.stringify`, so `Date`, `Map`, `Set`, `undefined`, and `BigInt` do not survive a roundtrip.
- `README.md:361-367`: the "Development Setup" section says to test in a browser with the built files, which is the closest the repo comes to a test strategy.
- `.npmignore` is entirely redundant given `files` in `package.json`, and references `jest.config.js`, `rollup.config.js`, and `.eslintrc.js`, none of which this repo uses.
- `package.json:8`: the `browser-fingerprinting` npm keyword advertises the dead subsystem to search.
- Three `// TODO: NUKE` markers (`encryption.ts:7`, `encryption.ts:108`, `SecureLocalStorage.ts:226`) sit on the most severe defect in the package and shipped to npm at 1.1.0.

</details>
