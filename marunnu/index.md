---
layout: default
title: Marunnu Privacy Policy
---

# Privacy Policy — Marunnu (മരുന്ന്)

**Effective date:** December 2026  
**App package:** `com.appmavens.marunnu`  
**Contact:** Vishnuprasad KP, via <https://github.com/vishnuprasad0/app-policies/issues>  

---

## English

Marunnu is a medicine reminder built for elderly parents and their families. It works completely offline on your phone without an account or advertisements. If your build has caregiver alerts configured, you can optionally link a family caregiver so they are notified when a scheduled dose is missed.

### 1. What health and personal data Marunnu handles

- **Health & medication records (sensitive health data):** Medicine names, dosages (for example, "1 tablet" or "75 mg"), meal timing (before food / after food / any time), daily schedule times, start and end dates, optional notes, optional remaining pill counts, and whether each dose was **taken**, **skipped**, or **missed**.
- **Optional display name and role preferences:** Language choice (`ml` or `en`), theme, text size, whether the phone is used by the person taking medicines or a caregiver, and an optional display name shown to linked family members.
- **Technical identifiers (only when caregiver alerts are configured):**
  - An anonymous account ID (random UUID created automatically without a phone number or email) to secure your family link.
  - A Firebase Installation ID (device push identifier) and platform (`android` / `ios`) stored only so missed-dose push alerts can be delivered to linked caregivers' phones.

### 2. Where your data lives

- **On your phone (always):** All medicines, schedules, and full dose history are stored locally on your device in an SQLite database (`marunnu.db`) and local app preferences.
- **In the caregiver backend (only when caregiver sync is configured):** To detect missed doses even if the parent's phone is offline or out of battery, the app mirrors a rolling **48-hour window** of upcoming dose slots (`dose_slots`), together with your profile, active 6-digit invite codes (`invites`, which expire automatically after 24 hours), family links (`caregiver_links`), and push device tokens (`device_tokens`) to the configured **Supabase** project. Dose slots older than 30 days are automatically deleted by the server.
- **Push delivery (only when caregiver sync is configured):** Missed-dose alert text (parent label, medicine name, dose, and scheduled time) is transmitted through **Firebase Cloud Messaging (FCM)** strictly to deliver the alert notification to linked caregivers.

### 3. Who else can see your data

- **Offline / unlinked use:** Nobody else sees any of your medication data. Everything stays on your phone.
- **When you link a caregiver:** Only a family member you actively link using your one-time 6-digit invite code can view your optional display label, your medicine names, dosages, scheduled times, and whether each dose was taken, skipped, or missed. **If you are sharing a code with a family member, they will see your medication schedule and dose status.** Marunnu shows this clearly in the app before linking.
- **No third-party selling or ads:** Marunnu never sells, rents, or shares health data with advertisers, data brokers, or analytics networks.

### 4. What Marunnu never collects

- No advertisements or ad tracking IDs.
- No third-party analytics, crash-reporting trackers, or behavioural telemetry.
- No contacts, call logs, SMS messages, camera, microphone, or location data.
- No phone number, email address, or government ID is required to use the app.

### 5. Revoking caregiver access and deleting your data

- **Revoke an invite code:** On the **Share with family** screen, you can revoke an active 6-digit invite code at any time before it is redeemed, or generate a new code (which cancels the previous one).
- **Remove a caregiver / stop watching:** Either the parent (**Remove**) or the caregiver (**Stop watching**) can break a family link at any time. Removing a link immediately deletes the relationship and ends the caregiver's Row Level Security access to your `dose_slots` and `profiles`.
- **Delete all data in the app:** Open **Settings -> Data -> Delete all data**. This immediately deletes all medicines, dose history, local sync queue entries, and scheduled notifications on the device, and (when caregiver sync is configured and online) unlinks all family members and deletes your `dose_slots`, `invites`, `device_tokens`, and `profiles` from Supabase.
- **Uninstalling the app:** Removing the app from your phone deletes all locally stored data.

---

## മലയാളം (Malayalam)

മുതിർന്ന മാതാപിതാക്കൾക്കും അവരുടെ കുടുംബാംഗങ്ങൾക്കുമായി നിർമ്മിച്ച മരുന്ന് ഓർമ്മപ്പെടുത്തൽ ആപ്പാണ് **മരുന്ന് (Marunnu)**. അക്കൗണ്ടോ പരസ്യങ്ങളോ ഇല്ലാതെ ഈ ആപ്പ് പൂർണ്ണമായും ഇന്റർനെറ്റ് ഇല്ലാതെ ഫോണിൽ പ്രവർത്തിക്കും. കുടുംബ അലേർട്ട് സൗകര്യം സജ്ജമാക്കിയിട്ടുള്ള പതിപ്പിൽ, ഒരു ഡോസ് കഴിക്കാൻ വിട്ടുപോയാൽ നിങ്ങൾ അനുവദിക്കുന്ന കുടുംബാംഗത്തിന് അറിയിപ്പ് ലഭിക്കുന്നതിനായി ബന്ധിപ്പിക്കാം.

### 1. ആപ്പ് ശേഖരിക്കുന്നതും സൂക്ഷിക്കുന്നതുമായ വിവരങ്ങൾ

- **ആരോഗ്യ-മരുന്ന് വിവരങ്ങൾ (സെൻസിറ്റീവ് ആരോഗ്യ ഡാറ്റ):** മരുന്നുകളുടെ പേര്, അളവ് (ഉദാ: "1 ഗുളിക", "75 mg"), ഭക്ഷണത്തിന് മുമ്പോ ശേഷമോ എന്ന വിവരം, ദിവസവും കഴിക്കേണ്ട സമയം, തുടങ്ങുന്നതും അവസാനിക്കുന്നതുമായ തീയതി, കുറിപ്പുകൾ, ബാക്കിയുള്ള ഗുളികകളുടെ എണ്ണം, ഓരോ ഡോസും **കഴിച്ചു**, **ഒഴിവാക്കി**, അല്ലെങ്കിൽ **വിട്ടുപോയി** എന്നീ വിവരങ്ങൾ.
- **ആപ്പ് ക്രമീകരണങ്ങളും പേരും:** ഭാഷ (`മലയാളം` / `English`), തീം, അക്ഷരങ്ങളുടെ വലുപ്പം, ഫോൺ ഉപയോഗിക്കുന്നത് മരുന്ന് കഴിക്കുന്നയാളാണോ കുടുംബാംഗമാണോ എന്ന വിവരം, കൂടാതെ നിങ്ങൾ നൽകിയാൽ കുടുംബാംഗങ്ങൾക്ക് കാണാവുന്ന പേര്.
- **സാങ്കേതിക തിരിച്ചറിയൽ വിവരങ്ങൾ (കുടുംബ അലേർട്ട് സൗകര്യമുള്ളപ്പോൾ മാത്രം):**
  - ഫോൺ നമ്പറോ ഇമെയിലോ ഇല്ലാതെ തന്നെ കുടുംബ ബന്ധം സുരക്ഷിതമാക്കാൻ നൽകുന്ന അജ്ഞാത അക്കൗണ്ട് ഐഡി (anonymous UUID).
  - മരുന്ന് വിട്ടുപോയാൽ അറിയിപ്പ് അയയ്ക്കാൻ മാത്രം ഉപയോഗിക്കുന്ന Firebase Installation ID (ഉപകരണ പുഷ് ഐഡി).

### 2. വിവരങ്ങൾ എവിടെയാണ് സൂക്ഷിക്കുന്നത്?

- **നിങ്ങളുടെ ഫോണിൽ (എല്ലായ്‌പ്പോഴും):** എല്ലാ മരുന്നുകളും സമയക്രമവും ഡോസ് ചരിത്രവും നിങ്ങളുടെ ഫോണിലെ പ്രാദേശിക ഡാറ്റാബേസിൽ (`marunnu.db`) സുരക്ഷിതമായി സൂക്ഷിക്കുന്നു.
- **സെർവറിൽ (കുടുംബ അലേർട്ട് സൗകര്യം സജ്ജമാക്കിയപ്പോൾ മാത്രം):** ഫോൺ ഓഫ് ആയാലും സിഗ്നൽ ഇല്ലെങ്കിലും മരുന്ന് വിട്ടുപോയോ എന്ന് പരിശോധിക്കാൻ, അടുത്ത **48 മണിക്കൂറിലെ** ഡോസ് വിവരങ്ങളും പ്രൊഫൈൽ, 24 മണിക്കൂർ സാധുതയുള്ള 6-അക്ക ക്ഷണ കോഡ്, കുടുംബ ലിങ്ക്, പുഷ് ടോക്കൺ എന്നിവ ക്രമീകരിച്ചിട്ടുള്ള **Supabase** പ്രോജക്റ്റിൽ സൂക്ഷിക്കുന്നു. 30 ദിവസത്തിൽ പഴയ ഡോസ് സ്ലോട്ടുകൾ സെർവറിൽ നിന്ന് സ്വയമേവ നീക്കം ചെയ്യപ്പെടും.
- **അറിയിപ്പ് കൈമാറ്റം:** മരുന്ന് വിട്ടുപോയെന്ന അലേർട്ട് കുടുംബാംഗത്തിന്റെ ഫോണിൽ എത്തിക്കാൻ മാത്രം **Firebase Cloud Messaging (FCM)** വഴി സന്ദേശം അയയ്ക്കുന്നു.

### 3. നിങ്ങളുടെ വിവരങ്ങൾ മറ്റാർക്കൊക്കെ കാണാം?

- **ഓഫ്‌ലൈൻ / ലിങ്ക് ചെയ്യാത്ത ഉപയോഗം:** നിങ്ങളുടെ മരുന്ന് വിവരങ്ങൾ മറ്റാരും കാണുന്നില്ല. എല്ലാം ഫോണിൽ തന്നെ നിൽക്കും.
- **കുടുംബാംഗവുമായി ലിങ്ക് ചെയ്യുമ്പോൾ:** നിങ്ങളുടെ 6-അക്ക ക്ഷണ കോഡ് നൽകി നിങ്ങൾ ബന്ധിപ്പിക്കുന്ന കുടുംബാംഗത്തിന് നിങ്ങളുടെ പേര് (നൽകിയിട്ടുണ്ടെങ്കിൽ), മരുന്നുകളുടെ പേര്, അളവ്, സമയം, മരുന്ന് കഴിച്ചോ ഒഴിവാക്കിയോ വിട്ടുപോയോ എന്നീ വിവരങ്ങൾ കാണാനാകും. **നിങ്ങളുടെ മരുന്ന് ചരിത്രം കുടുംബാംഗം കാണുമെന്ന് മനസ്സിലാക്കിയ ശേഷമാണ് കോഡ് പങ്കിടേണ്ടത്.** ഇതിനുള്ള വ്യക്തമായ അറിയിപ്പ് ആപ്പിനുള്ളിലും കാണിക്കുന്നുണ്ട്.
- **പരസ്യങ്ങളോ വിൽപ്പനയോ ഇല്ല:** നിങ്ങളുടെ ആരോഗ്യ വിവരങ്ങൾ പരസ്യദാതാക്കൾക്കോ മൂന്നാം കക്ഷികൾക്കോ വിൽക്കുകയോ പങ്കിടുകയോ ചെയ്യുന്നില്ല.

### 4. ആപ്പ് ഒരിക്കലും ശേഖരിക്കാത്ത വിവരങ്ങൾ

- പരസ്യങ്ങളോ പരസ്യ ട്രാക്കിംഗ് ഐഡികളോ ഇല്ല.
- മൂന്നാം കക്ഷി അനലിറ്റിക്സ് അല്ലെങ്കിൽ ട്രാക്കിംഗ് SDK-കൾ ഇല്ല.
- കോൺടാക്റ്റുകൾ, കോൾ ലോഗ്, എസ്.എം.എസ്., ക്യാമറ, മൈക്രോഫോൺ, ലൊക്കേഷൻ എന്നിവ ശേഖരിക്കുന്നില്ല.
- ആപ്പ് ഉപയോഗിക്കാൻ ഫോൺ നമ്പർ, ഇമെയിൽ, തിരിച്ചറിയൽ കാർഡ് എന്നിവ ആവശ്യമില്ല.

### 5. ബന്ധം നീക്കം ചെയ്യാനും ഡാറ്റ ഇല്ലാതാക്കാനും

- **ക്ഷണ കോഡ് റദ്ദാക്കൽ:** **കുടുംബത്തോട് പങ്കിടുക** സ്ക്രീനിൽ നിന്ന് സജീവമായ 6-അക്ക കോഡ് എപ്പോൾ വേണമെങ്കിലും റദ്ദാക്കാം.
- **കുടുംബാംഗത്തെ നീക്കം ചെയ്യൽ:** മരുന്ന് കഴിക്കുന്നയാൾക്കോ (**നീക്കം ചെയ്യുക**) കുടുംബാംഗത്തിനോ (**ശ്രദ്ധിക്കുന്നത് നിർത്തുക**) എപ്പോൾ വേണമെങ്കിലും ഈ ബന്ധം അവസാനിപ്പിക്കാം. അപ്പോൾ തന്നെ സെർവറിലെ ഡാറ്റാബേസ് അനുമതി അവസാനിക്കും.
- **ആപ്പിനുള്ളിൽ നിന്ന് എല്ലാ ഡാറ്റയും ഇല്ലാതാക്കൽ:** **ക്രമീകരണങ്ങൾ -> ഡാറ്റ -> എല്ലാ ഡാറ്റയും ഇല്ലാതാക്കുക** വഴി ഫോണിലെ എല്ലാ മരുന്നുകളും ഡോസ് ചരിത്രവും ഓർമ്മപ്പെടുത്തലുകളും (ഇന്റർനെറ്റ് ഉള്ളപ്പോൾ സെർവറിലെ ബന്ധങ്ങളും ഡോസ് സ്ലോട്ടുകളും പ്രൊഫൈലും ടോക്കണും) പൂർണ്ണമായും ഇല്ലാതാക്കാം.
- **ആപ്പ് അൺഇൻസ്റ്റാൾ ചെയ്യൽ:** ഫോണിൽ നിന്ന് ആപ്പ് നീക്കം ചെയ്താൽ ഫോണിലുള്ള എല്ലാ ഡാറ്റയും നഷ്ടമാകും.
