# Play Console answers for VPN Pasa

What to enter in each Play Console form for `com.techpasa.vpnpasa`, version 2.0 (versionCode 2).
Checked against Google's help pages in December 2026 (links at the end). Keep the answers in step
with the app: if it starts sending anything to a server of ours, or adds ads, analytics or an
account, the Data safety, Ads and VPN answers change.

Facts the answers rest on (from the release manifest and code):

- Permissions: `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `ACCESS_COARSE_LOCATION`,
  `ACCESS_FINE_LOCATION` (foreground only, no background location), `POST_NOTIFICATIONS`,
  `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `RECEIVE_BOOT_COMPLETED`. No advertising ID.
- Three VpnServices, each a `specialUse` foreground service with subtype `vpn`: the OpenVPN engine
  (Full VPN), `DnsVpnService` (DNS only) and `KillSwitchService` (kill switch).
- No accounts, ads, analytics, crash reporting or in-app purchases. Nothing is sent to the developer.
- The VPN disclosure (`ui/VpnDisclosure.kt`) comes after the welcome screens and before anything can
  connect. "Agree and continue" saves consent; "Not now" closes the app and it asks again next launch.

---

## 0. Developer account: must be an organization

Play only accepts apps that use `VpnService` from an **organization** developer account (Play
Console Requirements: new accounts since 31 August 2024 must be organizations for financial,
health, government and VPN apps). The first submission, from the personal TKOX account, was
rejected for this on 5 December 2026 ("Violation of Play Console Requirements", area: Developer
Account). An appeal won't help.

**New name and package (24 December 2026):** the app is now VPN Pasa, `com.techpasa.vpnpasa`.
Play fixes the package name of an app entry for good, so the old entry (Quietroute,
`com.quietroute.vpn`, rejected and never published) can't be reused. It was deleted on
23 December 2026 (recoverable until 30 December). The new entry was created as a draft
the same day (app id 4973727460812817398) with the English listing text, icon, banner and phone
screenshots. The store settings, all 11 App content forms and the bundle (a draft internal testing
release, not rolled out) were saved on 24 December 2026; nothing has been sent for review. Still to do:
tablet screenshots, and the VPN service, foreground service and location forms, which Play had not
shown yet.
Google's automatic installer check is off (it adds Google code to a GPL app). Don't send it for review while the account is personal: it would be rejected
for the same reason.

Plan: **convert TKOX from a personal to an organization account**, so the account's other apps
stay where they are and nothing has to be transferred.
The change is one-way: an organization account can't go back to personal. Only the account
owner can make it.

1. **Register the company** as a **private limited company** with the Office of the Company
   Registrar (CAMIS), then its PAN, ward registration and bank account (step by step in
   [COMPANY_NEPAL.md](COMPANY_NEPAL.md)). Not a sole
   proprietorship: Apple doesn't accept one as an organization (see [APP_STORE.md](APP_STORE.md)),
   and one company serves both stores. Keep the certificates for verification.
2. **Get a D-U-N-S number** from Dun & Bradstreet (free; use the link in Google's Play Console
   help). It can take up to 30 days. Its legal name and address must match the registration
   documents exactly.
3. **Company website** on the company's own domain, and the privacy policy naming the company.
   Google verifies the website before it lets you change the account type.
4. **New payments profile of type Organization** for the company, same legal name and address.
   The existing personal profile can't be changed to an organization; create a new one, get it
   verified, and link it to the developer account.
5. **Change account type** in Play Console (owner only), once the website is verified: enter the
   organization details (type Company/business, the D-U-N-S number, contact phone and email,
   both verified) and wait for organization verification. Check afterwards that the
   other apps are still listed on the account.
6. **Submit as a new app.** Wait at least 72 hours after the change (Google's advice), create the
   app with the new package name, fill in the declarations, update trader status to the company's details, and send
   the release for review. Organization accounts don't need the 12-tester, 14-day closed test, so
   production can be applied for straight away; turn managed publishing on before sending the
   production release (see "Managed publishing" below).

If Play Console never offers "Change account type", fall back to a new organization account
(play.google.com/console/signup, "An organization", US$25) and transfer the app to it (Help
Center: "Transfer apps to a different developer account"; it needs the registration transaction
IDs of both accounts, and the package name, bundles and app signing key move with the app).

Sources: [Convert a personal developer account to an organization account](https://support.google.com/googleplay/android-developer/answer/16260648),
[Contact information requirements](https://support.google.com/googleplay/android-developer/answer/10840893).

## 1. Create the app

| Field | Answer |
|---|---|
| App name | `VPN Pasa: Fast VPN & Proxy` |
| Default language | English (United States) – en-US |
| App or game | App |
| Free or paid | Free (this can't be changed to paid later) |
| Declarations | Tick Developer Program Policies and US export laws |

## 2. Store listing

Copy from `fastlane/metadata/android/en-US/`: `title.txt`, `short_description.txt`,
`full_description.txt`, `images/icon.png` (512×512), `images/featureGraphic.png` (1024×500),
`images/phoneScreenshots/01…06`.

| Field | Answer |
|---|---|
| App category | Tools |
| Tags | Virtual private network (VPN), Privacy & security, Network connectivity, Wi-fi |
| AI asset declaration | Don't label assets |
| Email | coderohin@gmail.com (already public in the privacy policy) |
| Website | https://techpasa.com/apps/vpn-pasa/ |
| Privacy policy | https://techpasa.com/apps/vpn-pasa/privacy/ |

## 3. App content

### Privacy policy
`https://techpasa.com/apps/vpn-pasa/privacy/` (also linked in the app: Settings → Privacy policy, and on the VPN notice).

### App access
**All functionality in my app is available without any access restrictions.** (No sign-in.)

### Ads
**No, my app does not contain ads.**

### Content rating (IARC questionnaire)
- Email: coderohin@gmail.com
- Category: **All Other App Types** (utility / tools)
- Answer **No** to every question:
  violence, fear, sexuality, language, controlled substances, crude humour, gambling or simulated gambling;
  "users can interact or exchange content" (No: there is no chat or sharing);
  "shares the user's current physical location with other users" (No);
  "allows users to purchase digital goods" (No);
  web browser or search engine (No: it is a VPN client, not a browser).
- Expected result: Everyone / PEGI 3 / USK 0.

### Target audience and content
- Target age group: **18 and over** only. The app isn't made for children; choosing only 18+ keeps
  it out of the Families policy and the "Teacher approved" review.
- "Could your store listing unintentionally appeal to children?" **No.**

### Data safety

Saved on 24 December 2026: **web browsing history is collected and shared.** The developer has no
server and receives nothing, but Google's definition of "collect" is sending data off the device, to
the developer *or a third party*. In Full VPN, the volunteer who runs the VPN Gate server can see which
sites the user's apps connect to and may keep logs, so the form says so.

| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | **Yes** |
| Is all of the user data collected by your app encrypted in transit? | **No** (see below) |
| Account creation | My app does not allow users to create an account |
| Can users log in with accounts created outside the app? | **No** |
| Do you provide a way to request that data is deleted? | **No** (the developer holds none) |
| Data types | Only **Web browsing → Web browsing history** |
| Collected, shared or both | **Both** |
| Processed ephemerally? | **No** (server operators may keep logs) |
| Required or optional | **Required** (users can't turn it off) |
| Why it is collected, and why it is shared | **App functionality** only |

**Why encrypted in transit is No.** Full VPN and the built-in DNS choices are encrypted, but a DNS
server the user types in is asked over plain DNS in DNS-only mode (`OpenVpnEngine.kt`,
`encrypted = dns.id != "custom"`). Change the answer to Yes only after that is fixed.

Not declared, because it never leaves the phone: the Wi-Fi name (read with location access), the
installed-app list (split tunneling) and the settings.

The privacy policy (English and Nepali) says the same. Answer the VPN declaration's data question
(below) the same way as here.

### Government apps / Financial features / Health / News
- Government app: **No**
- Financial features: **My app doesn't provide any financial features**
- Health: **My app does not have any health features**
- News app: **No**

### Advertising ID
**No**: the app doesn't use an advertising ID (the release manifest has no `AD_ID` permission).

### VPN service declaration (VpnService)

| Question | Answer |
|---|---|
| Is providing a VPN the core functionality of your application? | **Yes** |
| Video: app opened and the VPN being used (≤ 90 s, YouTube unlisted link) | Video A below |
| What data does your VPN service collect or share? | **Web browsing history**, collected and shared for app functionality (same answer as Data safety): the VPN Gate server the user connects to can see which sites their apps connect to. The developer receives nothing |
| Video: the prominent disclosure, consent and non-consent (≤ 90 s) | Video B below |
| Does your application redirect or manipulate user traffic from other apps on a device for monetization purposes? | **No** |

Encryption (the policy requires traffic to be encrypted from the phone to the VPN endpoint): Full VPN
uses OpenVPN: a TLS handshake, then the data is encrypted with AES-GCM or ChaCha20 where the server supports it (many VPN Gate servers still use AES-128-CBC, which is also encryption). DNS only sends just DNS lookups, inside a VpnService, to the
chosen resolver; they are encrypted for the built-in DNS choices, but not for a DNS server the user types in.

### Foreground service types: `FOREGROUND_SERVICE_SPECIAL_USE`

| Field | Answer |
|---|---|
| Use case | Choose **VPN** if it is in the list; otherwise "Other" and write `VPN` |
| Description | `VPN Pasa is a VPN app. Its three VpnServices run as foreground services while the user is connected: the OpenVPN tunnel (Full VPN), a DNS-only VPN that sends just DNS lookups to the DNS provider the user picks, and the kill switch, which holds traffic back while the VPN reconnects so it doesn't leak outside the VPN. Each one starts only when the user connects (or turns on Always-on VPN in Android settings) and stops when they disconnect. The notification shows the connection and has a Disconnect button.` |
| Impact if deferred or interrupted | `The VPN connection would drop. The user's apps would then send their traffic unencrypted outside the VPN, revealing their IP address on public Wi-Fi, and with the kill switch on they would lose internet access until the VPN service is running again. The user started the connection and expects it to stay up until they disconnect.` |
| Video | Video A (it shows connecting, the notification, and disconnecting) |

### Location (`ACCESS_FINE_LOCATION`)
Play asks for this form once a bundle with `ACCESS_FINE_LOCATION` is on a track (foreground only,
no `ACCESS_BACKGROUND_LOCATION`). Submitted on 2026-12-05:

| Field | Answer |
|---|---|
| User-facing features | **Other** |
| Other features | `Trusted Wi-Fi: the user can add their current Wi-Fi network as trusted so the VPN stays off on it. Android only reveals the Wi-Fi name (SSID) to apps with location access. The permission is asked only when the user taps to add the current network; location itself is never read, stored or sent.` |
| Precise location reason | `Android's WifiManager returns the connected Wi-Fi name (SSID) only when the app holds ACCESS_FINE_LOCATION; with ACCESS_COARSE_LOCATION it returns <unknown ssid>, so the trusted Wi-Fi feature can't work. The app never requests or uses the device's location; it only needs the Wi-Fi name, on the device, while the user is in the app. No background location is requested.` |

## 4. Videos to record (on the phone, screen recording, then upload to YouTube as Unlisted)

**Video A, the VPN in use (about 60 s):**
1. Open VPN Pasa from the home screen.
2. Tap the power button in Full VPN; tap OK on Android's "Connection request"; it shows Protected.
3. Pull down the notification shade: show the VPN Pasa notification and the key icon.
4. Open a browser and load a page (for example an IP-check page showing the VPN server's country).
5. Back in the app, switch to DNS only and connect; show "Secure DNS on".
6. Disconnect with the power button; the notification goes away.

**Video B, the disclosure (about 45 s), starting from a fresh install (clear storage):**
1. Open the app, skip the welcome screens; the "Before you connect" notice appears.
2. Scroll through it slowly so every point can be read.
3. Tap **Not now**: the app closes. Open it again: the notice appears again (re-triggered).
4. Tap **Agree and continue**: the Connect screen opens. Tap connect: Android's VPN prompt appears.

## 5. Release

- Upload `androidApp/build/outputs/bundle/plainRelease/androidApp-plain-release.aab` (version 2.0, code 2,
  signed with the upload key) and let Google create the app signing key (Play App Signing).
- Release name: `2.0`
- Release notes (en-US): `First release: one-tap VPN, kill switch, split tunneling, DNS changer, DNS-only mode and a built-in speed test.`
- Countries: all. Google removes VPN apps itself where a country's law requires it.

**Closed testing first.** A personal developer account made after 13 November 2023 must run a closed
test with at least 12 testers who stay opted in for 14 days in a row before it can apply for
production. Create the Closed testing track, add the testers' Google accounts (an email list or a
Google Group), share the opt-in link, and upload the same bundle there. This only applies to
personal accounts, so it drops away once the app is on the organization account (section 0).

**Managed publishing: off during testing, on for production.** Play has one switch for the whole
app (Publishing overview → Managed publishing), not one per track. It is off now, so the closed
test goes live as soon as Google approves it and the 14 days start right away. Turn it on before
sending the production release for review: approved changes then wait under "Changes ready to
publish" until you click Publish, so you choose the day the app goes live. While it is on, test
releases wait for Publish too; switch it off for a while if you want test updates to go out by
themselves.

## When the ads build ships

Only after ics-openvpn's author has granted a licence for it (see NOTICE.md), and in the same update:

- **Ads:** Yes, my app contains ads.
- **Advertising ID:** Yes, for Advertising or marketing (AdMob). The ads build's manifest has `AD_ID`.
- **Data safety:** declare what the Google Mobile Ads SDK collects, from Google's own guide
  (https://developers.google.com/admob/android/privacy/play-data-disclosure): at least *Device or other
  IDs* (advertising ID), *App activity → App interactions*, *App info and performance* (diagnostics and
  crash logs) and *Approximate location* (from the IP address), collected and shared with Google for
  Advertising or marketing, Analytics and Fraud prevention, encrypted in transit; not optional.
  Check that guide against the SDK version you ship.
- **VPN declaration:** keep "No" to redirecting or manipulating other apps' traffic for money; ads
  are only shown in VPN Pasa's own screens.
- **Target audience:** stays 18 and over (AdMob's families rules don't apply).
- **Store text and privacy policy:** remove "no ads" from `full_description.txt`, `description.txt`,
  RESEARCH.md and the privacy policy, and add an ads section to the policy (AdMob, the advertising ID,
  consent in the EEA/UK, a link to Google's policy). The in-app VPN notice already changes by build.
- **AdMob account:** create the app in AdMob, put its IDs in `ads.properties`, set up the consent
  message (Privacy & messaging → GDPR), and add an `app-ads.txt` on techpasa.com (the developer website) and rohinmaharjan.com.np.

## Sources
- [VpnService policy and declaration](https://support.google.com/googleplay/android-developer/answer/12564964)
- [Foreground service types declaration](https://support.google.com/googleplay/android-developer/answer/13392821)
- [Data safety form](https://support.google.com/googleplay/android-developer/answer/10787469)
- [App content page](https://support.google.com/googleplay/android-developer/answer/9859455)
