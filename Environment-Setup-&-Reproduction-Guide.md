# Environment Setup & Reproduction Guide

This page documents the complete setup and configuration of the forensic virtual machine used in this investigation. The goal is to ensure that any other analyst can recreate the environment from scratch and obtain identical results. A reproducible setup is essential in digital forensics because conclusions must be repeatable and independently verifiable.

The guide outlines the installation of the Ubuntu 24.04 forensic workstation, required tools, folder structure, and instructions for importing the evidence package. By following the steps below, a second analyst would be able to recreate the same controlled environment and perform the same analyses carried out in this case.

---

## 1. Virtual Machine Creation

A clean forensic environment was required to ensure isolation from host systems and prevent accidental modification of evidence. The Ubuntu 24.04 VM was chosen due to its stability, security features, and compatibility with the tools used.

**Steps Completed:**

1. A new Ubuntu 24.04 virtual machine was created in VirtualBox.  
2. System specifications were configured (memory, storage, processors).  
3. The VM was booted and verified to be functioning properly.  
4. A baseline snapshot labeled “Clean State” was taken immediately after installation.

The clean snapshot ensures all analysis begins from a consistent, verifiable starting point.

---

## 2. Required Tool Installation

Several forensic and system tools were installed to support metadata analysis, email header inspection, network examination, and log review. All tools were installed directly inside the VM.

**Installed Tools Included:**

- Wireshark  
- tshark  
- ExifTool  
- PHP  
- Git  
- Standard Linux utilities (grep, less, stat, sha256sum)

Tools were installed using:

    sudo apt update
    sudo apt install -y wireshark tshark exiftool php git curl wget unzip zip

Wireshark permissions were configured to allow packet capture without requiring root access.

---

## 3. Forensic Directory Structure

To maintain consistency and separation of materials, a dedicated folder structure was created:

    ~/Documents/MortgageApps/     - All PDF evidence
    ~/Documents/Emails/           - Legitimate and suspicious .eml files
    ~/Forensics/Logs/             - Hash manifests, chain of custody, status reports
    ~/Forensics/Analysis/         - Metadata dumps, header extracts, PCAP data
    ~/Portal/                     - Local loan portal for upload simulation

This structure supports reliable storage and prevents accidental modification of original evidence.

---

## 4. Evidence Import Procedure

The evidence package (`mortgage_lab_files.zip`) was imported via the VirtualBox shared folder **sf_DF**.

**Import Steps:**

1. Copy the ZIP into the VM:

        cp /media/sf_DF/mortgage_lab_files.zip ~/

2. Extract the ZIP:

        unzip mortgage_lab_files.zip -d mortgage_lab_files

3. Move evidence into place:

        cp mortgage_lab_files/*.pdf ~/Documents/MortgageApps/
        cp mortgage_lab_files/*.eml ~/Documents/Emails/

4. Move the portal folder:

        cp -r mortgage_lab_files/lender_portal ~/Portal/

These steps ensured evidence was placed correctly before hashing.

---

## 5. Integrity Verification Setup

Immediately after organizing the evidence, hashes were generated for **all PDFs** and **all emails**, with each category logged separately before being combined into a master manifest. This preserves a defensible record of file integrity from the moment of intake.

**5.1 Hash PDFs**

    cd ~/Documents/MortgageApps
    sha256sum *.pdf | tee ~/Forensics/Logs/pdf_hashes.sha256

**5.2 Hash Emails**

    cd ~/Documents/Emails
    sha256sum *.eml | tee ~/Forensics/Logs/email_hashes.sha256

**5.3 Combine Both Hash Logs Into One Manifest**

    cat ~/Forensics/Logs/pdf_hashes.sha256 \
    ~/Forensics/Logs/email_hashes.sha256 \
    > ~/Forensics/Logs/evidence_hash_manifest.txt

The final manifest contains all hash values in chronological order and serves as the authoritative reference for verifying that no evidence files were altered during analysis.

---

## 6. Reproducibility Notes

Any analyst recreating this environment should follow the same steps in the same order:

- Install Ubuntu 24.04  
- Take a clean baseline snapshot  
- Install identical forensic tools  
- Recreate the same directory structure  
- Import evidence before opening or viewing any files  
- Generate PDF and email hashes separately  
- Combine logs into a master manifest  

This ensures reliable, defensible, and repeatable findings.

---

## Status

Environment setup is complete. The workstation is fully prepared for metadata, email, network, and log analysis.

