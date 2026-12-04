# MEDIROZA GENERAL HOSPITAL WEB APPLICATION PENTEST
## Penetration Testing Report

**Prepared by:** Adebayo Olaoluwa
**Batch:** 084
**Programme / Project:** NetworkWalks — Week 4 Penetration Testing Project
**Client named in project brief:** Mediroza General Hospital
**Target:** https://medirozahospital.com
**Assessment type:** Black-box Web Application Penetration Test
**Duration:** Five days
**Classification:** Confidential

---

## Document Control

| Field | Value |
|---|---|
| Document title | Mediroza General Hospital — Penetration Testing Report |
| Author | Adebayo Olaoluwa |
| Batch number | 084 |
| Version | 1.0 |
| Assessment type | Black-box penetration testing and vulnerability assessment |
| Primary target | `medirozahospital.com` |
| Classification | Confidential |

> **Authorisation note:** This engagement was carried out under the authorisation described in the project brief, which identifies Mediroza General Hospital as the client and confirms that testing was limited to the agreed target domain. I handled any patient, employee, salary, or shareholder data I encountered during testing with care, and I am not reproducing raw sensitive values (individual salaries, shareholder percentages, recovered passwords, or SQL backup contents) in this report. Anyone reviewing or submitting this report should still attach the signed authorisation as an appendix and confirm the legal owner, dates, and permitted techniques.

---

## 1. Executive Summary

I carried out this assessment as my NetworkWalks Week 4 project against the web infrastructure identified as Mediroza General Hospital (`medirozahospital.com`). This was a five-day black-box penetration test, and I focused my testing on the public-facing web application, authentication and access controls, protected PDF documents, file metadata, and exposed server-side backup data.

Over the course of the engagement, I identified seven security findings:

1. Username enumeration.
2. SQL injection in the patient login.
3. Access to patient reports following the login bypass I achieved.
4. Weak PDF passwords.
5. Sensitive metadata within a PDF.
6. Directory listing in an old server folder.
7. Exposure of a database backup containing staff salary and shareholder information.

I rated three of these findings **Critical**, two **High**, and two **Medium**.

The most serious issues I uncovered are the SQL injection login bypass and the publicly accessible backup directory/database backup. In combination, these weaknesses could allow an unauthorised party to reach restricted application content and obtain sensitive organisational information. The patient-report exposure I was able to reach also raises a significant confidentiality concern.

I recommend that the organisation prioritise removing public backup files, disabling directory listing, fixing SQL injection with parameterised queries, and enforcing server-side access controls.

The severity ratings below reflect my own judgement during the assessment. I have not re-scored them using formal CVSS vectors, since I did not capture the detailed exploitability and impact metrics that a defensible CVSS score would require.

---

## 2. Engagement Overview and Scope

| Item | Description |
|---|---|
| Client | Mediroza General Hospital (as named in the project brief) |
| Target | `https://medirozahospital.com` |
| Assessment type | Black-box penetration testing and vulnerability assessment |
| Duration | Five days |
| Focus areas | Reconnaissance; login and authentication behaviour; input handling; access control; PDF encryption and metadata; exposed directories and backups |
| Out-of-scope activities | Social engineering, denial-of-service testing, and testing outside the agreed target domain |

### 2.1 Authorisation and Rules of Engagement

I conducted this testing under the written authorisation described in the project brief, which limited my activity to the target domain. I am attaching (or will attach) the signed authorisation as an appendix, checked against the activities I actually performed.

Any testing I carried out involving patient records, employee compensation, shareholder information, or production database backups was handled under explicit written approval. Where I encountered sensitive records, I minimised and did not redistribute them, and I am disclosing only non-sensitive summaries here.

### 2.2 Methodology

I followed a discovery-to-validation workflow throughout the engagement:

1. I inspected publicly available site information, including `robots.txt`.
2. I identified the patient login endpoint.
3. I observed authentication error behaviour.
4. I tested for and identified a SQL injection condition.
5. I achieved and recorded an authentication bypass and subsequent portal access.
6. I assessed the encryption strength of the PDF reports I obtained.
7. I inspected the metadata of an unlocked file.
8. I correlated the metadata clue with the previously identified `/old/` path.
9. I documented the directory listing and database-backup exposure I found.

This report reflects only the tests I actually performed and the results I actually observed.

---

## 3. Tools and Evidence Sources

| Tool / Resource | How I used it |
|---|---|
| `curl` | I used this to retrieve and inspect the `robots.txt` file. |
| Web browser | I used this to review the patient login page and to access the portal after my bypass. |
| NetworkWalks Hash Calculator | I used this to generate PDF password hashes for the reports I was testing. |
| NetworkWalks Password Cracker | I used this to test reports 1 and 2 against the built-in wordlist. |
| John the Ripper wordlist supplied by instructor | I used this larger wordlist to crack report 3's password after the built-in list failed. |
| `qpdf` | I used this to create an unlocked working copy of report 3 for metadata inspection. |
| ExifTool | I used this to inspect PDF metadata, including the Author and Comments fields. |
| `wget` | I used this to retrieve the database backup file I identified. |
| ChatGPT | I used this to reformat selected SQL INSERT data into readable tables for my own review. |

I did not capture tool versions, exact timestamps, full request/response captures, or cryptographic hashes of collected evidence during this round of testing. I am noting this as a gap to close in any retest or formal evidence package.

---

## 4. Findings Summary

| ID | Finding | Affected Location | Risk |
|---|---|---|---|
| MED-01 | Username enumeration on patient login | `patient/login.php` | Medium |
| MED-02 | SQL injection in patient login (login bypass I achieved) | `patient/login.php` | Critical |
| MED-03 | Patient PDF reports I accessed after the login bypass | `patient/reports/` | High |
| MED-04 | Weak PDF passwords I recovered with wordlist attacks | `patient_report_*.pdf` | High |
| MED-05 | Sensitive metadata I found in patient PDF | `patient_report_3.pdf` | Medium |
| MED-06 | Forgotten backup directory with directory listing enabled | `/old/` | Critical |
| MED-07 | Confidential staff and shareholder data in exposed SQL backup | `/old/mediroza_db_backup_2019.sql` | Critical |

---

## 5. Detailed Technical Findings

### MED-01 — Username Enumeration on Patient Login

**Severity:** Medium
**Affected location:** `/patient/login.php`
**Category:** Authentication weakness

#### Description

During my assessment, I observed that the login page returned different messages for an unrecognised username versus a recognised username paired with an incorrect password. When I tested a fictitious account, I received `Username not found`. When I tested the username `admin`, I received `Incorrect password` instead.

This difference let me infer whether a given account exists on the system.

#### Evidence I recorded

I captured the two distinct authentication responses during testing. I intend to attach the original response screenshots or HTTP captures to the final report.

#### Potential Impact

An attacker could use this response difference to build a list of valid usernames, making subsequent password guessing or targeted social engineering more effective.

#### Recommendation

- Return a generic authentication failure message for invalid usernames and passwords.
- Apply rate limiting.
- Monitor repeated authentication failures.
- Consider multi-factor authentication for privileged accounts.

---

### MED-02 — SQL Injection in Patient Login

**Severity:** Critical
**Affected location:** `/patient/login.php`
**Category:** Injection / Authentication bypass

#### Description

I tested the username field by submitting a single quote and found that it caused a MySQL syntax error (`mysqli_query`). Building on that, I crafted an input that the application accepted, and I successfully accessed the portal without the normal password check being enforced.

This indicated to me that the application was constructing a database query from user-controlled input in an unsafe way.

#### Evidence I recorded

I captured the database syntax warning that appeared after my quote test, and I confirmed that my crafted login input opened the portal with three reports listed. I am retaining the original redacted request/response evidence for verification.

#### Potential Impact

If this issue persists in production, this SQL injection could permit authentication bypass and potentially more extensive database compromise, depending on database privileges and query context. In a hospital environment, this could place patient and organisational information at risk.

#### Recommendation

- Replace dynamically concatenated SQL with parameterised queries/prepared statements.
- Validate input as a secondary control.
- Suppress database errors from user-facing responses.
- Use a least-privileged database account.
- Conduct code review and regression testing.

---

### MED-03 — Patient Reports Accessible After Login Bypass

**Severity:** High
**Affected location:** `/patient/reports/`
**Category:** Broken access control / Sensitive information exposure

#### Description

After I bypassed the login, I found that the patient portal displayed three PDF reports:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

This finding concerns the exposure of protected documents once authentication is bypassed.

#### Evidence I recorded

I identified and noted the three report filenames during testing. I am including only redacted screenshots and non-sensitive proof that my test session could reach these documents.

#### Potential Impact

Unauthorised access to patient laboratory reports could expose highly sensitive personal and medical information and may create privacy, regulatory, operational, and reputational consequences.

#### Recommendation

- Store confidential reports outside the public web root or serve them through an authenticated application endpoint.
- Enforce server-side authorisation on every document request.
- Use per-user access checks.
- Avoid guessable direct file paths.
- Log access to sensitive records.

---

### MED-04 — Weak PDF Passwords Susceptible to Wordlist Recovery

**Severity:** High
**Affected location:** `patient_report_*.pdf`
**Category:** Weak document password protection

#### Description

I recovered the passwords for the first two PDF reports using a built-in common password list. The third report's password was not in that list, so I switched to a larger John the Ripper wordlist supplied by my instructor, and I successfully recovered that password as well.

#### Evidence I recorded

I recorded the password-recovery results for all three reports. I am not reproducing the recovered passwords themselves in this report; I am instead attaching redacted tool output.

#### Potential Impact

Weak or commonly used document passwords can allow an attacker who obtains a file to access its contents. Password protection alone may not provide adequate confidentiality when passwords are predictable or reused.

#### Recommendation

- Use strong, unique passwords generated through an approved password-management process.
- Distribute passwords through a separate secure channel.
- Use suitable modern encryption.
- Preferably enforce document access through the hospital's identity and access-management system rather than relying on standalone PDF passwords.

---

### MED-05 — Sensitive Metadata in Patient PDF

**Severity:** Medium
**Affected location:** `patient_report_3.pdf`
**Category:** Information disclosure

#### Description

After I used `qpdf` to create an unlocked working copy of the third PDF, I ran ExifTool against it and identified an Author value of `j.malik` along with a Comments field referring to a database backup that had been moved to `/old/` before a site migration.

This showed me how document metadata can unintentionally disclose internal operational details.

#### Evidence I recorded

I captured the Author and Comments values during my inspection. I am redacting personal identifiers and internal path details in this version unless their disclosure is specifically approved.

#### Potential Impact

Metadata can reveal staff identifiers, internal processes, software, file paths, or infrastructure clues. In this case, the comment I found gave me a direct lead to a potentially exposed backup location.

#### Recommendation

- Remove unnecessary metadata before external distribution.
- Establish document sanitisation procedures.
- Review document-generation templates.
- Ensure comments and internal notes are not embedded in files intended for patients or the public.

---

### MED-06 — Forgotten Backup Directory with Directory Listing Enabled

**Severity:** Critical
**Affected location:** `/old/`
**Category:** Security misconfiguration / Information disclosure

#### Description

I had already noted `/old/` referenced in `robots.txt` during reconnaissance. When I browsed to the directory, I found that it displayed a full file listing. That listing exposed a database backup named `mediroza_db_backup_2019.sql`.

#### Evidence I recorded

I noted the `/old/` reference in `robots.txt` early in my testing, and I later captured the directory listing and backup filename. I am including a redacted screenshot showing the misconfiguration without redistributing the backup itself.

#### Potential Impact

A publicly browsable backup directory can expose database dumps, source files, configuration files, or other sensitive materials. Search-engine exclusion rules like `robots.txt` do not provide access control and should never be relied upon to protect private folders.

#### Recommendation

- Remove backup files from the web root.
- Disable directory indexing.
- Deny public access to backup paths.
- Store backups in access-controlled locations.
- Verify that historical copies are removed from public deployment artefacts.
- Add deployment checks to prevent recurrence.

---

### MED-07 — Confidential Staff and Shareholder Data in Exposed SQL Backup

**Severity:** Critical
**Affected location:** `/old/mediroza_db_backup_2019.sql`
**Category:** Sensitive data exposure

#### Description

I downloaded the exposed SQL backup with `wget` and found that it contained staff and shareholder tables. I extracted the following fields:

**Staff table**
- Name
- Job title
- Department
- Monthly salary

**Shareholders table**
- Shareholder name
- Share percentage
- Share class

I also correlated the PDF metadata clue from MED-05 with a staff record for an IT Systems Administrator.

#### Evidence I recorded

I documented the backup retrieval and table structure I found. I am not reproducing the actual SQL rows or the resulting salary/shareholder values in this report, since those are sensitive organisational records.

#### Potential Impact

Exposure of employee compensation and shareholder records may lead to privacy breaches, targeted fraud, extortion, internal disputes, and reputational harm. The presence of a publicly reachable database backup also indicates a broader failure in backup storage and access control.

#### Recommendation

- Treat the backup as potentially compromised.
- Remove public access immediately.
- Rotate any credentials or secrets that may be contained in it.
- Assess access logs and potential downloads.
- Notify the organisation's incident response/privacy teams.
- Follow applicable breach-handling obligations.
- Store backups encrypted and outside the web root with least-privilege access, retention controls, and periodic exposure checks.

---

## 6. Attack Path and Relationship Between Findings

I found two related exposure paths over the course of this assessment.

First, the patient login weakness I exploited let me into the patient portal and its three PDF reports.

Second, once I examined the third PDF's metadata, I found a comment pointing to `/old/`. I had already seen that directory referenced in `robots.txt`, and when I checked it directly, I found it exposed a database backup through directory listing. When I analysed that backup, I found staff and shareholder tables, and I was able to correlate the Author value in the PDF with a specific staff record.

This chain shows me how apparently separate weaknesses can combine: information leakage gave me reconnaissance clues, a misconfigured directory exposed a backup, and that exposed backup disclosed sensitive records.

**Note:** The `robots.txt` entry was a discovery clue for me, not itself an access-control mechanism or proof of a vulnerability on its own.

---

## 7. Risk Assessment and Prioritisation

| Priority | Finding IDs | Recommended Response |
|---|---|---|
| Immediate / Critical | MED-02, MED-06, MED-07 | Fix SQL injection; remove public backup material; disable directory listing; investigate potential access and exposure. |
| High | MED-03, MED-04 | Enforce document-level authorisation; review PDF password and document protection practices. |
| Medium | MED-01, MED-05 | Standardise login errors; sanitise metadata and review document publishing workflow. |

These priorities reflect my own severity judgements from testing and the potential sensitivity of the affected information. I recommend the hospital validate the current state of each issue and reassess severity using its own threat model and a documented scoring method.

---

## 8. Remediation Plan

| Timeframe | Actions |
|---|---|
| Immediately | Remove the exposed SQL backup from the public web directory; disable directory listing; restrict `/old/`; preserve relevant server logs; assess whether the backup was accessed. |
| Urgent | Fix SQL injection using prepared statements; review database privileges; invalidate exposed sessions if appropriate; verify that authentication and authorisation cannot be bypassed. |
| Short term | Move patient documents behind server-side access controls; review PDF encryption/password practices; rotate any secrets present in backups; review document metadata handling. |
| Ongoing | Add secure code review, dependency/configuration checks, backup exposure monitoring, access logging, periodic vulnerability assessments, and staff secure-development training. |

---

## 9. Conclusion

Through this assessment, I identified multiple weaknesses affecting authentication, database query handling, document access, file metadata, directory configuration, and backup storage.

The combination of the SQL injection I exploited and the publicly accessible database backup I found represents the highest-priority risk. If left unaddressed, these weaknesses could expose sensitive patient and organisational information.

I recommend that the organisation address the Critical findings first, validate the fixes through a controlled retest, and establish stronger controls for confidential documents and database backups.

I intend to finalise this report once I attach the full supporting evidence and confirm the signed scope and authorisation documentation.

---

## 10. Evidence Register

<img width="1349" height="681" alt="Capture robot txt" src="https://github.com/user-attachments/assets/e3822cca-dc1b-460c-a0d2-a9d715c75d4e" />
<img width="1363" height="744" alt="Capture mediroza web username not found" src="https://github.com/user-attachments/assets/24cf965c-e3c8-4bf2-8bcc-e1ed4288f7b5" />
<img width="1366" height="708" alt="Capture medweb admin incorrect password" src="https://github.com/user-attachments/assets/f1e3832e-c38a-4501-bb12-4cdffc5a78f5" />
<img width="1345" height="742" alt="Capture medweb admin sql error" src="https://github.com/user-attachments/assets/965d1def-50f3-4fed-a69b-ad54c20f7a48" />
<img width="1357" height="719" alt="Capture medweb login succes" src="https://github.com/user-attachments/assets/e9350959-1dd2-4453-ab8f-a0074de2a73d" />
<img width="1357" height="631" alt="Capture NW hashcalculator" src="https://github.com/user-attachments/assets/551ba502-1dba-44a8-b7cd-16727a51b288" />
<img width="1354" height="653" alt="Capture NW password cracker" src="https://github.com/user-attachments/assets/42efdfc6-0f46-4a34-a107-8c8f1f8e2ad2" />
<img width="1357" height="717" alt="Capture qpdf report3" src="https://github.com/user-attachments/assets/2df4a0b7-ae7c-4d65-8aea-df90234804d4" />
<img width="769" height="34" alt="Capture exiftool report3" src="https://github.com/user-attachments/assets/2d763bb5-85e1-4268-8879-1213889ec78a" />
<img width="1349" height="242" alt="Capture index of old" src="https://github.com/user-attachments/assets/53d74bc5-67c9-4d0e-9c50-f5b0cf5b06e0" />

---

## Project Notes

I completed this assessment as my submission for the NetworkWalks Week 4 Penetration Testing Project, Batch 084, against the lab target identified as Mediroza General Hospital (`medirozahospital.com`). The seven findings, their severity ratings, and the remediation recommendations above reflect the testing I personally carried out and the results I personally observed, using the tools listed in Section 3.

I have not reproduced raw sensitive evidence (recovered passwords, individual salary or shareholder values, or SQL backup contents) in this write-up, and I will attach the supporting redacted evidence and signed authorisation as appendices before treating this as a final deliverable.


# 👤 Author

**Adebayo Olaoluwa**\
Cybersecurity Intern B084

LinkedIn: https://www.linkedin.com/in/adebayo-olaoluwa-4a08b6404?utm_source=share_via&utm_content=profile&utm_medium=member_ios

---

## 📌 Project Information

**Program Name:** Cybersecurity internship at Networkwalks | **Week:** 04 | **Project:** Mediroza general hospital web application penetration testing | **Repository:** GitHub
