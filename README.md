# QR Reader Scanner Galaxy configuration

Only for Galaxy package `com.qrreaderscanner.app.gx`, content ID `000009370526`.
The first APK wired to this endpoint is 1.0.3 / version code 4.

Revision 1 staged the six public AdMob unit IDs with advertising OFF.
Revision 2 enables all six placements at the owner's explicit request.
Version code 4 is required; its publication was not independently verified.
`iap_enabled` stays true. This repository contains no signing or service credentials.

For future configuration changes, verify the deployment, account-specific
unit IDs, public disclosures and activation scope. Increment `config_revision`
for each change. The App ID is `ca-app-pub-3289974964220873~4508962230`.
Google AdMob readiness, consent, premium status and runtime placement gates are
independent requirements. This file cannot verify ad fill or store approval.

For rollback, increment the revision and turn the global switch off. The APK
checks for changes roughly once per minute in the foreground, and stops using
cached ad permission after one hour without a successful refresh. Keep IAP
enabled unless a separate billing change is authorized.
