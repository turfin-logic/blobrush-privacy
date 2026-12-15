# Blob Rush — Global Privacy Policy, Terms & Conditions & Compliance Review (Pre-Publish Draft)

**Status:** Isolated preview ready for review (`legal-preview/` — live root `blobrush-privacy/` unchanged).
**Package ID:** `com.turfin226.blobrush` (`v2.0.3`, `vc27`)
**Developer / Contact:** `YunoAI` · `reorcapital@gmail.com`

---

## 1. Confirmed Facts (Strictly Blob Rush Only — Zero CubeRun Contamination)
- **What Blob Rush Actually Includes:**
  - Google AdMob (`@capacitor-community/admob@8.4.2`, App ID `ca-app-pub-7135509336156881~3593639928`): **App Open**, **Interstitial**, **Rewarded Video** (Shop 8/day, Revive 1/run, 2x Run Coins, Streak Restore). **NO Banner Ads.**
  - Google UMP (`4.0.0`): Full `requestConsentInfo`, `showConsentForm`, `canRequestAds === false` guard, AND **`Settings -> Privacy Choices` (`showPrivacyOptionsForm` when `privacyOptionsRequirementStatus === 'REQUIRED'`)** already shipped in `v2.0.3` (`vc27`).
  - Google Play Billing (`9.1.0`, `BillingBridge.java`): 2 one-time non-consumable `INAPP` upgrades (`AD-LITE` `remove_ads` vs `VIP AD-FREE` `remove_all_ads`). Client-only verification accessing `purchaseState`, `purchaseToken`, `isAcknowledged()`, `products` (note: `getOrderId()` is NOT read).
  - Offline Play: 2 free offline grace runs (`blobRushOfflineRuns`); paid tiers (`RemoveAds.active()`) unlock unlimited offline play.
  - Local Storage: 17 `localStorage` keys + Android `SharedPreferences` `noAdsTier`. **`android:allowBackup="true"`** explicitly set in `AndroidManifest.xml` (disclosed accurately!).
  - Assets/External Requests: Google Fonts (`Fredoka`), procedural `<canvas>`, handcrafted inline SVGs, procedural WebAudio.
- **Confirmed ABSENT in Blob Rush:**
  - Zero Play Games Services / Leaderboards
  - Zero Google Tag Manager / GA4 / GameDistribution SDK
  - Zero Firebase Analytics / Crashlytics / Sentry
  - Zero developer backend servers (exempt from custom Play Account Deletion URL mandate).

---

## 2. Visual Theme & Architecture
- Styled specifically in Blob Rush's **Comic-Inked Brawl** theme (`#7EC841` meadow green backdrop, `#FFFDF7` rounded cards with `4px solid #1E293B` comic ink borders & chunky drop shadows, `BLOB` `#FFD43B` / `RUSH` `#00E5FF` stroke logo, Gold/Sky ribbons).
- **Zero-IP-Leak Region Detector (`legal-region.js`):** Local browser timezone/locale hint + Searchable Worldwide Dropdown + Reset (`<noscript>` full fallback), shared via `localStorage['brLegalRegion']` across Privacy & Terms — zero third-party Geo-IP calls.

---

## 3. Dashboard / Minor Follow-Ups Noted
- **App Code (Optional Future Polish):** `maxAdContentRating` & `tagForUnderAgeOfConsent` are not overridden in `ads.js` (governed via Play Console Target Audience & AdMob dashboard).
- **Play Console Data Safety:** Declare AdMob's 4 auto-collected/shared types (`Approximate Location`, `App Interactions`, `Crash/Diagnostics`, `Device/Advertising IDs`). Select *"My app does not allow users to create an account"* (no backend accounts exist).
- **AdMob Privacy & Messaging:** Confirm both **European regulations (GDPR)** and **US state regulations (24 states)** messages are published for Blob Rush.
- **Play Production Release Reminder:** `v2.0.3` (`vc27` — includes Shop `1/8` counter fix, `Privacy Choices`, `Terms` link, notch clearance) is ready on `origin/master` (`5d9a8a5`) whenever you want its `.aab` pushed to Play Production.
