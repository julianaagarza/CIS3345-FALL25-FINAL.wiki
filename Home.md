# Mortgage Fraud Digital Forensics Investigation  
## Case Overview & Documentation Index  

---

## Case Summary  
This project centers on a simulated mortgage fraud investigation examining whether a W-2 document submitted during a loan application process was altered prior to being uploaded from the loan officer’s workstation. Concerns were raised when the lender identified inconsistencies in the final W-2’s metadata and timing, prompting a full digital forensic review. All investigative work occurred inside a controlled Ubuntu 24.04 virtual machine to preserve evidence integrity and allow the entire workflow to be replicated. Two team members collaborated on the investigation, with one specializing in environment setup and documentation and the other performing detailed technical analyses across multiple evidence types.

---

## Scenario Background  
A mortgage lender noticed discrepancies between a borrower’s W-2 draft and the final version that was submitted through the internal loan-processing workflow. The final W-2 showed a creation and modification timeline inconsistent with employer-issued documentation and appeared to have been generated locally on the workstation. Shortly after this modification, a suspicious email—intended to resemble official lender communication—appeared and was inconsistent with legitimate messages. Network evidence captured a POST upload event minutes after the modification, and SSH logs revealed failed login attempts shortly before document activity began.  

The goal of this investigation was to determine whether the workstation was used to intentionally alter and submit a fraudulent W-2 and to examine how the different sources of digital evidence connected to this behavior.

---

## Scope of Documentation  
This Wiki contains the complete set of investigative documentation for the case. Each page provides detailed explanations, procedures, and interpretations to ensure full reproducibility and transparency. The following components are included:

- Evidence handling steps from intake through verification  
- Full instructions for reconstructing the forensic environment  
- Detailed investigative methodology for each type of analysis  
- Metadata and document comparison findings  
- Email header examination and authenticity assessment  
- Network traffic review and identification of upload activity  
- SSH log review and suspicious access correlation  
- Chronological timeline combining all evidence sources  
- Final findings, conclusions, and recommendations for future controls  

No original evidence files (PDFs, emails, PCAPs, log files) are stored in the repository.  
Descriptions reference evidence without exposing sensitive content.

---

## Table of Contents  

1. **Chain of Custody & Evidence Intake**  
   Documentation of evidence receipt, hash verification, and preservation workflow.

2. **Environment Setup & Reproduction Guide**  
   Step-by-step VM setup instructions, forensic folder structure, required tools, and configuration details.

3. **Investigative Methodology**  
   Overview of how each evidence category was analyzed and why each step matters.

4. **Metadata Analysis (W-2 Documents)**  
   Detailed findings from ExifTool extractions and draft-versus-final comparison.

5. **Email Header Analysis**  
   Review of email authenticity, domain mismatches, timestamps, and structural anomalies.

6. **Network Traffic Analysis (PCAP)**  
   Interpretation of captured upload activity and correlation to document modification times.

7. **SSH Authentication Log Analysis**  
   Examination of failed login attempts and their relevance to the sequence of events.

8. **Consolidated Timeline of Events**  
   Chronological reconstruction aligning metadata, emails, network activity, and log data.

9. **Findings, Conclusion, and Recommendations**  
   Final interpretation tying all evidence together and actionable recommendations for organizational controls.

---

## Team
- **Juliana Garza:** Lead Forensic Documentation & Environment Specialist
- **Jaime Knott:** Forensic Analysis Specialist