Here’s a step-by-step guide to integrating Salesforce Health Cloud with EMR systems (like Epic or Cerner) using FHIR Connect, based on the eShopSync user guide you shared:

🧭 Step 1: Prepare Your EHR Sandbox (e.g., Epic on FHIR)
Sign up at Epic’s FHIR sandbox portal.

Build a new app:

Set audience (e.g. Clinicians).

Configure scopes for FHIR resources (Patient, Observation, Encounter, etc.).

Add your Salesforce app’s Redirect URI.

Enable “confidential client” and “persistent access” to get refresh tokens 
Salesforce Apps ☁️
+8
eShopSync
+8
eShopSync
+8
.

Save your Client ID and Client Secret securely — you’ll need them shortly.

🛠️ Step 2: Install & Configure FHIR Connect in Salesforce
Install the FHIR Connect managed package in your Health Cloud org.

Assign the “FHIR Connect Permissions” permission set to users who’ll configure or use it 
[CapMinds -](https://www.capminds.com/blog/8-simple-step-process-to-integrate-salesforce-health-cloud-with-any-ehr/?utm_source=chatgpt.com)
eShopSync
+1
CapMinds -
+1
.

Add a Remote Site entry in Setup for the FHIR endpoint domain (e.g., https://fhir.epic.com).

🔗 Step 3: Connect Salesforce to Epic Sandbox
From App Launcher → FHIR Connect → Configuration:

Fill out the "Add New EHR System" form:

EHR: Select “Epic”

Client ID / Secret: Paste credentials from Epic sandbox

FHIR Server URL: https://fhir.epic.com/interconnect-fhir-oauth

Ensure your Redirect URI matches what you configured in Epic 
WebKul
+4
eShopSync
+4
CapMinds -
+4

Click Connect, log into Epic, and Grant Access.

Confirm the EHR connection appears in the FHIR Connect list.

👤 Step 4: Search & Import Patient Demographics
On the patient detail page (or custom tab):

Use the Patient Search Component to enter an identifier like MRN.

Search Epic for matching records — display includes demographic details.

Choose “Create Patient in Salesforce” to copy data into a Person Account (FHIR → Health Cloud mapping happens automatically) 
eShopSync
+8
eShopSync
+8
CapMinds -
+8
.

🏥 Step 5: Import Clinical Data
After patient creation:

Add the clinicalDataImport Lightning component to the Health Cloud patient page via the App Builder.

Select the EHR system and desired FHIR resource (e.g., Encounter, Observation, Condition).

Click Import — clinical data syncs into Health Cloud in standard objects like ClinicalEvent__c, Observation__c, etc 
eShopSync
+6
WebKul
+6
eShopSync
+6
eShopSync
+1
CapMinds -
+1
.

💡 Key Benefits
✅ No manual mapping — field transformations are handled by the FHIR Connect app

✅ Compatible with standard Health Cloud Clinical Data Model (FHIR R4) 
WebKul
+1
CapMinds -
+1
Salesforce
+1
eShopSync
+1

✅ Supports multiple EHR systems (Epic, Cerner) and can be extended to others

🛡️ Security & Compliance Notes
All integrations require OAuth 2.0, safeguarding PHI transmissions

You’ll need Shield Platform Encryption, FLS, and Event Monitoring on the Health Cloud side

Carefully configure profiles and permission sets to limit access to patient data

🗒️ Quick Configuration Checklist
Sign up for Epic FHIR sandbox → register app

Install FHIR Connect → assign permissions

Set Remote Site Settings

Configure EHR connection with OAuth in FHIR Connect

Use Patient Search component → create Person Account

Add clinical import component → bring in Encounter/Observation data

Enable logging, encryption, and field-level security