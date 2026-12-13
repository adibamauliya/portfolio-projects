# Disaster Monitoring & Reporting Information System – BNPB (Capstone Project)

## Project Overview
Capstone design project to build a web-based information system that automates disaster situation monitoring and daily reporting for the Operations Control Center (Pusdalops) of Badan Nasional Penanggulangan Bencana (BNPB).

**Original title:** Perancangan Sistem Informasi untuk Otomasi Pemantauan dan Pelaporan Situasi Kebencanaan pada BNPB

## Status
🚧 **In Progress** – the web prototype is under development.

## Category
System Analysis & Design / Web Information System

## Year
2026

## Background
Pusdalops BNPB monitors disaster events 24/7 and compiles them into the *Laporan Harian Situasi Bencana* (Daily Disaster Situation Report). Interviews and workflow observation with the Pusdalops team showed that the process is still manual and fragmented:
- Information arrives scattered across WhatsApp groups, email, and online media in non-uniform formats.
- The same event is reported by many news portals, creating redundant data.
- Region hierarchy is often entered incorrectly (e.g., a sub-district placed under the wrong city/province).
- Complaints about aid/logistics are not separated from event reports.
- Logbook data is copied manually into the Word report, taking hours and continuing across shifts.

## Solution
A web-based information system that brings data collection, verification, and reporting into one workflow while keeping officers in control:
- **News ingestion** – scheduled, keyword-based collection of disaster news from legitimate open sources.
- **Deduplication** – groups similar news using text similarity and selects the most credible portal as the main reference.
- **Region validation** – matches locations hierarchically (sub-district → city/regency → province) using Kemendagri administrative master data.
- **Issue flagging** – marks news about aid and logistics complaints.
- **Tiered verification queue** – statuses *Pending → Confirmed Valid / Rejected (Hoax)*, with role- and region-based access for shift officers.
- **24-hour report cycle** – open, lock, and reopen daily reporting cycles.
- **One-click report generator** – exports verified events into Section A of the daily report in .docx and PDF format.
- **Audit trail** – records user activity and verification history.

## Methodology
- **Development approach:** Iterative prototyping
- **Requirement prioritization:** MoSCoW (Must, Should, Could, Won't Have)
- **Requirements standard:** ISO/IEC/IEEE 29148:2018
- **Data collection:** Structured interviews, workflow observation (walk-through), and review of logbooks and report templates provided by the partner
- **Modeling:** BPMN (As-Is & To-Be), UML (Use Case, Activity, Class Diagram), and ERD
- **Evaluation plan:** Functional & integration testing, User Acceptance Testing (UAT), task completion time, and System Usability Scale (SUS)

## My Role & Contribution
As the system analyst in a team of four, I was responsible for:
- Designing the **Use Case Diagram** covering three actors (Verification Officer, Report Officer, Administrator) and their interactions with the system, including the *extend* relationship for correcting event data and the *include* relationship for filtering events by report criteria.
- Designing the **Class Diagram** with 13 main classes (e.g., Pengguna, Peran, Wilayah, Kejadian, BeritaSumber, RiwayatVerifikasi, SiklusLaporan, Laporan, AuditLog), including attributes, methods, multiplicities, and the self-referencing region hierarchy.
- Contributing to requirements analysis and the project proposal.

## Key Deliverables

### Use Case Diagram
![Use Case Diagram](./Use_Case_Diagram_BNPB.png)

### Class Diagram
![Class Diagram](./Class_Diagram_BNPB.png)

## Tools & Technologies
- Visual Paradigm (UML modeling)
- BPMN, UML, ERD
- Web framework & database: _TBD_

## Team
- Abidah Fadhila Rahma
- Ardelia Elvina
- Seto Romie Dharmansyah
- Athallah Pandhu Nitisara

## Institution
S1 Sistem Informasi, Telkom University Jakarta

## Project Documentation
- `Use_Case_Diagram_BNPB.png`
- `Class_Diagram_BNPB.png`
