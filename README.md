# DocsDwar AI Agent

## 📌 Overview
**DocsDwar** is a **voice-first AI agent** that acts as a Digital Case Worker for citizens applying to government welfare schemes. It eliminates language, literacy, and procedural barriers by conducting natural voice interviews in local dialects, validating eligibility, and generating **verified, ready-to-submit government application packets**.
The platform is designed to drastically reduce application rejections, middleman dependency, and processing time at Common Service Centres (CSCs).

## 🚀 Key Objectives
  - Enable **voice-based applications** in regional dialects
  - Prevent **eligibility-based rejections before submission**
  - Generate **officially compliant PDF + JSON application packets**
  - Reduce CSC processing time from **20+ minutes to under 2 minutes**
  - Ensure compliance with **Indian data protection regulations**

## 📑 Table of Contents

  1. Architecture Overview
  2. Core Features
  3. End-to-End Data Flow
  4. Functional Requirements
  5. Non-Functional Requirements
  6. Security & Compliance
  7. Scalability & Performance
  8. Deployment & DevOps
  9. Success Metrics
      
## 🏗 Architecture Overview

DocsDwar is built on a **serverless, AWS-native architecture** with Amazon Bedrock Agents orchestrating conversational intelligence.

### High-Level Flow

The system integrates voice, text, and document processing into a single conversational workflow.

## ✨ Core Features

### 🎙 Voice-First Interview System

  - Conversational interviews in **local dialects** (e.g., Bhojpuri, Bengali)
  - Intelligent **gap-filling questions** for missing data
  - Context preservation across sessions
  - Colloquial-to-bureaucratic language mapping

### 🛂 Identity & Document Verification

  - OCR-based extraction from Aadhaar, ration cards, income certificates, etc.
  - Automated validation and correction of common OCR errors
  - Secure, temporary document storage

### 🛡 Eligibility Validation (Rejection Shield)

  - Pre-validation against scheme rules (age, income, caste, geography)
  - Prevents generation of ineligible applications
  - Clear, explainable feedback for rejected cases

### 📄 Automated Document Generation
 
  - Coordinate-accurate mapping onto **official government PDF forms**
  - Generates a **Verified Packet**:
    - Government-compliant PDF
    - Structured JSON payload
  - Automated completeness and accuracy checks

### 🏢 CSC Integration

  - Standardized handoff format for CSC agents
  - Token-secured APIs
  - Full audit trail for accountability

## 🔄 End-to-End User Journey

  1. User initiates conversation via voice
  2. System identifies desired government scheme
  3. AI conducts structured interview
  4. User uploads required documents
  5. OCR extracts and validates data
  6. Eligibility rules are evaluated
  7. Official PDF forms are generated
  8. Documents are verified for accuracy
  9. Verified Packet is created
  10. Packet is handed off to CSC

## ✅ Functional Requirements (Highlights)

  - Voice interviews in regional dialects
  - OCR-based identity verification
  - Pre-submission eligibility validation
  - Colloquial language translation
  - Government-format PDF generation
  - CSC-ready verified packet delivery

(See full requirement coverage in source document) 

## ⚙ Non-Functional Requirements

### Performance

  - ≥95% voice recognition accuracy
  - OCR processing ≤30 seconds
  - End-to-end interview ≤10 minutes
  - 1,000+ concurrent users supported

### Reliability

  - 99.5% uptime during business hours
  - Graceful recovery from interruptions

### Usability

  - Designed for users with **no digital literacy**
  - Audio feedback in preferred dialect
  - Clear, actionable error messages

## 🔐 Security & Compliance

  - End-to-end encryption (in transit & at rest)
  - Automatic deletion of sensitive documents
  - Role-based access control
  - Full audit logging
  - Data localization within India
  - Consent-driven data processing

## 📈 Scalability & Performance

  - Auto-scaling serverless components
  - Supports **10,000+ applications/day**
  - Easy onboarding of new dialects and schemes
  - Configuration-driven rule and template management

## 🛠 Deployment & DevOps

  - Infrastructure-as-Code (IaC)
  - CI/CD pipeline with automated testing
  - Performance, security, and compliance checks
  - Continuous monitoring and analytics

## 📊 Success Metrics

  - **90% reduction** in application rejections
  - **<2 minutes** CSC processing time
  - **10,000+ applications** in first 6 months
  - **80% reduction** in middleman fees
  - ≥95% accuracy in voice and data capture

## 📄 License

License details to be defined.
