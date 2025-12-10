# Consolidated Timeline of Events

This page presents a unified timeline of all relevant events uncovered during the investigation. By aligning metadata timestamps, email activity, network uploads, and authentication log entries, the full sequence of activity on the workstation becomes clear. Creating a consolidated timeline is a critical step in digital forensics because it reveals relationships between evidence sources and helps determine whether actions were coordinated or incidental.

The timestamps below reflect the evidence imported into the forensic environment and the outputs recorded during analysis. All times occur on December 3rd, 2025, unless otherwise noted.

---

## 1. Purpose of the Timeline

A timeline allows investigators to:

- Identify patterns or sequences of suspicious behavior  
- Determine whether multiple independent events are actually connected  
- Evaluate intent by reviewing the closeness of related activities  
- Compare user actions against potential unauthorized access  
- Strengthen findings by correlating evidence across categories  

This consolidated sequence helped validate whether the altered W-2 file, the suspicious email, and the upload event were related.

---

## 2. Chronological Event Breakdown

Below is a detailed breakdown of all relevant activity in the order it occurred:

### **12:54:01 PM — Failed SSH Login Attempt**
An external IP address (`192.0.2.5`) attempted to access the workstation.  
Although unsuccessful, this indicates probing or attempted intrusion.  
Source: `/var/log/auth.log`

---

### **12:54:15 PM — Second Failed SSH Login Attempt**
A second attempt from the same external IP occurred just seconds later.  
Such repeated attempts may suggest password guessing or credential testing.

---

### **12:55:02 PM — Third Failed SSH Login Attempt**
A final failed attempt occurred shortly before document manipulation began.  
No successful access was recorded, but the timing is noteworthy.

---

### **1:07:11 PM — Creation of Final W-2 Document**
`W2_JDoe_final.pdf` was first generated on the workstation.  
Metadata attributes indicate local document creation using non-employer software.  
Source: ExifTool metadata dump

---

### **1:09:52 PM — Modification of Final W-2 Document**
The same PDF shows a modification timestamp just minutes after creation.  
This suggests rapid editing, consistent with manual alteration.  
Source: ExifTool metadata dump

---

### **1:12:27 PM — Suspicious Email Sent**
A fraudulent email, appearing to mimic the mortgage lender, was created or transmitted.  
Header analysis revealed:  
- Incorrect sending domain  
- Formatting inconsistencies  
- Timestamp alignment with other activity  
Source: `.eml` header review

---

### **1:15:34 PM — File Upload via HTTP POST**
Network packet capture revealed a POST request submitting a PDF file through a local upload endpoint.  
The timestamp closely aligns with the document modification and suspicious email.  
Source: Wireshark and tshark output

---

## 3. Correlation Summary

When comparing timestamps across evidence sources, the following relationships become clear:

- Unauthorized access attempts occurred **minutes before** the creation of the altered W-2.  
- The modified W-2, suspicious email, and upload event occurred **within an 8-minute window**, indicating a tightly coupled sequence of actions.  
- No legitimate lender activity occurred at the time of the suspicious email.  
- The workstation’s activity pattern strongly suggests intentional document alteration followed by deliberate submission.

The clustering of these events supports the conclusion that the workstation was used as part of a coordinated fraudulent action.

---

## 4. Timeline Table

The table below consolidates all major events into a quick-reference format:

| Timestamp           | Event Description                                | Evidence Source                  |
|--------------------|--------------------------------------------------|----------------------------------|
| 12:54:01 PM        | Failed SSH login attempt                         | Authentication log               |
| 12:54:15 PM        | Second failed SSH login attempt                  | Authentication log               |
| 12:55:02 PM        | Third failed SSH login attempt                   | Authentication log               |
| 1:07:11 PM         | W-2 final PDF created                            | PDF metadata                     |
| 1:09:52 PM         | W-2 final PDF modified                           | PDF metadata                     |
| 1:12:27 PM         | Fraudulent email timestamp                        | Email header                     |
| 1:15:34 PM         | POST upload of W-2                                | PCAP / Wireshark / tshark        |

---

## 5. Interpretation

The timeline reveals a clear and logical sequence connecting attempted access, document alteration, email impersonation, and file upload. While each artifact alone raises suspicion, together they form a coherent narrative of fraudulent activity originating from the workstation.

This correlated progression supports the final conclusion that the W-2 was altered locally and intentionally submitted as part of an attempt to manipulate a mortgage application.

---

