# Findings, Conclusion, and Recommendations

This page presents the complete interpretation of the evidence examined in this case. Each category of analysis—metadata, emails, network activity, and system logs—contributed unique information that was combined to form a comprehensive understanding of what occurred on the workstation. The findings here synthesize all prior documentation into a unified narrative, justify the investigative outcome, and provide guidance for preventing similar incidents in the future.

---

# 1. Findings

The investigation produced several important findings across the major categories of evidence.

---

## 1.1 Metadata Findings (PDF Documents)

Metadata extracted from the W-2 documents revealed clear discrepancies between the draft and the final file:

- The **draft W-2** displayed stable, consistent metadata with identical creation and modification times.
- The **final W-2** showed:
  - A creation timestamp of *1:07:11 PM*  
  - A modification timestamp of *1:09:52 PM*  
  - Both timestamps occurred on the workstation within minutes of each other.
- The software recorded in the metadata did not match employer-issued tools.
- The rapid creation–modification sequence suggested manual editing behavior.

**Interpretation:**  
The final W-2 was not issued by a legitimate employer. It was locally generated and modified, strongly indicating document tampering.

---

## 1.2 Findings from Draft vs. Final Comparison

A direct comparison between the draft and final PDFs revealed:

- Differences in the PDF authoring software  
- Changes in embedded metadata fields  
- Structural differences in the document properties  
- Embedded timestamps inconsistent with normal payroll document workflows  

These comparative discrepancies confirmed that the final version was not simply revised but *recreated and altered*.

**Interpretation:**  
The comparison validated that the final W-2 was modified intentionally and was not a legitimate update of the draft.

---

## 1.3 Email Header Findings

Examining the `.eml` files revealed:

- Legitimate lender emails originated from the correct domain and followed consistent formatting.
- The suspicious email:
  - Used an incorrect or misleading domain name
  - Showed structural irregularities not present in authentic messages
  - Had a timestamp of *1:12:27 PM*—just minutes after the PDF was modified
- The fraudulent email was consistent with impersonation.

**Interpretation:**  
The email did not come from the lender and appears to have been deliberately crafted to support the fraudulent submission.

---

## 1.4 Network Traffic Findings (PCAP)

The packet capture provided crucial supporting evidence:

- A POST request occurred at *1:15:34 PM*
- The upload contained a file consistent with the final W-2
- The destination was a local upload endpoint operating within the simulated environment
- The upload occurred shortly after the suspicious email and document modification

**Interpretation:**  
The workstation transmitted the modified W-2 to the portal, confirming that the file was actively submitted following its creation and alteration.

---

## 1.5 Tshark Data Extraction Findings

Structured extraction using tshark confirmed:

- The exact timestamp of the POST request  
- Source and destination information  
- The specific upload path used  
- Additional protocol metadata validating the Wireshark findings  

**Interpretation:**  
The tshark data supported the PCAP analysis and provided structured confirmation of the submission event.

---

## 1.6 SSH Authentication Log Findings

The authentication log revealed:

- Three failed login attempts from external IP `192.0.2.5`
- Attempts occurred between *12:54 PM* and *12:55 PM*, shortly before document manipulation began
- No successful access occurred
- Attempts stopped prior to the creation of the final W-2

**Interpretation:**  
Although unsuccessful, the attempts may indicate probing activity or an effort to compromise the workstation prior to the fraudulent actions. These events are suspicious given their timing but do not prove outside involvement.

---

# 2. Integrated Case Interpretation

When all evidence categories are considered together, a clear pattern emerges:

1. **Shortly before the document was created**, the system experienced repeated external login attempts.  
2. A **final W-2** was **created and modified locally** within a very short window.  
3. **Minutes later**, a **fraudulent email** mimicking the lender appeared.  
4. Shortly after that, the **modified W-2 was uploaded** through a POST request.  
5. No contradictory evidence exists to suggest these actions were accidental or benign.

The combined sequence of activity demonstrates a high level of coordination. The consistency between timestamps, metadata anomalies, email irregularities, and network activity suggests intentional document falsification and submission.

---

# 3. Conclusion

Based on all available evidence:

- The workstation user intentionally created and modified a fraudulent W-2 document.
- The document was deliberately submitted shortly after being altered.
- A fake email was produced to support or conceal the fraudulent submission.
- The failed SSH login attempts immediately preceding the activity add contextual suspicion but did not directly influence the document manipulation.
- All forensic indicators collectively point toward an intentional act of mortgage fraud.

The analysis clearly shows that the altered W-2 was not an error or accidental duplication but a deliberate attempt to falsify income information.

---

# 4. Recommendations

To reduce the likelihood of similar incidents occurring in a real organizational environment, the following recommendations are provided:

---

## 4.1 Authentication and Access Controls

- Implement **multi-factor authentication (MFA)** on all user accounts handling sensitive documents.
- Limit remote access pathways and review firewall rules to restrict exposure.
- Conduct periodic audits of failed authentication attempts.

**Reasoning:**  
Unauthorized login attempts are often early indicators of malicious behavior or reconnaissance.

---

## 4.2 Document Integrity Monitoring

- Track modifications to financial documents with automated alerting.
- Use digital signatures for payroll and tax documents to prevent tampering.
- Implement controlled access to sensitive file repositories.

**Reasoning:**  
Metadata manipulation can be detected quickly when version histories and signatures are enforced.

---

## 4.3 Network Monitoring Enhancements

- Enable logging for outbound uploads and POST requests.
- Deploy tools to inspect anomalous network flows.
- Regularly review packet captures for unusual submission patterns.

**Reasoning:**  
Network analysis provided critical evidence in this case, suggesting stronger monitoring would help detect similar activity earlier.

---

## 4.4 Email Verification & User Training

- Train users to recognize domain spoofing and inconsistent email formatting.
- Implement domain-based message authentication (DMARC, SPF, DKIM).
- Add alerts for unusual sender patterns.

**Reasoning:**  
The fraudulent email played a key role in concealing the manipulated document.

---

## 4.5 System Hardening & Incident Response

- Enforce strong password policies.
- Use intrusion detection on authentication logs.
- Document and rehearse incident response procedures.

**Reasoning:**  
System logs revealed probing activity that warrants quicker detection and response mechanisms.

---

# Overall Project Conclusion

The investigation demonstrated how a structured digital forensics process can uncover, validate, and interpret evidence of intentional document manipulation within a mortgage application workflow. Through careful environment preparation, integrity verification, and systematic analysis of metadata, email headers, network activity, and system logs, the investigation revealed a coherent pattern of fraudulent behavior originating from the workstation. By integrating results across multiple evidence categories and reconstructing a precise timeline of events, the project showcased how forensic tools and methodologies can be used to expose falsified documents, detect impersonation attempts, and trace user actions. This case study not only confirmed the presence of mortgage-related fraud but also highlighted the importance of strong access controls, monitoring practices, and verification procedures in preventing similar incidents. Overall, the project provided a complete end-to-end demonstration of digital forensics principles applied in a realistic investigative scenario.
