# Sentinel AI
### AI-Powered Immigration Compliance & Risk Management Platform

**Detect Early. Act Proactively. Stay Compliant.**

Sentinel AI is an AI-powered immigration compliance platform built on the ServiceNow ecosystem to help educational institutions manage international student compliance more efficiently.

The platform helps identify potential immigration compliance risks, analyze student documentation, automate risk assessment, and empower international student advisors with actionable insights. Its primary objective is to move institutions from reactive compliance management to proactive risk prevention.

---

## The Problem

International student advisors handle complex immigration compliance responsibilities, including:

- Verifying passports, visas, and other immigration documents.
- Monitoring important document details and expiration dates.
- Identifying potential compliance risks.
- Communicating important updates to students.
- Managing student cases and advisor interventions.

Traditional manual processes can make it difficult to identify potential issues early and coordinate timely interventions.

## Our Solution

Sentinel AI brings document intelligence, AI-powered risk analysis, workflow automation, and centralized case management together in one platform.

Instead of simply reporting compliance issues after they occur, Sentinel AI helps surface potential warning signals so advisors can take action before situations escalate.

## Key Features

### 1. AI-Powered Document Intelligence
- Extracts information from passport and visa documents using Azure AI Document Intelligence.
- Processes extracted information into structured data.
- Supports document information verification and compliance assessment.

### 2. Intelligent Risk Assessment
- Uses Groq-powered Llama 3.1 for AI-driven classification and risk analysis.
- Evaluates extracted student information to identify potential compliance concerns.
- Generates structured risk insights to support advisor decisions.

### 3. Automated Compliance Workflows
- Integrates ServiceNow Flow Designer and platform capabilities.
- Automates relevant case management and notification workflows.
- Helps streamline advisor follow-ups and intervention processes.

### 4. Advisor Command Center
- Centralized dashboard for managing international student compliance cases.
- Provides visibility into student information, risk assessments, and case statuses.
- Helps advisors prioritize cases requiring attention.

### 5. Multilingual Communication
- Google Translate API integration for multilingual communication.
- Twilio integration for SMS and WhatsApp notifications.
- Helps improve communication between students and advisors.

### 6. SEVIS Integration Demonstration
- Includes a simulated SEVIS endpoint to demonstrate how external student information systems could integrate with the platform.
- Supports the demonstration of data exchange and compliance workflows.

---

## System Architecture

The solution combines ServiceNow's workflow automation capabilities with external AI and communication services.

```mermaid
flowchart TD
    A[Student / Advisor Portal] --> B[ServiceNow Platform]
    B --> C[Document Processing]
    C --> D[Azure AI Document Intelligence]
    D --> E[Structured Extracted Data]
    E --> F[Groq - Llama 3.1]
    F --> G[AI Risk Assessment]
    G --> H[ServiceNow Case Management]
    H --> I[Advisor Command Center]
    H --> J[Twilio SMS / WhatsApp]
    H --> K[Google Translate API]
    B <--> L[Simulated SEVIS Endpoint]
```

## Technology Stack

| Component | Technology |
|---|---|
| Core Platform | ServiceNow |
| Workflow Automation | ServiceNow Flow Designer |
| Document Intelligence | Azure AI Document Intelligence |
| AI Analysis | Groq API – Llama 3.1 |
| Communication | Twilio SMS / WhatsApp |
| Translation | Google Translate API |
| External Integration | REST APIs |
| Compliance Data Integration | Simulated SEVIS Endpoint |

## How It Works

1. **Student Data Submission:** Student information and immigration documents enter the platform.
2. **Document Intelligence:** Azure AI Document Intelligence extracts relevant information from uploaded documents.
3. **AI Analysis:** Extracted information is passed to the AI analysis layer for classification and potential risk assessment.
4. **Risk Identification:** The platform generates structured insights to highlight potential compliance concerns.
5. **Advisor Intervention:** Relevant cases and risk information are made available through the advisor command center.
6. **Automated Communication:** Integrated communication services support student notifications and follow-ups.

## Project Demonstration

Watch Sentinel AI in action:

[▶ Watch the Sentinel AI Demo Video](https://drive.google.com/file/d/1BSvgddKz9mBffvUbqdk1hwLj0u1P6rOQ/view?usp=drive_link)

The demonstration showcases the platform's key features, AI-powered document processing, risk assessment, and advisor workflows.

## Why Sentinel AI?

Most traditional approaches focus on identifying and addressing compliance problems after they have occurred.

Sentinel AI follows a different philosophy:

**Detect → Analyze → Alert → Intervene**

By bringing AI-powered analysis and workflow automation together, Sentinel AI aims to help institutions identify potential risks earlier and make more informed compliance decisions.

## Important Disclaimer

Sentinel AI is a hackathon-developed prototype intended to demonstrate AI-assisted immigration compliance workflows.

- It does not replace official immigration authorities or legal advisors.
- AI-generated risk assessments are decision-support insights, not definitive legal determinations.
- The SEVIS integration is simulated and does not represent a live connection to the official SEVIS system.
- Actual immigration compliance decisions must be verified through appropriate official sources and qualified institutional personnel.

## Project Background

**HackNow 2026 — ServiceNow × Deloitte**

Sentinel AI was developed as part of HackNow 2026, progressing through multiple selection stages:

- Selected among the Top 100 students from Parul University.
- Advanced to the Top 50 after presenting the proposed solution.
- Developed the solution on the ServiceNow platform.
- Selected among the Top 5 teams across India after the project demonstration, video, and presentation.
- Recognized as an **AI Innovation Winner**.

---

**Built with ServiceNow, AI, and a proactive approach to immigration compliance.**

*Sentinel AI — Because preventing a compliance issue is better than reporting one.*
