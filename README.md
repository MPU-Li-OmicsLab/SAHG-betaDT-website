# SAHG-βDT

## Purpose

SAHG-βDT is a browser-based, support-aware and safety-constrained decision-support tool designed to evaluate individualized β-lactam treatment strategies in critically ill patients. It integrates current antibacterial treatment information with longitudinal clinical measurements to generate policy recommendations for antibiotic continuation, de-escalation, or discontinuation.

The calculator evaluates six treatment actions (A0–A5) and may abstain from making a recommendation when the available clinical information, empirical support, or safety criteria are insufficient. Its outputs include estimated 72-hour broad-failure risks and supporting diagnostic information.

SAHG-βDT is intended for research and methodological evaluation of individualized antimicrobial treatment strategies.

## How to Use

The calculator follows a three-step workflow.

**1. Enter current patient information.**

Provide the clinical information required for the selected decision point, including:

- Decision time after β-lactam treatment initiation (24, 48, 72, 96, 120, 144, or 168 hours).
- Age, sex, and body weight.
- Current β-lactam Modified Antibiotic Spectrum Index (ASI).
- Number of active systemic antibacterials and β-lactams.
- Current anti-MRSA coverage and carbapenem exposure.
- Recent rescue or escalation treatment information, where applicable.

Ensure that the current treatment information is consistent with the corresponding treatment-exposure measurements in the uploaded timeline.

**2. Upload longitudinal ICU measurements.**

Prepare a CSV file containing the patient's available clinical measurements over time. The downloadable template (`templates/sahg_betadt_timeline_template.csv`) provides the required format and accepted clinical measurement names.

The required columns are:

| Column | Description |
|---|---|
| `time_from_t0_hours` | Measurement time relative to the start of the β-lactam treatment episode (t0), in hours. |
| `measurement` | Clinical measurement name, using the terminology provided in the template. |
| `value` | Numeric measurement value. |
| `unit_or_encoding` | Corresponding measurement unit or encoding. |

Only measurements available at or before the selected decision time should be included. The calculator supports a maximum 168-hour observation history, including up to 24 hours of pre-treatment history.

Not all measurements are required at every time point. Missing values should be left blank or omitted rather than replaced with estimated values or text placeholders. The input must contain at least eight observed measurement events and three distinct recognized variables. Duplicate measurements within the same one-hour time bin are not permitted.

Use the units and coding conventions specified in the downloadable template. For example, FiO₂ should be entered as a percentage (e.g., 40 for 40%), rather than as a fraction (0.40).

**3. Generate and interpret the recommendation.**

After completing the patient information and uploading a valid CSV file, select **Get SAHG-βDT recommendation**.

The calculator returns one of six treatment actions (A0–A5) or an abstention result. The output panel provides the selected action, confidence assessment, estimated 72-hour broad-failure risk, and relevant empirical-support and safety information.

A0 represents continuation of the current regimen, whereas A1–A4 represent different treatment modification or discontinuation strategies. A5 represents rescue or escalation-or-other treatment. Abstention indicates that the available evidence does not support issuing a recommendation under the specified policy criteria.

## Browser-Based Processing

All routine calculator operations are performed locally in the user's browser, including CSV parsing, data preprocessing, ONNX model inference, donor-support calculations, out-of-distribution assessment, and policy evaluation. The normal calculation workflow does not require a remote prediction API.

The initial calculation may take longer because the browser needs to download and initialize the model and supporting runtime files. Subsequent calculations within the same open page are generally faster.

## Important Considerations

SAHG-βDT is provided exclusively for research and methodological evaluation. It is not a substitute for clinical assessment or professional judgment and must not be used as an autonomous instruction to initiate, continue, narrow, discontinue, or escalate antimicrobial therapy.

Any output should be interpreted in the context of the patient's complete clinical condition, microbiological findings, infection diagnosis, source control, treatment indication, antimicrobial susceptibility, drug allergies, organ function, dosing requirements, and local antimicrobial-resistance patterns.

Do not enter patient names, medical-record numbers, dates of birth, addresses, or other directly identifying information into the public calculator.
