# Chain of Custody & Evidence Intake

This page documents how the evidence for this investigation was received, verified, preserved, and prepared for analysis. Maintaining a reliable chain of custody is essential in any forensic case because it ensures that all findings can be trusted, reproduced, and defended as authentic. This project followed strict evidence-handling procedures to prevent accidental modification, confirm integrity, and create a clear record of each step in acquisition.

---

## Evidence Intake Summary

The initial evidence package arrived as a compressed ZIP file containing the documents, emails, and network capture used throughout the investigation. The analyst imported the ZIP file into the forensic workstation immediately after setting up the controlled environment. Once imported, all items were placed into structured directories inside the VM to isolate them from system files and to ensure they were handled consistently.

The evidence package included:

- Multiple W-2 PDF files, including a draft and final version of the same document  
- Legitimate lender email messages in `.eml` format  
- A fraudulent or suspicious email  
- A PCAP file containing captured upload activity  
- Excerpts from the workstation’s authentication logs  
- Supporting documentation for investigation setup

No evidence was opened, viewed, or processed prior to hashing.

---

## Integrity Verification

To preserve evidentiary reliability, cryptographic hashes were generated immediately after intake. The analyst used `sha256sum` on all imported files to create a tamper-evident record. These hashes serve as the baseline values against which all future copies and derived artifacts can be compared.

The following steps were completed:

1. Navigated to the directories containing PDFs and EML files  
2. Generated SHA-256 hashes for each file  
3. Stored the output in a dedicated integrity log  
4. Combined all hash outputs into a single manifest for easier cross-verification  
5. Preserved the manifest in the forensic logs directory

This ensured that the investigation proceeded with complete transparency and that any future changes—intentional or accidental—would be detectable.

---

## Chain of Custody Documentation

A formal chain of custody log was drafted to document when the evidence was received, how it was handled, and where it was stored. This document records:

- The date and time the evidence package was imported  
- The account and workstation that performed the acquisition  
- How files were transferred into the VM  
- Where the files were placed in the directory structure  
- The creation of the integrity logs  
- Notes affirming that no originals were modified during analysis  

Each update to the chain of custody reflects a specific and traceable action. Throughout the investigation, the originals remained untouched, and all analysis was conducted only on working copies.

---

## Evidence Storage Structure

To maintain consistency and separation of materials, all items were stored in a predefined directory structure:

- `~/Documents/MortgageApps/` — All W-2 PDFs  
- `~/Documents/Emails/` — Legitimate lender emails and the suspicious message  
- `~/Forensics/Logs/` — Hash manifests, chain of custody log, status reports  
- `~/Forensics/Analysis/` — Metadata dumps, email header extracts, network outputs  

This structure ensured that every piece of evidence was easy to locate, properly categorized, and isolated from unrelated system activity.

---

## Reproduction Notes

These procedures were designed so another analyst could repeat the evidence intake process exactly:

- Use the same file paths  
- Use the same hashing commands  
- Maintain the same directory structure  
- Avoid altering any original evidence files  
- Store copies of working materials only in the `Forensics/Analysis` directory  

The combination of logs, hashes, and detailed notes ensures that the integrity of the evidence can be validated at any time.

---

## Status

Evidence intake and verification are **complete**, and the environment is ready for metadata, email, network, and log analysis. All evidence was preserved according to forensic best practices, ensuring a defensible and reproducible foundation for the investigation.
