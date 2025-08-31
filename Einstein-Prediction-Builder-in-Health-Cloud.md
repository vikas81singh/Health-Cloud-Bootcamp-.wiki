Detailed Setup Guide: Einstein Prediction Builder in Health Cloud
🔹 1. Prerequisites

Salesforce Health Cloud license

Einstein Prediction Builder enabled (Enterprise+ edition, or with Einstein add-on)

Required permissions:

“Manage Einstein”

“Customize Application”

“Einstein Analytics User” (for CRM Analytics exploration)

Historical data (appointments, medication logs) for at least 1–2 years

🔹 2. Use Case 1: Predict Appointment No-Shows
Step 1: Define the Business Goal

👉 Predict whether a patient is likely to miss an appointment.
Outcome field = No_Show__c (Boolean on Appointment__c).

Step 2: Identify Data Source

Object: Appointment__c (or Encounter in Health Cloud data model)

Key fields to include as predictors:

Patient Age, Gender

Appointment Type (Routine, Specialist, Emergency)

Day/Time of Appointment

Location (Clinic vs Telehealth)

Previous No-Show Count

Chronic Conditions (e.g., Diabetes, Hypertension)

Travel Distance (if captured via Zip/Geo)

Step 3: Build Prediction in Salesforce

Navigate → Setup → Einstein Prediction Builder → New Prediction

Select Binary Classification (“Yes/No” outcome).

Object = Appointment__c.

Field to predict = No_Show__c.

Select related objects:

Patient__c (Demographics)

CarePlan__c (if tied to treatment)

Einstein automatically suggests predictor fields. Remove biased/unwanted fields (e.g., patient name).

Step 4: Training the Model

Minimum data: ~5,000 past appointment records with ~10–20% no-shows.

Let Einstein train and validate the model.

View “Top Predictors” report (e.g., “Previous No-Shows”, “Appointment Time”, “Age”).

Step 5: Deploy Prediction

Add a new field No_Show_Prediction__c on Appointment__c.

Display prediction on Patient 360 or Care Coordinator Console.

Build a Flow to:

If risk >70% → Send reminder SMS/email.

If risk >90% → Auto-notify Care Coordinator.

🔹 3. Use Case 2: Predict Medication Adherence Issues
Step 1: Define the Business Goal

👉 Predict if a patient will not adhere to prescribed medication.
Outcome field = Adherence_Flag__c (Boolean on MedicationAdherence__c custom object).

Step 2: Identify Data Source

Object: MedicationDispense or custom MedicationAdherence__c.

Predictor fields:

Patient Age, Chronic Conditions

Number of prescribed medications (polypharmacy)

Missed refills in last 6 months

Side effects reported

Social determinants (smoking, alcohol use, income)

Caregiver support indicator

Step 3: Build Prediction

Go to Einstein Prediction Builder → New Prediction.

Object = MedicationAdherence__c.

Field to predict = Adherence_Flag__c.

Related objects:

Patient__c

Prescription__c

CarePlan__c

Review suggested fields → keep only relevant predictors.

Step 4: Train & Validate

Use ~5,000–10,000 historical adherence records.

Validate accuracy with Confusion Matrix (True Positive, False Negative).

Step 5: Deploy

Add field Adherence_Risk__c (0–100 score) to Patient record.

Show in Care Management console.

Automate via Flow:

If risk >70% → Send SMS/Email reminders.

If risk >85% → Assign task to Care Manager.

🔹 4. Visual Flow Diagram (Conceptual)
Historical Data → Prediction Builder → AI Model → Risk Score on Record
        ↓                                   ↓
Appointment Data                   Medication Data
        ↓                                   ↓
No-Show Prediction %           Adherence Risk %
        ↓                                   ↓
Care Coordinator Alert        Patient Reminders

🔹 5. Case Study Example

Patient A

3 missed appointments in last 6 months

Morning appointments, travels 20km

Risk Score = 85% no-show

Action Taken:

Einstein flags patient → automated SMS + Care Manager follow-up → attendance improves.

🔹 6. Best Practices

✅ Ensure clean, labeled historical data (garbage in = garbage out).
✅ Remove personally identifiable fields like Name, Email (bias).
✅ Monitor model drift every 6–12 months.
✅ Combine Prediction with Einstein Next Best Action to recommend interventions.