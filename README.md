# MyPGx

MyPGx is a patient-facing SMART on FHIR app. It helps patients view their health summary in one place, see whether any of their current medications are affected by variations in their genes, and share their summary at check-in with a QR code.

- **Live app:** https://akeemat.github.io/mypgx/launch.html
- **Repository:** https://github.com/Akeemat/mypgx
- **Demo Video:** https://youtu.be/YGuaSdfCcm8

---

## Launch instructions

**First URL to open:** https://akeemat.github.io/mypgx/launch.html

**Sandbox:** SMART Health IT R4 sandbox (launch.smarthealthit.org)

**Launch mode:** Patient standalone launch

**Public configuration values and settings to enter:** None. The launch type, server and client ID are already in `launch.html`.

**Steps to follow, in order:**

1. Open: https://akeemat.github.io/mypgx/launch.html
2. On the **Patient Login** page, select a patient and click on **Login**. Any password is accepted for demonstration purposes.
3. On the **Authorize App Launch** page, review the permissions and click **Approve**.
4. A successful launch shows a page containing patient details, health concerns, medications, Pharmacogenomic (PGx) alerts, Allergies, Recent Labs and Vitals, Immunizations and Share sections.
5. To view the International Patient Summary, scroll to **Share**, click **Create QR Code**, then open the link or scan the QR code. The SMART Health Link viewer shows the summary.

---

## 1. Working app and clear purpose

**Who this app is for:** Patients, especially people taking medications whose effect can depend on genetic variations.

**The problem addressed by the app:** People can respond differently to the same medication, partly because of variations in their genes. Pharmacogenomics (PGx) studies these differences, and a PGx test can show whether a person carries variations that affect how certain medications work for them. However, PGx results are not always used when medications are prescribed, and many patients don't know that a gene test could matter for a medication they already take.

**What the user can do:**

- See their health concerns, medications, allergies, recent labs and vitals, and immunizations in one place
- See which of their current medications have a gene–drug guideline, whether a relevant gene test result is on file, and suggestions on what to ask their care team.
- Share their health summary (an International Patient Summary) as a link or QR code at check-in.

**Modifications from the starter App:**

- **PGx Alerts:** MyPGx includes PGx Alerts as the main feature. This checks the patient's current medications against a short gene-drug list verified against Clinical Pharmacogenetics Implementation Consortium (CPIC) guidelines, searches the patient’s record for matching gene test results, and explains in plain language why it matters.
- **Current medications only:** The starter app showed the first 20 prescriptions of any status, with many repeats. MyPGx requests active prescriptions only
- **Labs and vital signs only:** MyPGx shows only laboratory and vital-sign Observations. Results from social needs questionnaires were excluded.
- **Redesigned interface:** MyPGx aims for a more organized interface with each section delineated and quicklinks for each section at the top of the page.

---

## 2. FHIR data retrieval and use

**Sandbox:** The app connects to the SMART Health IT R4 sandbox (`https://launch.smarthealthit.org/v/r4/sim/…/fhir`) reached through SMART authorization. The sandbox contains synthetic patient data.

**FHIR resources and requests.**

| Resource | Requests (all GET) | Used for |
| --- | --- | --- |
| Patient | `Patient/{id}` (via `client.patient.read()`) | Patient Details |
| Condition | `Condition?patient={id}&_count=20` | Health Concerns |
| MedicationRequest | `MedicationRequest?patient={id}&status=active&_count=100` | Medications, PGx Alerts |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=20` | Allergies |
| Immunization | `Immunization?patient={id}&_count=20` | Immunizations |
| Observation | `Observation?patient={id}&category=laboratory,vital-signs&_count=50&_sort=-date` | Recent Labs and Vitals |
| Observation | `Observation?patient={id}&code:text={gene}` (e.g. `code:text=CYP2C19`) | PGx Alerts (gene test results) |

**How the resources relate:** `{id}` is the patient chosen during sign-in (`client.patient.id`, from the SMART launch context), so every request returns data for that patient's record only. Each clinical resource points to the patient through a reference (`subject` or `patient`, e.g. `"Patient/2a89…"`). For PGx Alerts, the app matches each active MedicationRequest against a gene–drug list (e.g. clopidogrel → CYP2C19), then searches that patient's Observations for the matching gene test result.

**How the app uses the returned data:** Each FHIR search returns a Bundle, and the app reads the resources listed in `Bundle.entry`. It removes duplicates, lists active health concerns first, sorts labs and vitals from newest to oldest, and then displays each list in its matching section. For PGx Alerts, it shows the gene test result if one is found, or "No … gene test result on file yet" if not. If a request fails, the section says "We couldn't load this section" instead of showing it as empty. The same cleaned lists go into the shared summary, so the page and the QR code match.

**Code:** all requests are included in `index.html`. `loadSummary()` runs them in parallel after sign-in; `search()` handles Condition, AllergyIntolerance and Immunization; `loadLabsAndVitals()` gets labs and vitals; `loadPgx()` gets active medications and gene test results. `showSummary()` and `showPgx()` display the results.

---

## 3. SMART workflow and settings

**Library:** fhirclient.js 3.0.1, loaded from the jsDelivr content delivery network (CDN).

| Component | In MyPGx |
| --- | --- |
| **Launch type** | Patient standalone launch. The patient opens `launch.html`. In `launch.html`, the value `3` in `launchOptions` tells the sandbox to run a patient standalone launch. Because of the `launch/patient` scope, the patient selects their name during sign-in, and the app receives that patient's ID (`client.patient.id`). |
| **FHIR server base URL (`iss`)** | Stored in `sandboxIss`, which is built as `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. Before redirecting, fhirclient reads the server's SMART configuration (`.well-known/smart-configuration`) to find its authorization endpoint (the sign-in page) and token endpoint (where the access token is issued). |
| **Client ID** | `my_web_app` is the name MyPGx uses to identify itself to the sandbox's authorization server. It is public and visible in `launch.html`. MyPGx app has no client secret. The access token is separate. The sandbox issues it only after sign-in, the app sends it with each FHIR request, and it expires after a set time. |
| **Scopes** | `launch/patient`: asks the sandbox to let the user choose a patient at sign-in, so the app knows whose record to load.<br>`openid fhirUser`: tells the app who signed in. Requested by the starter's sign-in setup.<br>`patient/Patient.read`: read the patient's details, for Patient Details.<br>`patient/Condition.read`: read conditions, for Health Concerns.<br>`patient/MedicationRequest.read`: read prescriptions, for Medications and PGx Alerts.<br>`patient/AllergyIntolerance.read`: read allergies, for Allergies.<br>`patient/Immunization.read`: read immunizations, for Immunizations.<br>`patient/Observation.read`: read observations, for Recent Labs and Vitals and gene test results in PGx Alerts.<br>The patient or server may approve fewer scopes than requested. If a scope is missing, that section shows "We couldn't load this section." Without `patient/Patient.read`, sign-in shows an error. |
| **Redirect URI** | `index.html`. fhirclient turns it into the full address, `https://akeemat.github.io/mypgx/index.html`. After approval, the sandbox sends the browser back here with an authorization code. The address must match the one registered for the app, so a code can not be sent somewhere else. |
| **Starting authorization** | `launch.html` calls `FHIR.oauth2.authorize()` with the client ID, scopes, redirect URI and `iss`. fhirclient finds the sign-in address, saves a random `state` value in the browser's `sessionStorage`, and sends the browser to the sandbox's sign-in page. |
| **Completing authorization** | `index.html` calls `FHIR.oauth2.ready()`. It checks that the returned `state` matches, swaps the authorization code for an access token and the patient ID, and returns a `client`. From then on, `client.request()` adds the token to every FHIR request. |

**SMART Flow:** `launch.html` → sandbox sign-in and approval → back to `index.html` with a code → code swapped for a token → FHIR requests with the token.

---

## 4. Accurate and understandable information

**How information is presented to patients:** MyPGx uses plain-language section headings, such as “Health Concerns”. It displays relevant data first. For example, only current medications are shown, active health concerns appear first, and labs and vitals are listed from newest to oldest with their dates. Each section shows its first four items, with a total count and a Show All button for longer lists. In PGx Alerts, each medication follows the same three-part format: Why it matters explains the gene–drug link in plain language, Your test shows the result or states that none is on file, and What you can do suggests a question for the patient's care team.

**Missing or unavailable information:** In MyPGx, we ensure that missing data is never shown as "none" or "normal." The verbiage for addressing different situations is shown below:

| Situation | What MyPGx shows |
| --- | --- |
| Nothing found | e.g. "No allergies on file. If you have any, let your care team know." |
| A request fails | "We couldn't load this section. Please try again later." |
| No gene test result | "No CYP2C19 gene test result on file yet." |
| A gene search fails | "We couldn't check your record for a CYP2C19 gene test result." |
| No current medications | "No current medications were found in your record." |
| Medications fail to load | "We couldn't load your current medications." |

**Limitations in what the app displays:** As this is a demo version, PGx Alerts checks only 8 medications, matched by name. The app says so: "This checks only some medications and is not medical advice. Do not stop or change any medication without talking to your care team." Also, PGx test results are only shown as recorded; the app doesn't interpret them.

---

## 5. Responsible development

**Synthetic data:** MyPGx connects only to the SMART Health IT sandbox, where every patient is synthetic and generated by Synthea. Test results, including PGx results are also synthetic data. MyPGx only reads data and never writes to the FHIR server.

**Secret protection:** MyPGx is a public browser app, so it has no client secret, and the code and repository contain no passwords, API keys or tokens. The access token is issued at sign-in and kept by fhirclient.js in the browser's `sessionStorage`. It is never saved to the repository and Sign Out clears it.

**Limitations:** PGx Alerts checks a short list of 8 medications. The gene-drug list is verified against CPIC guidelines, but the app is not a complete or clinically validated tool. Medications are matched by ingredient name rather than RxNorm code, so a brand-only name would not match. Gene test results are shown as recorded, without interpretation. MyPGx loads up to 20 health concerns, allergies and immunizations, 50 labs and vitals, and 100 current medications per patient. If a patient has more, the extra items aren't shown. The shared summary includes the patient's medications and gene test results, so the clinic has the information it needs, but the PGx Alerts card itself is patient-facing and app-generated, so it isn't included yet.

**Future plans:** A future version would match medications by RxNorm code instead of by name, and load its gene-drug rules from a maintained source such as CPIC's data instead of a hard-coded list. It would also include the PGx alerts in the International Patient Summary's Alerts section, clearly labelled as generated by the app.

---

## 6. Patient-facing Kill the Clipboard feature

**What it shares:** An IPS with the patient's health concerns, current medications, allergies, immunizations, and labs, including gene test results.

**How it works:** When the patient clicks Create QR Code, the app builds the IPS in the browser from the data it already loaded, encrypts it with a random key, and uploads the encrypted file to a public SMART Health Link demo server (`api.vaxx.link`). It then creates a SMART Health Link holding the file's address and the key and displays it as a QR code which can be scanned at a clinic.

**How it reduces repeated data entry:** Instead of writing their medications, allergies and health concerns on an intake form at every visit, the patient shows the QR code, and the clinic receives the same information as structured FHIR data.

**What currently works:** creating the IPS, encrypting and uploading it, the SMART Health Link and QR code, and opening the shared summary in the SMART Health Link viewer.

**Planned improvements:** We aim to include the PGx alerts in the IPS Alerts section, clearly labelled as app-generated; add a passcode and expiry to the SMART Health link; and use a secure, non-public server suitable for real patient data.

---

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Completes sign-in, shows the patient's summary and PGx Alerts, and can create a SMART Health Link. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Launch instructions and explanations for each requirement. |

---

Built from the HL7 Break the Code [SMART Patient starter app](https://github.com/samoanGuy7/smart-app-alt). Gene–drug list from [CPIC guidelines](https://cpicpgx.org/guidelines/).
