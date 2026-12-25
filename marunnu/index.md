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
- **Technical identifiers (only after you create or enter a family invite code, in a build with caregiver alerts):**
  - An anonymous account ID (random UUID, no phone number or email) to secure your family link. It is created when you open **Share with family** to make a code, or when you enter someone else's code under **Join family**, not when the app starts.
  - A Firebase Installation ID (device push identifier) and platform (`android` / `ios`) stored only so missed-dose push alerts can be delivered to linked caregivers' phones.

### 2. Where your data lives

- **On your phone (always):** All medicines, schedules, and full dose history are stored locally on your device in an SQLite database (`marunnu.db`) and local app preferences. Unless disabled in your phone's Android system backup settings, Android's built-in Auto Backup / device-to-device transfer includes this local app data (`allowBackup` uses the platform default).
- **Local backup files you export (phone-to-phone move):** When you use **Settings -> Data -> Back up to this device**, Marunnu writes a single versioned JSON file containing your medicines, schedules, dose history, and app preferences to a location you pick via the system file picker or share sheet. That file holds sensitive **health information**, is never uploaded to any developer backup server, and intentionally excludes authentication tokens, push tokens, invite codes, and family links (family members need to be paired again on a new device).
- **In the caregiver backend (only when caregiver sync is configured and you use family sharing):** Until you create or enter an invite code, nothing is sent to the server. From then on your profile, 10-digit invite codes (`invites`, which expire after 2 hours), family links (`caregiver_links`), and push device tokens (`device_tokens`) may be stored in the configured **Supabase** project. Your dose information is sent only while at least one family member is linked to you: to detect missed doses even if your phone is off or out of battery, the app then mirrors a rolling **48-hour window** of upcoming dose slots (`dose_slots`). Creating a code on its own uploads no doses. Your phone only learns that someone has joined when the app is next opened or brought to the front, so **open Marunnu once after your family member enters the code**; until you do, no doses are sent. When your last caregiver is unlinked, the app stops sending doses, clears anything waiting to be uploaded, and deletes the dose slots already on the server (if the caregiver ended the link, this happens the next time you open the app). Dose slots older than 30 days are automatically deleted by the server.
- **Push delivery (only when caregiver sync is configured):** Missed-dose alert text (parent label, medicine name, dose, and scheduled time) is transmitted through **Firebase Cloud Messaging (FCM)** strictly to deliver the alert notification to linked caregivers.

### 3. Who else can see your data

- **Offline / unlinked use:** Nobody else sees any of your medication data. With nobody linked, your medicines and dose history stay on your phone and the app works fully offline.
- **When you link a caregiver:** Only a family member you actively link using your one-time 10-digit invite code can view your optional display label, your medicine names, dosages, scheduled times, and whether each dose was taken, skipped, or missed. **If you are sharing a code with a family member, they will see your medication schedule and dose status.** Marunnu shows this clearly in the app before linking.
- **No third-party selling or ads:** Marunnu never sells, rents, or shares health data with advertisers, data brokers, or analytics networks.

### 4. What Marunnu never collects

- No advertisements or ad tracking IDs.
- No third-party analytics, crash-reporting trackers, or behavioural telemetry.
- No contacts, call logs, SMS messages, camera, microphone, or location data.
- No phone number, email address, or government ID is required to use the app.

### 5. Revoking caregiver access and deleting your data

- **Revoke an invite code:** On the **Share with family** screen, you can revoke an active 10-digit invite code at any time before it is redeemed, or generate a new code (which cancels the previous one).
- **Remove a caregiver / stop watching:** Either the parent (**Remove**) or the caregiver (**Stop watching**) can break a family link at any time. Removing a link immediately deletes the relationship and ends the caregiver's Row Level Security access to your `dose_slots` and `profiles`.
- **Delete all data in the app:** Open **Settings -> Data -> Delete all data**. This immediately deletes all medicines, dose history, local sync queue entries, and scheduled notifications on the device. When caregiver sync is configured, it then calls `delete_my_data()` on the server, which in one transaction unlinks every family member and deletes your `profiles`, `invites`, `invite_attempts`, `caregiver_links`, `dose_slots`, and `device_tokens` rows, and removes the anonymous account itself. If the phone is offline or the call fails, the app says the server copy is still there and offers a retry; it does not report the deletion as complete.
- **Uninstalling the app:** Removing the app from your phone deletes all locally stored data.

---

## മലയാളം (Malayalam)

മുതിർന്ന മാതാപിതാക്കൾക്കും അവരുടെ കുടുംബാംഗങ്ങൾക്കുമായി നിർമ്മിച്ച മരുന്ന് ഓർമ്മപ്പെടുത്തൽ ആപ്പാണ് **മരുന്ന് (Marunnu)**. അക്കൗണ്ടോ പരസ്യങ്ങളോ ഇല്ലാതെ ഈ ആപ്പ് പൂർണ്ണമായും ഇന്റർനെറ്റ് ഇല്ലാതെ ഫോണിൽ പ്രവർത്തിക്കും. കുടുംബ അലേർട്ട് സൗകര്യം സജ്ജമാക്കിയിട്ടുള്ള പതിപ്പിൽ, ഒരു ഡോസ് കഴിക്കാൻ വിട്ടുപോയാൽ നിങ്ങൾ അനുവദിക്കുന്ന കുടുംബാംഗത്തിന് അറിയിപ്പ് ലഭിക്കുന്നതിനായി ബന്ധിപ്പിക്കാം.

### 1. ആപ്പ് ശേഖരിക്കുന്നതും സൂക്ഷിക്കുന്നതുമായ വിവരങ്ങൾ

- **ആരോഗ്യ-മരുന്ന് വിവരങ്ങൾ (സെൻസിറ്റീവ് ആരോഗ്യ ഡാറ്റ):** മരുന്നുകളുടെ പേര്, അളവ് (ഉദാ: "1 ഗുളിക", "75 mg"), ഭക്ഷണത്തിന് മുമ്പോ ശേഷമോ എന്ന വിവരം, ദിവസവും കഴിക്കേണ്ട സമയം, തുടങ്ങുന്നതും അവസാനിക്കുന്നതുമായ തീയതി, കുറിപ്പുകൾ, ബാക്കിയുള്ള ഗുളികകളുടെ എണ്ണം, ഓരോ ഡോസും **കഴിച്ചു**, **ഒഴിവാക്കി**, അല്ലെങ്കിൽ **വിട്ടുപോയി** എന്നീ വിവരങ്ങൾ.
- **ആപ്പ് ക്രമീകരണങ്ങളും പേരും:** ഭാഷ (`മലയാളം` / `English`), തീം, അക്ഷരങ്ങളുടെ വലുപ്പം, ഫോൺ ഉപയോഗിക്കുന്നത് മരുന്ന് കഴിക്കുന്നയാളാണോ കുടുംബാംഗമാണോ എന്ന വിവരം, കൂടാതെ നിങ്ങൾ നൽകിയാൽ കുടുംബാംഗങ്ങൾക്ക് കാണാവുന്ന പേര്.
- **സാങ്കേതിക തിരിച്ചറിയൽ വിവരങ്ങൾ (കുടുംബ അലേർട്ട് സൗകര്യമുള്ള പതിപ്പിൽ, നിങ്ങൾ ഒരു ക്ഷണ കോഡ് ഉണ്ടാക്കുകയോ നൽകുകയോ ചെയ്ത ശേഷം മാത്രം):**
  - ഫോൺ നമ്പറോ ഇമെയിലോ ഇല്ലാതെ തന്നെ കുടുംബ ബന്ധം സുരക്ഷിതമാക്കാൻ നൽകുന്ന അജ്ഞാത അക്കൗണ്ട് ഐഡി (anonymous UUID). ആപ്പ് തുറക്കുമ്പോഴല്ല, കോഡ് ഉണ്ടാക്കാൻ **കുടുംബത്തോട് പങ്കിടുക** തുറക്കുമ്പോഴോ **കുടുംബത്തിൽ ചേരുക** വഴി മറ്റൊരാളുടെ കോഡ് നൽകുമ്പോഴോ ആണ് ഇത് ഉണ്ടാക്കുന്നത്.
  - മരുന്ന് വിട്ടുപോയാൽ അറിയിപ്പ് അയയ്ക്കാൻ മാത്രം ഉപയോഗിക്കുന്ന Firebase Installation ID (ഉപകരണ പുഷ് ഐഡി).

### 2. വിവരങ്ങൾ എവിടെയാണ് സൂക്ഷിക്കുന്നത്?

- **നിങ്ങളുടെ ഫോണിൽ (എല്ലായ്‌പ്പോഴും):** എല്ലാ മരുന്നുകളും സമയക്രമവും ഡോസ് ചരിത്രവും നിങ്ങളുടെ ഫോണിലെ പ്രാദേശിക ഡാറ്റാബേസിൽ (`marunnu.db`) സുരക്ഷിതമായി സൂക്ഷിക്കുന്നു. നിങ്ങളുടെ ഫോണിന്റെ Android സിസ്റ്റം ബാക്കപ്പ് ക്രമീകരണത്തിൽ ഓഫ് ചെയ്തിട്ടില്ലെങ്കിൽ, Android-ന്റെ സ്വാഭാവിക ബാക്കപ്പ് / ഫോൺ മാറ്റം വഴിയുള്ള ഡാറ്റ കൈമാറ്റത്തിൽ ഈ പ്രാദേശിക ഡാറ്റ ഉൾപ്പെടുന്നുണ്ട് (`allowBackup` ഡിഫോൾട്ടായി സജീവമാണ്).
- **പ്രാദേശിക ബാക്കപ്പ് ഫയൽ (പുതിയ ഫോണിലേക്ക് മാറ്റാൻ):** **ക്രമീകരണങ്ങൾ -> ഡാറ്റ -> ഈ ഉപകരണത്തിൽ ബാക്കപ്പ് സൂക്ഷിക്കുക** വഴി മരുന്നുകൾ, സമയക്രമം, ഡോസ് ചരിത്രം, ആപ്പ് ക്രമീകരണങ്ങൾ എന്നിവ ഒരു ഫയലായി ഫോണിൽ സേവ് ചെയ്യാനോ പങ്കിടാനോ കഴിയും. ഈ ഫയലിൽ **ആരോഗ്യ വിവരങ്ങൾ** അടങ്ങിയിട്ടുണ്ട്; ഇതിന്റെ പകർപ്പ് ഡെവലപ്പറുടെ ഒരു സെർവറിലും സൂക്ഷിക്കുന്നില്ല. ലോഗിൻ ടോക്കണുകളോ കുടുംബ ലിങ്കുകളോ ഇതിൽ ഉൾപ്പെടുത്തില്ല — പുതിയ ഫോണിൽ കുടുംബാംഗങ്ങളെ വീണ്ടും കോഡ് നൽകി ബന്ധിപ്പിക്കണം.
- **സെർവറിൽ (കുടുംബ അലേർട്ട് സൗകര്യം സജ്ജമാക്കിയ പതിപ്പിൽ, നിങ്ങൾ കുടുംബവുമായി പങ്കിടൽ ഉപയോഗിക്കുമ്പോൾ മാത്രം):** നിങ്ങൾ ഒരു ക്ഷണ കോഡ് ഉണ്ടാക്കുകയോ നൽകുകയോ ചെയ്യുന്നതുവരെ ഒന്നും സെർവറിലേക്ക് അയയ്ക്കില്ല. അതിനുശേഷം പ്രൊഫൈൽ, 2 മണിക്കൂർ സാധുതയുള്ള 10-അക്ക ക്ഷണ കോഡ്, കുടുംബ ലിങ്ക്, പുഷ് ടോക്കൺ എന്നിവ ക്രമീകരിച്ചിട്ടുള്ള **Supabase** പ്രോജക്റ്റിൽ സൂക്ഷിച്ചേക്കാം. ഒരു കുടുംബാംഗമെങ്കിലും നിങ്ങളുമായി ലിങ്ക് ചെയ്തിരിക്കുമ്പോൾ മാത്രമാണ് ഡോസ് വിവരങ്ങൾ അയയ്ക്കുന്നത്: ഫോൺ ഓഫ് ആയാലും മരുന്ന് വിട്ടുപോയോ എന്ന് പരിശോധിക്കാൻ അപ്പോൾ അടുത്ത **48 മണിക്കൂറിലെ** ഡോസ് വിവരങ്ങൾ സെർവറിൽ സൂക്ഷിക്കും. കോഡ് ഉണ്ടാക്കിയതുകൊണ്ട് മാത്രം ഡോസ് വിവരങ്ങൾ അയയ്ക്കില്ല. ആരെങ്കിലും ചേർന്നു എന്ന് നിങ്ങളുടെ ഫോൺ അറിയുന്നത് ആപ്പ് അടുത്ത തവണ തുറക്കുമ്പോഴാണ്. അതിനാൽ **കുടുംബാംഗം കോഡ് നൽകിയ ശേഷം മരുന്ന് ആപ്പ് ഒരു തവണ തുറക്കണം**; അതുവരെ ഡോസ് വിവരങ്ങൾ അയയ്ക്കില്ല. അവസാനത്തെ കുടുംബാംഗവുമായുള്ള ബന്ധവും നീക്കിയാൽ ഡോസ് വിവരങ്ങൾ അയയ്ക്കുന്നത് നിർത്തും, അയയ്ക്കാൻ കാത്തിരിക്കുന്നവ മായ്ക്കും, സെർവറിലുള്ള ഡോസ് സ്ലോട്ടുകൾ നീക്കം ചെയ്യും (കുടുംബാംഗമാണ് ബന്ധം അവസാനിപ്പിച്ചതെങ്കിൽ, നിങ്ങൾ അടുത്ത തവണ ആപ്പ് തുറക്കുമ്പോൾ). 30 ദിവസത്തിൽ പഴയ ഡോസ് സ്ലോട്ടുകൾ സെർവറിൽ നിന്ന് സ്വയമേവ നീക്കം ചെയ്യപ്പെടും.
- **അറിയിപ്പ് കൈമാറ്റം:** മരുന്ന് വിട്ടുപോയെന്ന അലേർട്ട് കുടുംബാംഗത്തിന്റെ ഫോണിൽ എത്തിക്കാൻ മാത്രം **Firebase Cloud Messaging (FCM)** വഴി സന്ദേശം അയയ്ക്കുന്നു.

### 3. നിങ്ങളുടെ വിവരങ്ങൾ മറ്റാർക്കൊക്കെ കാണാം?

- **ഓഫ്‌ലൈൻ / ലിങ്ക് ചെയ്യാത്ത ഉപയോഗം:** നിങ്ങളുടെ മരുന്ന് വിവരങ്ങൾ മറ്റാരും കാണുന്നില്ല. ആരെയും ലിങ്ക് ചെയ്തിട്ടില്ലെങ്കിൽ മരുന്നുകളും ഡോസ് ചരിത്രവും ഫോണിൽ തന്നെ നിൽക്കും; ആപ്പ് പൂർണ്ണമായും ഇന്റർനെറ്റ് ഇല്ലാതെ പ്രവർത്തിക്കും.
- **കുടുംബാംഗവുമായി ലിങ്ക് ചെയ്യുമ്പോൾ:** നിങ്ങളുടെ 10-അക്ക ക്ഷണ കോഡ് നൽകി നിങ്ങൾ ബന്ധിപ്പിക്കുന്ന കുടുംബാംഗത്തിന് നിങ്ങളുടെ പേര് (നൽകിയിട്ടുണ്ടെങ്കിൽ), മരുന്നുകളുടെ പേര്, അളവ്, സമയം, മരുന്ന് കഴിച്ചോ ഒഴിവാക്കിയോ വിട്ടുപോയോ എന്നീ വിവരങ്ങൾ കാണാനാകും. **നിങ്ങളുടെ മരുന്ന് ചരിത്രം കുടുംബാംഗം കാണുമെന്ന് മനസ്സിലാക്കിയ ശേഷമാണ് കോഡ് പങ്കിടേണ്ടത്.** ഇതിനുള്ള വ്യക്തമായ അറിയിപ്പ് ആപ്പിനുള്ളിലും കാണിക്കുന്നുണ്ട്.
- **പരസ്യങ്ങളോ വിൽപ്പനയോ ഇല്ല:** നിങ്ങളുടെ ആരോഗ്യ വിവരങ്ങൾ പരസ്യദാതാക്കൾക്കോ മൂന്നാം കക്ഷികൾക്കോ വിൽക്കുകയോ പങ്കിടുകയോ ചെയ്യുന്നില്ല.

### 4. ആപ്പ് ഒരിക്കലും ശേഖരിക്കാത്ത വിവരങ്ങൾ

- പരസ്യങ്ങളോ പരസ്യ ട്രാക്കിംഗ് ഐഡികളോ ഇല്ല.
- മൂന്നാം കക്ഷി അനലിറ്റിക്സ് അല്ലെങ്കിൽ ട്രാക്കിംഗ് SDK-കൾ ഇല്ല.
- കോൺടാക്റ്റുകൾ, കോൾ ലോഗ്, എസ്.എം.എസ്., ക്യാമറ, മൈക്രോഫോൺ, ലൊക്കേഷൻ എന്നിവ ശേഖരിക്കുന്നില്ല.
- ആപ്പ് ഉപയോഗിക്കാൻ ഫോൺ നമ്പർ, ഇമെയിൽ, തിരിച്ചറിയൽ കാർഡ് എന്നിവ ആവശ്യമില്ല.

### 5. ബന്ധം നീക്കം ചെയ്യാനും ഡാറ്റ ഇല്ലാതാക്കാനും

- **ക്ഷണ കോഡ് റദ്ദാക്കൽ:** **കുടുംബത്തോട് പങ്കിടുക** സ്ക്രീനിൽ നിന്ന് സജീവമായ 10-അക്ക കോഡ് എപ്പോൾ വേണമെങ്കിലും റദ്ദാക്കാം.
- **കുടുംബാംഗത്തെ നീക്കം ചെയ്യൽ:** മരുന്ന് കഴിക്കുന്നയാൾക്കോ (**നീക്കം ചെയ്യുക**) കുടുംബാംഗത്തിനോ (**ശ്രദ്ധിക്കുന്നത് നിർത്തുക**) എപ്പോൾ വേണമെങ്കിലും ഈ ബന്ധം അവസാനിപ്പിക്കാം. അപ്പോൾ തന്നെ സെർവറിലെ ഡാറ്റാബേസ് അനുമതി അവസാനിക്കും.
- **ആപ്പിനുള്ളിൽ നിന്ന് എല്ലാ ഡാറ്റയും ഇല്ലാതാക്കൽ:** **ക്രമീകരണങ്ങൾ -> ഡാറ്റ -> എല്ലാ ഡാറ്റയും ഇല്ലാതാക്കുക** വഴി ഫോണിലെ എല്ലാ മരുന്നുകളും ഡോസ് ചരിത്രവും ഓർമ്മപ്പെടുത്തലുകളും (ഇന്റർനെറ്റ് ഉള്ളപ്പോൾ സെർവറിലെ ബന്ധങ്ങളും ഡോസ് സ്ലോട്ടുകളും പ്രൊഫൈലും ടോക്കണും) പൂർണ്ണമായും ഇല്ലാതാക്കാം.
- **ആപ്പ് അൺഇൻസ്റ്റാൾ ചെയ്യൽ:** ഫോണിൽ നിന്ന് ആപ്പ് നീക്കം ചെയ്താൽ ഫോണിലുള്ള എല്ലാ ഡാറ്റയും നഷ്ടമാകും.
