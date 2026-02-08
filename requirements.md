# DocsDwar AI Agent - Requirements Document

## 1. Overview

DocsDwar is a voice-first AI agent that acts as a "Digital Case Worker" to help citizens apply for government welfare schemes. The system addresses the "Application Barrier" by conducting interviews in local dialects, verifying eligibility, and generating ready-to-submit government forms.

## 2. Problem Statement

- **Digital Literacy Gap**: Citizens lack the skills to navigate complex English/Hindi government portals
- **Language Barriers**: Government forms use bureaucratic terminology unfamiliar to rural populations
- **Middleman Exploitation**: Citizens pay expensive fees for free government services
- **High Rejection Rates**: Incorrect data entry leads to application rejections
- **Processing Inefficiency**: Manual form filling takes 20+ minutes per application

## 3. User Stories

### 3.1 Primary Users (Citizens)

**US-1**: As a citizen who speaks only my local dialect, I want to apply for government schemes using voice commands in my native language, so that I don't need to rely on expensive middlemen.

**US-2**: As a beneficiary with limited literacy, I want the system to guide me through the application process with simple questions, so that I can provide all necessary information without confusion.

**US-3**: As an applicant, I want to know if I'm eligible for a scheme before submitting my application, so that I don't waste time on applications that will be rejected.

### 3.2 Secondary Users (CSC Agents/Government Workers)

**US-4**: As a Common Service Centre (CSC) agent, I want to receive pre-verified application packets, so that I can process applications in under 2 minutes instead of 20+ minutes.

**US-5**: As a government worker, I want applications to arrive in standardized formats with verified data, so that I can process them efficiently with fewer errors.

## 4. Functional Requirements

### 4.1 Voice Interview System

**FR-1.1**: The system SHALL conduct voice interviews in local dialects including Bhojpuri, Bengali, and other regional languages.

**FR-1.2**: The system SHALL use Amazon Bedrock Agents to perform gap-filling interviews, asking follow-up questions to complete missing information.

**FR-1.3**: The system SHALL capture user intent and eligibility data through natural conversation flow.

**FR-1.4**: The system SHALL handle colloquial expressions and map them to appropriate government terminology.

### 4.2 Identity Verification

**FR-2.1**: The system SHALL integrate with Amazon Textract for OCR-based document verification.

**FR-2.2**: The system SHALL verify identity documents including Aadhaar cards, ration cards, and income certificates.

**FR-2.3**: The system SHALL extract and validate key information from uploaded documents.

### 4.3 Eligibility Validation (Rejection Shield)

**FR-3.1**: The system SHALL pre-validate eligibility against government scheme rules before form generation.

**FR-3.2**: The system SHALL check age, income, caste, and other criteria against scheme requirements.

**FR-3.3**: The system SHALL prevent 90% of rejections due to eligibility mismatches.

**FR-3.4**: The system SHALL provide clear feedback when a user is ineligible, explaining the reasons.

### 4.4 Language Translation and Mapping

**FR-4.1**: The system SHALL translate colloquial terms to bureaucratic terminology (e.g., "Kaccha house" → "Non-concrete dwelling").

**FR-4.2**: The system SHALL maintain a comprehensive mapping database of rural expressions to government classifications.

**FR-4.3**: The system SHALL use LLM reasoning to handle previously unmapped colloquialisms.

### 4.5 Document Generation

**FR-5.1**: The system SHALL generate verified, ready-to-submit government PDF forms.

**FR-5.2**: The system SHALL create structured JSON payloads containing all application data.

**FR-5.3**: The system SHALL ensure generated documents comply with official government formats.

**FR-5.4**: The system SHALL create a "Verified Packet" containing both PDF and JSON formats.

### 4.6 CSC Integration

**FR-6.1**: The system SHALL provide a handoff mechanism to Common Service Centres.

**FR-6.2**: The system SHALL reduce CSC agent processing time from 20+ minutes to under 2 minutes.

**FR-6.3**: The system SHALL maintain audit trails for all generated applications.

## 5. Non-Functional Requirements

### 5.1 Performance

**NFR-1.1**: Voice recognition SHALL have 95%+ accuracy for supported dialects.

**NFR-1.2**: Document OCR SHALL process identity documents within 30 seconds.

**NFR-1.3**: Complete interview process SHALL take no more than 10 minutes per application.

**NFR-1.4**: System SHALL support concurrent interviews for up to 1000 users.

### 5.2 Reliability

**NFR-2.1**: System SHALL have 99.5% uptime during business hours (9 AM - 6 PM IST).

**NFR-2.2**: Data SHALL be backed up in real-time to prevent loss.

**NFR-2.3**: System SHALL gracefully handle network interruptions and resume interviews.

### 5.3 Security

**NFR-3.1**: All personal data SHALL be encrypted in transit and at rest.

**NFR-3.2**: System SHALL comply with Indian data protection regulations.

**NFR-3.3**: Document images SHALL be automatically deleted after processing.

**NFR-3.4**: Access logs SHALL be maintained for all system interactions.

### 5.4 Usability

**NFR-4.1**: Voice interface SHALL be intuitive for users with no digital literacy.

**NFR-4.2**: System SHALL provide audio feedback in the user's preferred dialect.

**NFR-4.3**: Error messages SHALL be clear and actionable in local languages.

### 5.5 Scalability

**NFR-5.1**: System SHALL scale to handle 10,000+ applications per day.

**NFR-5.2**: New dialects SHALL be addable without system downtime.

**NFR-5.3**: New government schemes SHALL be configurable through admin interface.

## 6. Acceptance Criteria

### 6.1 Voice Interview System (FR-1.x)

**AC-1.1**: GIVEN a user speaks in their local dialect, WHEN they complete the interview process, THEN all required information for the government scheme is captured accurately.

**AC-1.2**: GIVEN a user provides incomplete information, WHEN the system detects gaps, THEN it asks appropriate follow-up questions to complete the application.

**AC-1.3**: GIVEN colloquial expressions are used, WHEN the system processes them, THEN they are correctly mapped to government terminology with 95%+ accuracy.

### 6.2 Identity Verification (FR-2.x)

**AC-2.1**: GIVEN identity documents are uploaded, WHEN processed by OCR, THEN key information is extracted and validated within 30 seconds.

**AC-2.2**: GIVEN various document types (Aadhaar, ration card, income certificate), WHEN verified, THEN the system correctly identifies and extracts relevant data fields.

### 6.3 Eligibility Validation (FR-3.x)

**AC-3.1**: GIVEN a user's eligibility data, WHEN the system validates against scheme rules, THEN it correctly identifies eligible and ineligible applicants with 95%+ accuracy.

**AC-3.2**: GIVEN an ineligible applicant, WHEN the system processes their data, THEN it provides clear explanation of why they don't qualify and prevents form generation.

### 6.4 Language Translation and Mapping (FR-4.x)

**AC-4.1**: GIVEN colloquial terms in local dialects, WHEN the system processes them, THEN they are accurately mapped to appropriate government terminology.

**AC-4.2**: GIVEN previously unseen colloquialisms, WHEN processed by the LLM, THEN the system provides reasonable mappings that government workers can understand.

### 6.5 Document Generation (FR-5.x)

**AC-5.1**: GIVEN completed interview data, WHEN the system generates documents, THEN the PDF form is identical to official government formats.

**AC-5.2**: GIVEN generated documents, WHEN submitted to government portals, THEN they are accepted without format-related rejections.

**AC-5.3**: GIVEN application data, WHEN documents are generated, THEN both PDF and JSON formats are created in a verified packet.

### 6.6 CSC Integration (FR-6.x)

**AC-6.1**: GIVEN a completed application packet, WHEN handed off to CSC agents, THEN processing time is reduced to under 2 minutes.

**AC-6.2**: GIVEN the verified packet format, WHEN CSC agents receive it, THEN they can submit it directly without additional data entry.

**AC-6.3**: GIVEN system interactions, WHEN applications are processed, THEN complete audit trails are maintained for accountability.

## 7. Constraints and Assumptions

### 7.1 Technical Constraints

- Must integrate with Amazon Bedrock and Textract services
- Must support offline capability for areas with poor connectivity
- Must work on basic smartphones and feature phones

### 7.2 Regulatory Constraints

- Must comply with Indian government data protection laws
- Must maintain audit trails for government accountability
- Generated documents must match official formats exactly

### 7.3 Business Constraints

- Initial launch limited to 3-5 major government schemes
- Must be cost-effective compared to current middleman fees
- Requires partnerships with CSC network for distribution

### 7.4 Assumptions

- Users have access to basic mobile phones with voice capability
- CSC agents are willing to adopt new digital processes
- Government portals will accept properly formatted digital submissions
- Internet connectivity is available at CSC locations

## 8. Success Metrics

- **Rejection Rate Reduction**: Achieve 90% reduction in application rejections due to eligibility/format issues
- **Processing Time**: Reduce CSC processing time from 20+ minutes to under 2 minutes
- **User Adoption**: 10,000+ successful applications within first 6 months
- **Cost Savings**: 80% reduction in fees paid to middlemen
- **Accuracy**: 95%+ accuracy in voice recognition and data capture
- **Coverage**: Support for 5+ major regional dialects at launch

## 9. Out of Scope

- Direct integration with government backend systems (handled through CSC network)
- Payment processing for government fees
- Real-time status tracking of submitted applications
- Mobile app development (voice-first web interface only)
- Support for complex schemes requiring in-person verification