Penetration Testing Report: Mediroza General Hospital

Field

Details

Deliverable

Milestone 4 Deliverable — Confidential Security Assessment

Client / Organization

Mediroza General Hospital

Target Scope

https://medirozahospital.com (Black-Box Web Application Assessment)

Overall Risk Rating

CRITICAL — Full Authentication Bypass & Sensitive Database Exposure

Author

Mohdissa Fizza — Cybersecurity & Ethical Hacking Internship (Week 4)

Table of Contents

Executive Summary

Scope and Methodology

Findings and Proof of Exploitation

Extracted Database Records: Staff Directory & Monthly Salaries

Extracted Database Records: Hospital Shareholders

Risk Rating

Recommendations and Remediation

1. Executive Summary

Mediroza General Hospital authorized a black-box penetration test against its public web presence at https://medirozahospital.com to evaluate the security posture of its patient portal, file storage, and supporting web infrastructure. During the engagement, seven distinct security vulnerabilities were identified across reconnaissance, authentication, cryptographic key hygiene, document metadata handling, and server configuration.

Chaining these vulnerabilities allowed an unauthenticated external attacker to enumerate valid usernames, bypass patient portal authentication completely via SQL injection, download encrypted patient pathology reports, crack all three PDF passwords using standard wordlists, extract internal administrator metadata pointing to an unindexed backup directory (/old/), and download a plain-text SQL database backup (mediroza_db_backup_2019.sql) containing sensitive salaries, national IDs, contact records for 30 staff members, and ownership stakes for 10 hospital shareholders. Based on the severity and business impact of these exposures, the overall risk rating for Mediroza General Hospital is Critical.

2. Scope and Methodology

Authorized Target: https://medirozahospital.com (black-box web application engagement performed with explicit authorization).

Methodology: Structured multi-phase assessment spanning Milestone 1 (Reconnaissance & Authentication Testing), Milestone 2 (Cryptographic Hash Extraction & Password Cracking), Milestone 3 (Metadata Forensics & Exposed Backup Analysis), and Milestone 4 (Risk Analysis & Remediation Reporting).

Tools & Environment: Web browser (reconnaissance via robots.txt, manual authentication/SQLi testing on /patient/login.php, web-based PDF hash extraction and dictionary cracking against built-in and JTR wordlists, and directory inspection of /old/), Windows PowerShell with qpdf (--decrypt) for PDF decryption, ExifTool v13.64 for metadata extraction, and text editors/structured parsers for SQL backup analysis.

Constraints & Rules of Engagement: Testing was strictly limited to https://medirozahospital.com. No denial-of-service (DoS) attacks, social engineering, physical intrusion, or unauthorized modification/deletion of server data were performed.

3. Findings and Proof of Exploitation

Finding 1: Username Enumeration on Login Page (/patient/login.php)

Milestone: Milestone 1 — Authentication Reconnaissance

Details: Submitting login attempts with different usernames produced distinct error messages depending on whether the account existed in the backend database. Testing a non-existent username ('bob' with password 'test123') returned 'Username not found', whereas testing 'admin' with an incorrect password returned 'Incorrect password'.

Finding 2: SQL Injection Login Bypass (/patient/login.php)

Milestone: Milestone 1 — Broken Authentication / Injection

Details: The login form failed to sanitize user input before constructing SQL queries. Submitting a single quote payload (admin') triggered an unhandled database error:

Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''' at line 1


Using the comment-truncation payload admin' -- with any arbitrary password bypassed password verification entirely and authenticated into the patient portal.

Finding 3: Encrypted Patient PDFs Accessible After Login Bypass (/patient/reports/)

Milestone: Milestone 1 & Milestone 2 — Broken Access Control

Details: Immediately after bypassing authentication, the portal dashboard ('My lab reports') exposed direct download links to three confidential patient pathology reports:

patient_report_1.pdf (S. Dlamini, Ref LR-2024-1187)

patient_report_2.pdf (P. Reddy, Ref LR-2024-1192)

patient_report_3.pdf (E. Thompson, Ref LR-2024-1205)

Finding 4: Weak PDF Passwords Crackable with Standard Wordlists

Milestone: Milestone 2 — Weak Cryptographic Protection

Details: Although the downloaded PDFs were encrypted (PDF R3 / V2, 128-bit), their password hashes ($pdf$2*3*128*...) were extracted and subjected to offline dictionary attacks. Using a 100-entry built-in wordlist cracked patient_report_1.pdf ('123456') and patient_report_2.pdf ('password') immediately. Applying the John the Ripper wordlist (JTR_default_password.txt, 3,556 words) cracked patient_report_3.pdf ('!@#$%^&'), allowing decryption via qpdf.

Finding 5: Sensitive Metadata Left in Patient PDF Files (report3_open.pdf)

Milestone: Milestone 3 — Information Disclosure via Document Metadata

Details: Inspecting the decrypted file report3_open.pdf with ExifTool v13.64 revealed internal operational metadata left inside the document properties:

Author: j.malik

Creator: Mediroza CMS 1.4.2

Producer: Mediroza Lab Reporting Module

Title: Pathology Report - E. Thompson

Subject: Full Blood Count

Comments: DB backup moved to /old before site migration, do not delete

Finding 6: Forgotten Backup Folder with Directory Listing Enabled (/old/)

Milestone: Milestone 3 — Security Misconfiguration

Details: Initial reconnaissance of /robots.txt revealed Disallow: /old/, which was corroborated by the PDF comment. Navigating to https://medirozahospital.com/old/ confirmed that directory listing (auto-indexing) was enabled on the LiteSpeed web server, publicly exposing the file mediroza_db_backup_2019.sql.

Finding 7: Confidential Staff Salaries and Shareholder Data in Plain Text

Milestone: Milestone 3 — Sensitive Data Exposure (mediroza_db_backup_2019.sql)

Details: Parsing mediroza_db_backup_2019.sql (generated by Mediroza CMS 1.4.2 for database mediroza_hr) revealed complete plain-text SQL dumps of the staff table (30 employees with full names, job titles, departments, emails, phone numbers, national IDs, monthly salaries in ZAR, and hire dates) and the shareholders table (10 shareholders with share percentages, shares held, and share classes). Cross-referencing the staff table linked 'j.malik' from Finding 5 to ID 9: Jameel Malik, IT Systems Administrator (j.malik@medirozahospital.com, monthly salary 58,000 ZAR).

Extracted Database Records: Staff Directory & Monthly Salaries (mediroza_hr.staff)

ID

Name

Job Title

Department

Monthly Salary (ZAR)

1

Dr. Rajesh Naidoo

Chief Pathologist

Diagnostics Lab

138,000

2

Sarah Botha

Chief Financial Officer

Finance

152,000

3

Dr. Johan van der Merwe

Medical Director

Management

160,000

4

Dr. Anita Naicker

Consultant Cardiologist

Cardiology

132,000

5

Dr. Ahmed Kara

Consultant Physician

Internal Medicine

128,000

6

Dr. Yusuf Cassim

Senior Registrar

Emergency & Trauma

74,000

7

Michael Roberts

HR Director

Human Resources

96,000

8

Susan Pretorius

HR Officer

Human Resources

32,000

9

Jameel Malik (j.malik)

IT Systems Administrator

IT

58,000

10

Thabo Molefe

Network Engineer

IT

46,000

11

Nomvula Khumalo

Registered Nurse

Emergency & Trauma

34,000

12

Lerato Mokoena

Registered Nurse

Pediatrics

33,000

13

Bongani Ndlovu

Registered Nurse

Cardiology

35,000

14

Zanele Mahlangu

Nursing Sister

Theatre

42,000

15

Kagiso Sithole

Pharmacist

Pharmacy

61,000

16

Naledi Zulu

Pharmacy Assistant

Pharmacy

26,000

17

Themba Nkosi

Radiographer

Radiology

44,000

18

Palesa Radebe

Radiographer

Radiology

43,000

19

Deepak Pillay

Lab Technologist

Diagnostics Lab

41,000

20

Kavitha Govender

Lab Technician

Diagnostics Lab

35,000

21

Dr. Suresh Moodley

Consultant Radiologist

Radiology

130,000

22

Dr. Fatima Patel

Pediatrician

Pediatrics

118,000

23

Nisha Singh

Physiotherapist

Rehabilitation

48,000

24

Dr. Vikram Chetty

Anaesthetist

Theatre

135,000

25

David Smith

Facilities Manager

Operations

52,000

26

Karen O'Connor

Billing Administrator

Finance

29,000

27

James Wilson

Security Supervisor

Operations

27,000

28

Linda Fourie

Receptionist

Front Office

19,000

29

Peter van Wyk

Procurement Officer

Supply Chain

38,000

30

Andile Mbeki

Ward Clerk

Administration

21,000

Extracted Database Records: Hospital Shareholders (mediroza_hr.shareholders)

ID

Shareholder Name

Share Percentage

Shares Held

Share Class

1

Dr. Rajesh Naidoo

18.00%

180,000

Ordinary

2

Cedar Health Holdings (Pty) Ltd

15.00%

150,000

Ordinary

3

Dr. Johan van der Merwe

12.00%

120,000

Ordinary

4

Reddy Family Trust

11.00%

110,000

Ordinary

5

Thabo Molefe

10.00%

100,000

Ordinary

6

Sarah Botha

9.00%

90,000

Ordinary

7

Dr. Ahmed Kara

8.00%

80,000

Preferential

8

Naledi Zulu

7.00%

70,000

Ordinary

9

Michael Roberts

6.00%

60,000

Ordinary

10

Dr. Vikram Chetty

4.00%

40,000

Preferential

4. Risk Rating

Each finding has been rated according to exploitability, exposure of protected health information (PHI) or personally identifiable information (PII), and overall organizational impact:

#

Vulnerability

Location

Risk Rating

Impact Justification

1

Username enumeration on login page

patient/login.php

Medium

Reveals valid account names (e.g., admin), reducing attacker guesswork for credential stuffing and injection.

2

SQL injection login bypass

patient/login.php

Critical

Enables unauthenticated attackers to bypass login completely and exposes the backend database to arbitrary SQL queries.

3

Encrypted PDFs accessible after login bypass

patient/reports/

High

Unauthorized users gain direct download access to restricted patient pathology reports once authentication is bypassed.

4

Weak PDF passwords crackable with a wordlist

patient_report_*.pdf

High

Predictable passwords ('123456', 'password', '!@#$%^&') fail to protect patient medical records against offline cracking.

5

Sensitive metadata left in patient PDF files

patient_report_3.pdf

Medium

Discloses internal administrator username (j.malik), CMS version, and operational notes pointing to a backup folder.

6

Forgotten backup folder with directory listing enabled

/old/

Critical

Allows any internet user to browse legacy directory contents and locate unindexed database backup archives.

7

Confidential staff salaries and shareholder data in plain text

/old/mediroza_db_backup_2019.sql

Critical

Exposes salaries, emails, phone numbers, and national IDs for 30 employees plus corporate ownership data for 10 shareholders.

5. Recommendations and Remediation

Enforce Uniform Login Error Messages: Update /patient/login.php to return a single generic error message (e.g., 'Invalid username or password') regardless of whether the username exists or the password is incorrect, preventing account enumeration.

Implement Parameterized Queries / Prepared Statements: Refactor all database queries in /patient/login.php to use prepared statements with bound parameters (e.g., PDO or mysqli prepared statements) and disable verbose PHP/MySQL error output in production.

Strengthen Access Controls and PDF Password Policies: Enforce server-side session and role-based authorization checks before serving patient report downloads, store medical documents outside the public web root, and replace weak/shared passwords with strong, unique, randomly generated passwords per patient report.

Strip Document Metadata Prior to Distribution: Integrate automated metadata sanitization into the Mediroza Lab Reporting Module using exiftool -all= filename.pdf (or exiftool -all filename.pdf verification) before publishing or distributing PDFs so internal usernames, software versions, and administrative comments are never exposed.

Disable Directory Listing and Relocate Backups Off Web Root: Disable auto-indexing (directory listing) across the LiteSpeed web server configuration, immediately delete /old/mediroza_db_backup_2019.sql from public web folders, and store encrypted database backups in restricted, non-web-accessible storage.
