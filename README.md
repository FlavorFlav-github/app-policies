# App policies

Public privacy pages for apps published by **Yassine EL HAOUARI**.

Contact: **yassine.elhaouari@outlook.fr**.

## Rule Shift

- Bilingual privacy policy: https://flavorflav-github.github.io/app-policies/rule-shift/privacy.html
- French anchor: `rule-shift/privacy.html#fr`
- English anchor: `rule-shift/privacy.html#en`
- Android package: `com.rule.shift.app`
- iOS bundle identifier: `com.rule.shift.app`

## Pétri

- Bilingual privacy policy: https://flavorflav-github.github.io/app-policies/petri/privacy.html
- French anchor: `petri/privacy.html#fr`
- English anchor: `petri/privacy.html#en`
- Account deletion page (for the Google Play Data safety form): https://flavorflav-github.github.io/app-policies/petri/suppression.html
- Android package and iOS bundle: `com.petri.game.app`
- The policy describes the build with the shop: silent PlayFab account keyed by the Unity device identifier (on iOS also kept in the device Keychain, this device only, and left there after uninstall and account deletion) and created by the game’s Cloud Run function, online copy of the progress file, optional Google Play purchases (product identifier and purchase token sent to PlayFab), purchase events sent to Unity by Unity IAP, rewarded ads from Google AdMob on Android and iOS (Google Mobile Ads 11.8.0) with Google UMP consent and, on iOS, the App Tracking Transparency prompt, not started for Lab Pass owners, purchases on Android only, bonus crediting by the Cloud Run function (AdMob server-side verification carrying the PlayFab player ID), no analytics or crash reporting added by the publisher. Target audience: 13 and over. Before adding Play Integrity, targeting children under 13, or upgrading Unity, Unity IAP or Google Mobile Ads, update both language versions, the revision date, the Google Play Data safety answers and the App Store privacy answers. Account deletion is available in the game (Settings > My data) and by email with the player ID shown there.

## FORMA — Pochoirs

- Bilingual privacy policy: https://flavorflav-github.github.io/app-policies/forma/privacy.html
- French anchor: `forma/privacy.html#fr`
- English anchor: `forma/privacy.html#en`
- Android package and iOS bundle: `com.forma.game.app`
- The policy describes the build with ads: local progress, AdMob interstitials with Google UMP consent, no account, analytics or crash reporting. Update both language versions and the store declarations before changing any of these.

## Relais Lumineux

- Bilingual privacy policy: https://flavorflav-github.github.io/app-policies/relais-lumineux/privacy.html
- French anchor: `relais-lumineux/privacy.html#fr`
- English anchor: `relais-lumineux/privacy.html#en`
- Android package and iOS bundle: `com.lights.game.app`
- The policy describes the build with ads: local progress and daily challenge, non-personalised AdMob interstitials and rewarded hints with Google UMP consent, no account, analytics or crash reporting. Update both language versions and the store declarations before changing any of these.

This repository contains public HTML and CSS only. It must not contain application source code, environment files, private keys or service credentials. The app remains in its separate private repository.

## Publishing

GitHub Pages publishes the root of the `main` branch. `.nojekyll` keeps the site a plain static site. No dependency installation, JavaScript, cookies or analytics are used by these pages. GitHub operates the hosting infrastructure and may collect technical connection logs as described in the policy.

To add another app, create its directory and privacy page, link it from `index.html` and keep its disclosures separate. Do not change the existing Rule Shift URL when updating its policy.

## Maintenance before a store release

- Keep the FR/EN versions equivalent and update the revision date.
- The Rule Shift policy describes the monetized release: local game save, Sentry diagnostics, opt-in PostHog analytics, non-personalized AdMob interstitials behind Google UMP consent, no ATT prompt, no in-app purchases.
- Confirm actual Sentry and PostHog retention settings and record the precise periods when verified. The initial text describes retention criteria and links provider rules; it does not invent project-specific settings or promise automatic deletion on consent withdrawal.
- Check the declared audience and any applicable parental-consent requirements before targeting minors. This policy does not create an age-verification mechanism.
- Recheck actual SDK behavior and the Google Play Data safety / App Store privacy answers against the shipped binary.
- Verify the accessible policy link in the shipped app build and enter the policy URL in the store metadata. The Rule Shift settings link is implemented; an already-built binary needs rebuilding to include it.
- Update the policy and disclosures before enabling personalized ads, accounts, remote scores, online multiplayer or other new processing.

The policy is a description of the reviewed implementation and is not a certification of legal or store compliance. Deployment does not submit or approve the app on any store.

## Sources checked on 4 December 2026

- [Google Play user-data policy](https://support.google.com/googleplay/android-developer/answer/10144311)
- [Apple App Review Guidelines, privacy](https://developer.apple.com/app-store/review/guidelines/#privacy)
- [PostHog retention and storage](https://posthog.com/docs/privacy/data-storage)
- [Sentry retention](https://docs.sentry.io/security-legal-pii/security/data-retention-periods/)
- [GitHub Pages and hosting data](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

Validation: page structure, local links and anchors, FR/EN sections, contact and app identity, absence of scripts and external assets; mobile and desktop layout checked before publishing. See Git history for changes.
