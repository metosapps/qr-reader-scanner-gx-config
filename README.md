# QR Reader Scanner Galaxy configuration

Only for Galaxy package `com.qrreaderscanner.app.gx`, content ID `000009370526`.
The first APK wired to this endpoint is 1.0.3 / version code 4.

Revision 1 stages the six public AdMob unit IDs supplied for this app while
keeping advertising fully OFF. `iap_enabled` stays true. This repository
contains no signing or service credentials.

Before enabling any production ads, confirm code 4 or later is live, verify
that the listed units belong to manifest App ID `ca-app-pub-3289974964220873~4508962230`,
review the public privacy disclosures, and obtain explicit activation approval.
Then increment `config_revision`, set `ad_mode` to `production`, enable the
global and approved-format switches, and set `production_ads_approved` true.
Google AdMob readiness, consent, premium status and runtime placement gates are
independent requirements. This file cannot verify ad fill or store approval.

For rollback, increment the revision and turn the global switch off. The APK
checks for changes roughly once per minute in the foreground, and stops using
cached ad permission after one hour without a successful refresh. Keep IAP
enabled unless a separate billing change is authorized.
