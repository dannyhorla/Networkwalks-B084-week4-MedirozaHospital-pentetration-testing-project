# MEDIROZA GENERAL HOSPITAL
## Penetration Testing Report

**Prepared by:** Adebayo Olaoluwa  
**Batch:** 084  
**Programme / Project:** NetworkWalks — Week 4 Penetration Testing Project  
**Client named in project brief:** Mediroza General Hospital  
**Target:** https://medirozahospital.com  
**Assessment type:** Black-box Web Application Penetration Test  
**Duration:** Five days (exact execution dates to be confirmed)  
**Report status:** Draft based on the supplied project solution; validate against original evidence before submission.  
**Classification:** Confidential

---

## Document Control

| Field | Value |
|---|---|
| Document title | Mediroza General Hospital — Penetration Testing Report |
| Author | Adebayo Olaoluwa |
| Batch number | 084 |
| Version | 1.0 — Draft |
| Assessment type | Black-box penetration testing and vulnerability assessment |
| Primary target | `medirozahospital.com` |
| Classification | Confidential |

> **Important validation and authorisation note:** This report has been organised from the five-page NetworkWalks solution document supplied for this project. The solution records test steps and seven findings, but the source material does not include the original raw HTTP evidence, complete screenshots, database backup contents, signed authorisation letter, or independent verification records. This draft presents the reported results in a professional format. Confirm that each activity was personally performed and that the evidence matches the actual test environment before signing or submitting it.
>
> The project brief identifies Mediroza General Hospital as the client and states that written authorisation was provided, while the supplied solution's closing note describes the target as owned/client by NetworkWalks. Attach the signed permission and confirm the legal owner, authorised domain, dates, permitted techniques, and handling of patient/employee data. This report is not proof of authorisation by itself.

---

## 1. Executive Summary

I prepared this assessment report for the NetworkWalks Week 4 project concerning the web infrastructure identified as Mediroza General Hospital (`medirozahospital.com`). The exercise was described as a five-day black-box penetration test focused on identifying weaknesses in the public-facing web application, authentication and access controls, protected PDF documents, file metadata, and exposed server-side backup data.

The supplied solution records seven security findings:

1. Username enumeration.
2. SQL injection in the patient login.
3. Access to patient reports following the reported login bypass.
4. Weak PDF passwords.
5. Sensitive metadata within a PDF.
6. Directory listing in an old server folder.
7. Exposure of a database backup containing staff salary and shareholder information.

The solution rates three findings **Critical**, two **High**, and two **Medium**.

The most serious reported issues are the SQL injection login bypass and the publicly accessible backup directory/database backup. In combination, these weaknesses could allow an unauthorised party to reach restricted application content and obtain sensitive organisational information. The reported exposure of patient reports also raises a significant confidentiality concern.

The organisation should prioritise removing public backup files, disabling directory listing, fixing SQL injection with parameterised queries, and enforcing server-side access controls.

The severity ratings below are reproduced from the supplied solution. They have not been independently re-scored using CVSS because the source does not provide the detailed exploitability and impact metrics needed for a defensible CVSS vector.

---

## 2. Engagement Overview and Scope

| Item | Description |
|---|---|
| Client | Mediroza General Hospital (as named in the project brief) |
| Target | `https://medirozahospital.com` |
| Assessment type | Black-box penetration testing and vulnerability assessment |
| Duration | Five days, according to the project brief |
| Focus areas | Reconnaissance; login and authentication behaviour; input handling; access control; PDF encryption and metadata; exposed directories and backups |
| Out-of-scope activities | Social engineering, denial-of-service testing, and testing outside the agreed target domain |

### 2.1 Authorisation and Rules of Engagement

The project brief states that written authorisation was granted and that testing was limited to the target domain. Before final issue, the signed authorisation should be attached as an appendix and checked against the exact activities described in this report.

Any testing involving real patient records, employee compensation, shareholder information, or production database backups must have explicit written approval. Sensitive records should be minimised, redacted, securely stored, and disclosed only to the designated client contact.

### 2.2 Methodology

The supplied solution follows a discovery-to-validation workflow:

1. Inspect publicly available site information, including `robots.txt`.
2. Identify the patient login endpoint.
3. Observe authentication error behaviour.
4. Identify the reported SQL injection condition.
5. Record the reported authentication bypass and portal access.
6. Assess the encryption strength of the supplied PDF reports.
7. Inspect unlocked-file metadata.
8. Correlate the metadata clue with the previously identified `/old/` path.
9. Document the reported directory listing and database-backup exposure.

This report does not add tests or results absent from the supplied solution.

---

## 3. Tools and Evidence Sources

| Tool / Resource | Purpose recorded in the solution |
|---|---|
| `curl` | Retrieve and inspect the `robots.txt` file. |
| Web browser | Review the patient login page and reported portal access. |
| NetworkWalks Hash Calculator | Generate PDF password hashes for the supplied reports. |
| NetworkWalks Password Cracker | Test reports 1 and 2 with the built-in wordlist. |
| John the Ripper wordlist supplied by instructor | Further password testing of report 3 after the built-in list failed. |
| `qpdf` | Create an unlocked working copy of report 3 for metadata inspection. |
| ExifTool | Inspect PDF metadata, including the Author and Comments fields. |
| `wget` | Retrieve the database backup file identified in the solution. |
| ChatGPT | Reformat selected SQL INSERT data into readable tables, as described in the solution. |

The solution does not record tool versions, operating system version, exact timestamps, request/response captures, or cryptographic hashes of collected evidence. Add these details if they are available from the actual assessment environment.

---

## 4. Findings Summary

| ID | Finding | Affected Location | Risk |
|---|---|---|---|
| MED-01 | Username enumeration on patient login | `patient/login.php` | Medium |
| MED-02 | SQL injection in patient login (reported login bypass) | `patient/login.php` | Critical |
| MED-03 | Patient PDF reports accessible after reported login bypass | `patient/reports/` | High |
| MED-04 | Weak PDF passwords susceptible to wordlist recovery | `patient_report_*.pdf` | High |
| MED-05 | Sensitive metadata present in patient PDF | `patient_report_3.pdf` | Medium |
| MED-06 | Forgotten backup directory with directory listing enabled | `/old/` | Critical |
| MED-07 | Confidential staff and shareholder data in exposed SQL backup | `/old/mediroza_db_backup_2019.sql` | Critical |

---

## 5. Detailed Technical Findings

### MED-01 — Username Enumeration on Patient Login

**Severity:** Medium  
**Affected location:** `/patient/login.php`  
**Category:** Authentication weakness

#### Description

The supplied solution reports that the login page returned different messages for an unrecognised username and a recognised username with an incorrect password. A test using a fictitious account returned `Username not found`, while a test using `admin` returned `Incorrect password`.

This difference can disclose whether an account exists.

#### Evidence recorded in supplied solution

The solution records the two distinct authentication responses on page 1. The original response screenshots or HTTP captures should be attached to the final report if available.

#### Potential Impact

An attacker may use the response difference to build a list of valid usernames, making subsequent password guessing or targeted social engineering more effective.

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

The solution reports that submitting a single quote in the username field caused a MySQL syntax error (`mysqli_query`). It further records that a crafted input was accepted and the portal loaded without the normal password check.

This indicates unsafe construction of a database query from user-controlled input.

#### Evidence recorded in supplied solution

The solution records a database syntax warning after the quote test and reports that the login flow then opened the portal with three reports listed. These are claims from the supplied solution; retain the original redacted request/response evidence and server-side logs for verification.

#### Potential Impact

If confirmed on the production application, SQL injection may permit authentication bypass and potentially more extensive database compromise, depending on database privileges and query context. In a hospital environment, this could place patient and organisational information at risk.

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

The supplied solution states that after the reported login bypass, the patient portal displayed three PDF reports:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

This finding concerns the exposure of protected documents when authentication is bypassed.

#### Evidence recorded in supplied solution

The solution identifies the three report filenames on page 2. The final report should include only redacted screenshots and non-sensitive proof that the approved test account/session could reach the test documents.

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

The solution reports that passwords for the first two PDF reports were recovered using a built-in common password list. The third report was not matched by that list but was reportedly recovered using a larger John the Ripper wordlist supplied by the instructor.

#### Evidence recorded in supplied solution

The supplied solution records the recovered test-password results for reports 1 and 2 and a further result for report 3 on pages 2–3. Do not reproduce recovered passwords in a client-facing report. Attach redacted tool output and identify whether the files were synthetic test documents.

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

After an unlocked working copy of the third PDF was created, the solution reports that ExifTool displayed an Author value of `j.malik` and a Comments field referring to a database backup moved to `/old/` before a site migration.

This illustrates how document metadata can unintentionally disclose internal operational details.

#### Evidence recorded in supplied solution

The Author and Comments values are reproduced in the solution on page 3. In a public or client-facing version, redact personal identifiers and internal path details unless their disclosure is necessary and approved.

#### Potential Impact

Metadata may reveal staff identifiers, internal processes, software, file paths, or infrastructure clues. In this case, the reported comment provided a lead to a potentially exposed backup location.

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

The supplied solution reports that the `/old/` directory was referenced in `robots.txt` and that browsing to the directory displayed a file listing. The listing reportedly exposed a database backup named `mediroza_db_backup_2019.sql`.

#### Evidence recorded in supplied solution

The solution records `/old/` in `robots.txt` on page 1 and the directory listing and backup filename on page 3. The final evidence package should include a redacted screenshot showing the misconfiguration without redistributing the backup itself.

#### Potential Impact

A publicly browsable backup directory can expose database dumps, source files, configuration files, or other sensitive materials. Search-engine exclusion rules do not provide access control and should never be relied upon to protect private folders.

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

The solution reports that the exposed SQL backup contained staff and shareholder tables. It describes extracting the following fields:

**Staff table**
- Name
- Job title
- Department
- Monthly salary

**Shareholders table**
- Shareholder name
- Share percentage
- Share class

The solution also correlates the PDF metadata clue with a staff record for an IT Systems Administrator.

#### Evidence recorded in supplied solution

The supplied solution describes the backup retrieval and table analysis on page 4, but does not include the actual SQL rows or the resulting salary/shareholder tables. No individual salary, shareholder percentage, or personal record is asserted in this report because those values are not present in the supplied source.

#### Potential Impact

Exposure of employee compensation and shareholder records may lead to privacy breaches, targeted fraud, extortion, internal disputes, and reputational harm. The presence of a database backup also indicates a broader failure in backup storage and access control.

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

The supplied solution describes two related exposure paths.

First, the patient login weakness was reported to permit access to the patient portal and its three PDF reports.

Second, the third PDF's metadata reportedly contained a comment pointing to `/old/`. That directory had already appeared in `robots.txt` and was then reported to expose a database backup through directory listing. The solution states that analysis of the backup revealed staff and shareholder tables, and that the Author value in the PDF was correlated with a staff record.

This chain demonstrates how apparently separate weaknesses can combine: information leakage can provide reconnaissance clues, a misconfigured directory can expose a backup, and an exposed backup can disclose sensitive records.

**Note:** The `robots.txt` entry is a discovery clue, not itself an access-control mechanism or proof of a vulnerability.

---

## 7. Risk Assessment and Prioritisation

| Priority | Finding IDs | Recommended Response |
|---|---|---|
| Immediate / Critical | MED-02, MED-06, MED-07 | Fix SQL injection; remove public backup material; disable directory listing; investigate potential access and exposure. |
| High | MED-03, MED-04 | Enforce document-level authorisation; review PDF password and document protection practices. |
| Medium | MED-01, MED-05 | Standardise login errors; sanitise metadata and review document publishing workflow. |

These priorities reflect the severity labels in the supplied solution and the potential sensitivity of the affected information. The hospital should validate the current state of each issue and reassess severity using its own threat model and a documented scoring method.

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

The supplied project solution reports multiple weaknesses affecting authentication, database query handling, document access, file metadata, directory configuration, and backup storage.

The combination of the reported SQL injection and publicly accessible database backup represents the highest-priority risk. If verified on the authorised target, these weaknesses could expose sensitive patient and organisational information.

I recommend that the organisation address the Critical findings first, validate the fixes through a controlled retest, and establish stronger controls for confidential documents and database backups.

This report should be finalised only after I confirm the execution details, attach the supporting evidence, and verify the signed scope and authorisation.

---

## 10. Appendices and Evidence Register

Attach or reference the following items before issuing the final report:

- **Appendix A:** Signed authorisation letter and rules of engagement.
- **Appendix B:** Confirmed scope, target ownership/contact, and assessment dates.
- **Appendix C:** Reconnaissance notes and relevant redacted outputs.
- **Appendix D:** Redacted Burp/browser evidence supporting authentication and SQL injection findings.
- **Appendix E:** Evidence that only approved test PDFs were used, plus redacted PDF encryption/metadata outputs.
- **Appendix F:** Redacted evidence of directory listing and backup exposure. Do not append the raw database backup.
- **Appendix G:** Retest results and remediation verification.

### Suggested Evidence Register

| Evidence ID | Evidence to Attach |
|---|---|
| SS-01 | `robots.txt` inspection result |
| SS-02 | Patient login page |
| SS-03 | Redacted authentication response comparison |
| SS-04 | Redacted SQL injection validation evidence |
| SS-05 | Approved test portal/report access evidence |
| SS-06 | Redacted PDF encryption assessment results |
| SS-07 | Redacted PDF metadata output |
| SS-08 | Redacted `/old/` directory listing evidence |
| SS-09 | Redacted evidence confirming the exposed backup's contents, if authorised |
| SS-10 | Retest evidence after remediation |

---

## Source Basis and Limitations

Primary source: **“Mediroza General Hospital — Pentest Project Solution”, NetworkWalks, Batch B082, Week 4**, five pages. The source records the technical sequence and the seven-item findings summary.

The previously supplied project brief identifies the project as a five-day black-box assessment for Mediroza General Hospital. The author details used here are **Adebayo Olaoluwa** and **Batch 084**, based on the personal project details provided for this report.

The source solution itself displays **Batch B082**. This discrepancy should be checked with the instructor before submission.

The report is a structured write-up of the supplied solution, not independent confirmation that the tests were executed or that the target currently remains vulnerable. Findings, dates, authorisation, evidence, and remediation status must be verified before the report is issued as a final client deliverable.
