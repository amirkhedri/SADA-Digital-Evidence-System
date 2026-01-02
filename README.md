# ⚖️ SADA: Digital Evidence Management System

**University:** University of Isfahan  
**Department:** Computer Engineering  
**Course:** System Analysis and Design  
**Advisor:** Dr. Mohammad Reza Sharbaf  

![System Status](https://img.shields.io/badge/System-Analysis%20%26%20Design-blue.svg)
![Architecture](https://img.shields.io/badge/Architecture-Client%20Server-orange.svg)
![Security](https://img.shields.io/badge/Security-Chain%20of%20Custody-red.svg)

## 📄 Executive Summary
**SADA** (System for Management of Digital Evidence) is a comprehensive software engineering project designed to modernize the judicial handling of digital evidence.

In the current legal landscape, the manual collection, transfer, and storage of digital evidence (hard drives, flash memory, logs) is prone to **latency**, **loss**, and **tampering**. SADA digitizes this entire lifecycle, ensuring a secure **Chain of Custody** from the moment evidence is seized by law enforcement to its presentation in court.

This repository contains the complete **Software Requirements Specification (SRS)**, **UML Modeling artifacts**, and **High-Fidelity UI Prototypes** for the proposed system.

---

## 🔍 Problem Statement & Solution

### The Challenge
* **Inefficiency:** Physical transfer of storage devices between police stations and courts takes days or weeks.
* **Security Risks:** Physical evidence can be damaged, lost, or tampered with during transit.
* **Lack of Transparency:** Citizens and lawyers often lack real-time visibility into the status of their evidence analysis.

### The SADA Solution
SADA proposes a centralized, secure cloud-based platform where:
1.  **Police** upload forensic images of evidence immediately upon seizure.
2.  **Judges** access evidence instantly for faster rulings.
3.  **Lawyers** view permitted evidence files remotely without visiting the court.
4.  **Citizens** track the status of their seized property.

---

## 👥 System Actors & Modules

The system is designed around four primary stakeholders, each with a dedicated portal (prototyped in this repo):

### 1. Police & Forensics Unit (`PoliceDisplayment4.html`)
The entry point for evidence into the system.
* **Responsibilities:**
    * **Digital Seizure:** Logging physical devices and uploading forensic images.
    * **Chain of Custody:** Tagging evidence with timestamps, location data, and officer ID.
    * **Case Management:** Linking evidence to specific criminal case numbers.
    * **Transfer Logs:** Documenting the physical movement of devices if required.

### 2. Judicial Branch / Judges (`JudicialOfficer.html`)
The primary consumers of the evidence.
* **Responsibilities:**
    * **Evidence Review:** Streaming or downloading forensic data for court hearings.
    * **Permission Control:** Granting or denying evidence access to defense attorneys.
    * **Verdict Issuance:** Logging judicial decisions directly linked to the evidence file.
    * **Archiving:** Sealing cases for long-term storage.

### 3. Legal Defense / Lawyers (`LawyerDisplayment.html`)
A secure access point for due process.
* **Responsibilities:**
    * **Discovery:** Viewing evidence files cleared by the judge.
    * **Request Filing:** Submitting formal requests for re-analysis or access to restricted files.
    * **Client Communication:** Secure messaging regarding case evidence.

### 4. Citizens / Claimants (`PeoplePortal.html`)
Transparency for the public.
* **Responsibilities:**
    * **Status Tracking:** Checking if seized electronics are ready for return.
    * **Case Lookups:** Viewing public court dates and general case status.
    * **Report Submission:** Uploading citizen-captured digital evidence (e.g., dashcam footage).

---

## 📐 System Analysis Artifacts (Documentation)

The `docs/` folder contains the detailed **83-page analysis document** (`SADAFinal3.pdf`), which covers:

### 1. Requirement Engineering
* **Functional Requirements:** Detailed breakdown of Login, Upload, Hashing (MD5/SHA256), Encryption, and Access Control features.
* **Non-Functional Requirements:** Specifications for System Availability (99.9%), Security (End-to-End Encryption), and Scalability.

### 2. UML Modeling
We utilized **draw.io** to model the system architecture:
* **Use Case Diagrams:** Visualizing actor interactions (e.g., "Upload Evidence" extends "Verify Hash").
* **Sequence Diagrams:** Mapping the chronological flow of messages between the User, Interface, and Database.
* **Activity Diagrams:** Flowcharts detailing complex logic like "Evidence Verification Protocol".
* **Class Diagrams:** Database schema design showing relationships between `Case`, `Evidence`, `User`, and `Log` entities.

---

## 💻 Technical Implementation Details

### Prototype Stack
The user interfaces are built with:
* **HTML5:** Semantic structure.
* **Tailwind CSS (CDN):** Modern, responsive styling for a professional "Government Dashboard" aesthetic.
* **JavaScript:** Handling modal logic (popups) and dynamic content switching.

### Analysis Tools
* **Modeling:** draw.io
* **Project Management:** Trello (Agile/Kanban workflow)
* **Documentation:** Microsoft Word & Canva

---

## 🚀 Usage Guide

This repository serves as both a **design reference** and a **frontend demo**.

1.  **Read the Analysis:**
    Open `docs/SADAFinal3.pdf` to understand the full engineering logic, database constraints, and security protocols designed for the system.

2.  **Test the Prototypes:**
    Navigate to the `prototypes/` folder and double-click any HTML file to launch the interface in your browser:
    * open `PoliceDisplayment4.html` to simulate an officer logging evidence.
    * open `JudicialOfficer.html` to simulate a judge reviewing a case.

---

## 🏆 Development Team (Group 9)

* **Amir Mohammad Khedri**
* **Sara Kharazi**
* **Fatemeh Rezaei**
* **Bita Rafieian**
* **Amirhossein Saleh**
* **Mohammad Sadra Khaleghi**

---
*© 2024 University of Isfahan - System Analysis and Design Project*