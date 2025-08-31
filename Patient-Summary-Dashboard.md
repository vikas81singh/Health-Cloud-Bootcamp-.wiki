LWC: Patient Summary Dashboard
File 1: patientSummaryDashboard.html
<template>
    <lightning-card title="Patient 360 Summary" icon-name="standard:individual">
        <div class="slds-p-around_medium">

            <!-- Patient Summary Card -->
            <lightning-layout>
                <lightning-layout-item size="6" padding="around-small">
                    <div class="summary-card">
                        <h2 class="slds-text-heading_small">Patient Information</h2>
                        <p><b>Name:</b> {patient.Name}</p>
                        <p><b>Age:</b> {patient.Age__c}</p>
                        <p><b>Gender:</b> {patient.Gender__c}</p>
                        <p><b>Next Appointment:</b> {nextAppointment}</p>
                    </div>
                </lightning-layout-item>

                <lightning-layout-item size="6" padding="around-small">
                    <div class="summary-card">
                        <h2 class="slds-text-heading_small">Medical Overview</h2>
                        <p><b>Allergies:</b> {allergies}</p>
                        <p><b>Medications:</b> {medications}</p>
                        <p><b>Recent Vitals:</b> BP {latestVitals.BloodPressure__c}, HR {latestVitals.HeartRate__c}, Glucose {latestVitals.Glucose__c}</p>
                    </div>
                </lightning-layout-item>
            </lightning-layout>

            <!-- Vitals Chart -->
            <div class="chart-container">
                <h2 class="slds-text-heading_small">Vital Signs Trend</h2>
                <canvas class="chart" lwc:dom="manual"></canvas>
            </div>

            <!-- Risk Score Widget -->
            <div class="risk-widget slds-m-top_medium">
                <h2 class="slds-text-heading_small">Health Risk Score</h2>
                <lightning-progress-ring value={riskScore} size="large" variant={riskVariant}></lightning-progress-ring>
                <p class="slds-text-body_regular">Score: {riskScore}/100</p>
            </div>

        </div>
    </lightning-card>
</template>

File 2: patientSummaryDashboard.js
import { LightningElement, wire, track } from 'lwc';
import getPatientData from '@salesforce/apex/PatientSummaryController.getPatientData';
import ChartJS from '@salesforce/resourceUrl/ChartJs';
import { loadScript } from 'lightning/platformResourceLoader';

export default class PatientSummaryDashboard extends LightningElement {
    @track patient = {};
    @track allergies = '';
    @track medications = '';
    @track latestVitals = {};
    @track riskScore = 0;
    @track nextAppointment = '';

    chartInitialized = false;
    chart;

    @wire(getPatientData)
    wiredPatient({ error, data }) {
        if (data) {
            this.patient = data.patient;
            this.allergies = data.allergies;
            this.medications = data.medications;
            this.latestVitals = data.latestVitals;
            this.nextAppointment = data.nextAppointment;
            this.riskScore = data.riskScore;
            this.renderChart(data.vitalsHistory);
        } else if (error) {
            console.error('Error fetching patient data:', error);
        }
    }

    get riskVariant() {
        if(this.riskScore > 75) return 'warning';
        if(this.riskScore > 50) return 'base-autocomplete';
        return 'success';
    }

    renderedCallback() {
        if (this.chartInitialized) {
            return;
        }
        this.chartInitialized = true;
        loadScript(this, ChartJS)
            .then(() => {
                console.log('Chart.js loaded');
            })
            .catch(error => {
                console.error('Error loading Chart.js', error);
            });
    }

    renderChart(vitalsHistory) {
        if (!vitalsHistory || !this.template.querySelector('canvas')) return;

        const ctx = this.template.querySelector('canvas').getContext('2d');
        if(this.chart){
            this.chart.destroy();
        }
        this.chart = new window.Chart(ctx, {
            type: 'line',
            data: {
                labels: vitalsHistory.map(v => v.date),
                datasets: [
                    {
                        label: 'Blood Pressure',
                        borderColor: 'red',
                        data: vitalsHistory.map(v => v.BloodPressure__c)
                    },
                    {
                        label: 'Heart Rate',
                        borderColor: 'blue',
                        data: vitalsHistory.map(v => v.HeartRate__c)
                    },
                    {
                        label: 'Glucose',
                        borderColor: 'green',
                        data: vitalsHistory.map(v => v.Glucose__c)
                    }
                ]
            },
            options: {
                responsive: true,
                plugins: {
                    legend: { position: 'bottom' }
                }
            }
        });
    }
}

File 3: patientSummaryDashboard.css
.summary-card {
    border: 1px solid #d8dde6;
    padding: 1rem;
    border-radius: .5rem;
    background: #f9f9f9;
}
.chart-container {
    margin-top: 1.5rem;
}
.risk-widget {
    text-align: center;
}

File 4: Apex Controller (PatientSummaryController.cls)
public with sharing class PatientSummaryController {
    @AuraEnabled(cacheable=true)
    public static Map<String,Object> getPatientData() {
        Map<String,Object> response = new Map<String,Object>();

        // Sample: Fetch single patient (replace with logic)
        Patient__c p = [SELECT Id, Name, Age__c, Gender__c FROM Patient__c LIMIT 1];
        response.put('patient', p);

        // Allergies, Medications
        response.put('allergies', 'Penicillin, Peanuts');
        response.put('medications', 'Metformin, Atenolol');

        // Latest Vitals
        Vital__c latest = [SELECT BloodPressure__c, HeartRate__c, Glucose__c, CreatedDate 
                           FROM Vital__c WHERE Patient__c = :p.Id ORDER BY CreatedDate DESC LIMIT 1];
        response.put('latestVitals', latest);

        // Next Appointment
        Appointment__c appt = [SELECT AppointmentDate__c FROM Appointment__c WHERE Patient__c = :p.Id AND AppointmentDate__c > TODAY ORDER BY AppointmentDate__c ASC LIMIT 1];
        response.put('nextAppointment', appt != null ? String.valueOf(appt.AppointmentDate__c) : 'None');

        // Vital History
        List<Vital__c> history = [SELECT BloodPressure__c, HeartRate__c, Glucose__c, CreatedDate FROM Vital__c WHERE Patient__c = :p.Id ORDER BY CreatedDate ASC LIMIT 20];
        List<Map<String,Object>> vitalsHistory = new List<Map<String,Object>>();
        for(Vital__c v : history){
            vitalsHistory.add(new Map<String,Object>{
                'date' => String.valueOf(v.CreatedDate),
                'BloodPressure__c' => v.BloodPressure__c,
                'HeartRate__c' => v.HeartRate__c,
                'Glucose__c' => v.Glucose__c
            });
        }
        response.put('vitalsHistory', vitalsHistory);

        // Risk Score Calculation (dummy logic)
        Integer score = 30;
        if(latest.HeartRate__c > 100) score += 20;
        if(latest.BloodPressure__c > 140) score += 30;
        if(latest.Glucose__c > 150) score += 20;
        response.put('riskScore', score);

        return response;
    }
}

✅ Key Features

Patient Summary → quick demographic + medical overview.

Vitals Chart → line chart powered by Chart.js.

Risk Score Widget → Progress Ring with color-coded risk.

⚡ Pro Tip: For real Health Cloud use case, you’d fetch from standard objects like:

Patient__c (or Account if patient mapped as Person Account)

AllergyIntolerance

MedicationRequest

Observation (Vitals)

CarePlan / Encounter (Appointments)