# Investigative Methodology

This page explains how the forensic investigation was conducted from beginning to end. It outlines the reasoning behind each major analytical step, the tools used, and how each category of evidence contributed to the overall findings. The purpose of documenting methodology is to ensure the investigation is transparent, repeatable, and grounded in accepted forensic practices.

Unlike the environment setup, which prepares the workstation, the investigative methodology describes *how* the evidence itself was examined and *why* each technique was selected. The workflow followed a structured sequence, beginning with low-impact metadata analysis and culminating in timeline reconstruction and final interpretation.

---

## 1. Guiding Principles of the Investigation

Throughout the investigation, the following foundational practices were applied:

- **Preserve Original Evidence:** No original file was altered. All analysis was performed on working copies stored within the `Forensics/Analysis` directory.
- **Least-Intrusive First:** Metadata, headers, and logs were inspected before opening or rendering documents.
- **Cross-Verification:** Evidence categories were compared against one another to identify correlations (e.g., timestamps, sender patterns, network activity).
- **Repeatability:** All commands, tools, and workflows were documented so another analyst could reproduce every result.
- **Timeline Cohesion:** Each piece of evidence was ultimately evaluated in the context of time-based relationships.

These principles ensured that the investigation was systematic, defensible, and grounded in digital forensics best practices.

---

## 2. PDF Metadata Analysis Methodology

Metadata analysis was the first analytical phase because it allows the examiner to extract meaningful information about a file *without opening it*. This reduces the risk of contamination and allows for early identification of suspicious indicators.

### Steps Taken

1. **Extracted Metadata Using ExifTool**  
   Metadata fields such as `Author`, `Creator`, `Producer`, `CreateDate`, and `ModifyDate` were exported.  
   This helped determine when the documents were generated and whether they were produced using typical employer-issued software.

    Example command:

        exiftool *.pdf

2. **Recorded Metadata Output**  
   Metadata outputs were saved as text files for later reference and comparison.

3. **Evaluated Consistency Across Documents**  
   The draft and final W-2 versions were compared to identify inconsistencies such as:  
   - Unusual modification times  
   - Mismatched software identifiers  
   - Evidence of local editing tools

### Why This Matters

Metadata anomalies often reveal document manipulation even when the content appears normal. In this case, the tight timing between creation and modification of the final W-2 suggested that it was regenerated locally rather than issued by an employer.

---

## 3. Draft vs. Final Document Comparison Methodology

After metadata extraction, the next step was a structured comparison of the draft vs. final W-2.

### Steps Taken

1. **Generated Full Metadata Dumps** for both the draft and final files.  
2. **Performed a Diff Comparison** to highlight what changed between the two versions.

    Example approach:

        diff draft_fullmeta.txt final_fullmeta.txt

3. **Documented Differences** including timestamp changes, software differences, and layout or structure variations.

### Why This Matters

When a final document appears significantly different from the draft and the metadata shows it was created locally, it strongly indicates fraud. This comparison validates whether the draft was legitimately replaced or if the final document was artificially created.

---

## 4. Email Header Analysis Methodology

Email headers were evaluated to determine whether communications associated with the mortgage application were authentic or fraudulent.

### Steps Taken

1. **Extracted Header Fields** such as:
   - From
   - To
   - Subject
   - Date
   - Message-ID
   - Sender domain

2. **Compared Legitimate vs. Suspicious Messages**  
   Legitimate lender emails served as a baseline for formatting, domain authenticity, and structure.  
   The fraudulent email deviated from this pattern, providing strong evidence of impersonation.

3. **Recorded Notes and Observations** for use in the final report.

### Why This Matters

Header analysis helps determine authenticity without relying on message content. Fraudulent emails often contain inconsistencies in domain names or formatting that become clear only when compared to legitimate correspondence.

---

## 5. Network Traffic Analysis Methodology

Network forensics was conducted using Wireshark to determine whether the workstation submitted the manipulated W-2.

### Steps Taken

1. **Loaded PCAP File into Wireshark** for visual inspection.  
2. **Filtered Traffic for HTTP POST Activity** relating to file uploads.  
3. **Identified Upload Destination and Timestamp.**

    Example filter:

        http.request.method == "POST"

4. **Correlated Upload Time** with metadata timestamps and email activity.

### Why This Matters

Network captures provide an objective record of activity on the machine. If a manipulated document was uploaded from the workstation, the PCAP will show it clearly—strengthening the case for intentional submission.

---

## 6. Tshark Structured Extraction Methodology

While Wireshark provides visual review, tshark was used for structured, machine-readable output.

### Steps Taken

1. **Extracted Timestamps, Source/Destination IPs, and URIs** from POST packets.  
2. **Exported the Results to CSV** to support analysis, documentation, and timeline construction.

    Example:

        tshark -r capture.pcap -T fields ...

3. **Validated the Output** against findings observed in Wireshark.

### Why This Matters

CSV output allows analysts to build timelines, compare entries, and quickly identify anomalies. Structured data also reduces human error.

---

## 7. SSH Authentication Log Review Methodology

System logs were analyzed to determine whether unauthorized access attempts occurred before or during the time of document manipulation.

### Steps Taken

1. **Reviewed `/var/log/auth.log`** for suspicious login attempts.
2. **Filtered Entries** for unusual IP addresses or repeated failures.
3. **Correlated Timestamps** with document modification and email activity.

### Why This Matters

Unauthorized login attempts—even when unsuccessful—can indicate someone probing the system before a fraudulent act. Their timing relative to other evidence strengthens the context of wrongdoing.

---

## 8. Timeline Construction Process

Once all evidence categories were examined independently, they were synthesized into a consolidated timeline.

### Steps Taken

1. **Extracted Relevant Timestamps** from metadata, emails, PCAP files, and logs.  
2. **Arranged Events Chronologically** to visualize relationships.  
3. **Identified Suspicious Sequences** such as:
   - Failed logins  
   - File creation  
   - Email transmission  
   - Upload activity  

### Why This Matters

Timelines help determine intent and behavior patterns. When multiple suspicious events occur within minutes, the likelihood of accidental or benign activity becomes extremely low.

---

## 9. Integration and Interpretation

All analysis results were brought together to support a unified conclusion. This phase did not generate new data but synthesized:

- Metadata anomalies  
- Email inconsistencies  
- Network activity  
- Log events  
- Timeline overlaps  

The goal was to understand the broader narrative created by the evidence.

This methodology ensures that conclusions are supported by multiple sources rather than a single artifact, increasing reliability and investigative strength.

---