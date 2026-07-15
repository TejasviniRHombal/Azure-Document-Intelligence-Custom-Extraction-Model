# Azure AI Document Intelligence – Custom Extraction Model

A custom document extraction project using **Azure AI Document Intelligence** to automatically extract structured information from standardized incident report documents. This project demonstrates the complete workflow of creating, training, and testing a **Neural Custom Extraction Model** using Azure AI Document Intelligence Studio.

---

## Project Overview

Document processing is a common requirement in many organizations where information is stored in forms, reports, invoices, or other documents. Manually extracting this information is time-consuming and prone to errors.

This project uses **Azure AI Document Intelligence** to build a **Custom Extraction Model** capable of automatically identifying and extracting predefined fields from standardized incident reports.

---

## Objectives

- Create an Azure AI Document Intelligence resource.
- Develop a Custom Extraction project.
- Upload standardized incident report documents.
- Define custom extraction fields.
- Label training documents.
- Train a Neural Custom Extraction Model.
- Test the trained model on unseen documents.
- Extract structured information automatically.

---

## Technologies Used

- Microsoft Azure
- Azure AI Document Intelligence
- Azure AI Document Intelligence Studio
- Azure Blob Storage
- Neural Custom Extraction Model

---

## Documents Used

The training dataset consists of standardized incident report documents containing sample (non-sensitive) information.

Example fields extracted:

- Case Number
- Incident Date
- Officer Name
- Threat Category
- Location
- Reporting Person
- Incident Description
- Evidence Attached
- Status
- Priority
- Signature
- Report Date

---

## Project Structure

```
Azure-Document-Intelligence-Custom-Extraction/
│
├── README.md
│
├── Report/
│   └── Azure_AI_Document_Intelligence_Custom_Extraction_Model_Report.pdf
│
├── Screenshots/
│   ├── 01_Azure_Portal.png
│   ├── 02_Create_Resource.png
│   ├── 03_Document_Intelligence_Studio.png
│   ├── 04_Create_Project.png
│   ├── 05_Upload_Documents.png
│   ├── 06_Label_Data.png
│   ├── 07_Train_Model.png
│   ├── 08_Model_Succeeded.png
│   ├── 09_Test_Model.png
│   └── 10_Extracted_Output.png
│
├── Sample_Incident_Reports/
│   ├── Sample_Incident_Report_Fake_Data.pdf
│   ├── Sample_Incident_Report_Fake_Data_2.pdf
│   └── Sample_Incident_Report_Fake_Data_3.pdf
```

---

## Implementation Workflow

1. Create an Azure AI Document Intelligence resource.
2. Open Azure AI Document Intelligence Studio.
3. Create a Custom Extraction project.
4. Upload sample incident report documents.
5. Create custom extraction fields.
6. Label all training documents.
7. Train the Neural Custom Extraction Model.
8. Test the model using a new incident report.
9. Review the extracted structured data.

---

## Screenshots

The **Screenshots** folder contains the complete implementation process, including:

- Azure Portal
- Resource Creation
- Document Intelligence Studio
- Project Creation
- Document Upload
- Field Labeling
- Model Training
- Successful Model Creation
- Model Testing
- Extraction Results

---

## Project Report

A detailed implementation report with screenshots and explanations is available in:

```
Report/
└── Azure_AI_Document_Intelligence_Custom_Extraction_Model_Report.pdf
```

---

## Expected Output

The trained model extracts the following information automatically:

| Field | Description |
|--------|-------------|
| Case Number | Unique incident identifier |
| Incident Date | Date of the incident |
| Officer Name | Reporting officer |
| Threat Category | Type of incident |
| Location | Incident location |
| Reporting Person | Person reporting the incident |
| Incident Description | Summary of the incident |
| Evidence Attached | Supporting evidence |
| Status | Current case status |
| Priority | Incident priority |
| Signature | Officer signature |
| Report Date | Date the report was prepared |

---

## Applications

- Law Enforcement
- Incident Management
- Insurance Claim Processing
- Government Documentation
- Enterprise Document Automation
- Compliance and Audit Systems

---

## Learning Outcomes

Through this project, the following concepts were explored:

- Azure AI Document Intelligence
- Custom Document Extraction
- Document Labeling
- Neural Model Training
- Intelligent Document Processing
- Structured Data Extraction
- Azure Cloud Services

---

## Note

This project is developed for educational and demonstration purposes. All incident reports included in this repository contain **sample (fictional) data** and are intended solely for illustrating custom document extraction using Azure AI Document Intelligence.

---

## Author

**Tejasvini R Hombal**
