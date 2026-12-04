&#x20;\<div align="center">

# 🔐 Black-Box Penetration Testing — Mediroza General Hospital

**End-to-end web application security assessment, authentication testing, data extraction, and vulnerability analysis**

\</div>

\<p align="center">   \<img src="[https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000](https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square\&labelColor=C00000)" />   \<img src="[https://img.shields.io/badge/Project-Week%2004%20Final-0070C0?style=flat-square&labelColor=000000](https://img.shields.io/badge/Project-Week%2004%20Final-0070C0?style=flat-square\&labelColor=000000)" />   \<img src="[https://img.shields.io/badge/Type-Penetration%20Testing-C00000?style=flat-square&labelColor=000000](https://img.shields.io/badge/Type-Penetration%20Testing-C00000?style=flat-square\&labelColor=000000)" />   \<img src="[https://img.shields.io/badge/Testing-Black--Box-238F89?style=flat-square&labelColor=000000](https://img.shields.io/badge/Testing-Black--Box-238F89?style=flat-square\&labelColor=000000)" />   \<img src="[https://img.shields.io/badge/Tool-SQL%20Injection-E87500?style=flat-square&labelColor=000000](https://img.shields.io/badge/Tool-SQL%20Injection-E87500?style=flat-square\&labelColor=000000)" />   \<img src="[https://img.shields.io/badge/Tool-Kali%20Linux-404040?style=flat-square&labelColor=C00000&logo=kalilinux&logoColor=white](https://img.shields.io/badge/Tool-Kali%20Linux-404040?style=flat-square\&labelColor=C00000\&logo=kalilinux\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Tool-qpdf-0070C0?style=flat-square&labelColor=000000](https://img.shields.io/badge/Tool-qpdf-0070C0?style=flat-square\&labelColor=000000)" />   \<img src="[https://img.shields.io/badge/Tool-ExifTool-238F89?style=flat-square&labelColor=000000](https://img.shields.io/badge/Tool-ExifTool-238F89?style=flat-square\&labelColor=000000)" />   \<img src="[https://img.shields.io/badge/NetworkWalks-404040?style=flat-square&labelColor=C00000](https://img.shields.io/badge/NetworkWalks-404040?style=flat-square\&labelColor=C00000)" />   \<img src="[https://img.shields.io/badge/Batch-B084-404040?style=flat-square&labelColor=0070C0](https://img.shields.io/badge/Batch-B084-404040?style=flat-square\&labelColor=0070C0)" />   \<img src="[https://img.shields.io/badge/Ethical%20Hacking-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white](https://img.shields.io/badge/Ethical%20Hacking-E87500?style=flat-square\&labelColor=000000\&logo=kalilinux\&logoColor=white)" /> \</p>

---

## 📌 Project Overview

This project focuses on conducting a **full black-box penetration test and vulnerability assessment** against the Mediroza General Hospital web application as part of the Cybersecurity Program at NetworkWalks (Batch B084).

The assessment simulated an external attacker with no prior knowledge of the application's credentials, source code, or internal architecture.

The engagement started with passive reconnaissance and identification of exposed directories, then progressed through authentication testing, SQL injection, password cracking, and post-exploitation analysis.

During the assessment, multiple security weaknesses were identified and chained together to demonstrate how an attacker could gain unauthorized access to confidential patient reports and discover an exposed database backup containing sensitive employee and shareholder information.

The project demonstrates how seemingly minor security issues can combine into a serious security breach when proper access controls, input validation, and data protection measures are missing.

---

## 🎯 Objectives

The main objectives of this project were to:

- Perform a black-box penetration test against an authorized target.
- Identify publicly exposed directories and sensitive paths.
- Analyze authentication behavior and identify username enumeration vulnerabilities.
- Test the patient login portal for SQL injection vulnerabilities.
- Demonstrate the impact of an authentication bypass.
- Retrieve password-protected patient documents through the compromised portal.
- Generate hashes from protected PDF files.
- Recover weak PDF passwords using password-cracking tools.
- Decrypt the recovered PDF documents using qpdf.
- Inspect document metadata for unintentionally exposed information.
- Investigate the discovered backup directory.
- Identify exposed database backups and assess their potential impact.
- Document vulnerabilities with screenshots and supporting evidence.
- Assign risk ratings and provide remediation recommendations.

---

## 🛡️ Scope & Authorization

The engagement was conducted as an authorized educational penetration-testing exercise.

| 🧩 Item                   | ⚙️ Details                              |
| ------------------------- | --------------------------------------- |
| Client / Target           | Mediroza General Hospital               |
| Target Domain             | `medirozahospital.com`                  |
| Assessment Type           | Black-Box Penetration Test              |
| Program                   | NetworkWalks Cybersecurity — Batch B084 |
| Duration                  | 5 Days                                  |
| Authorization             | Written permission secured              |
| Testing Scope             | Target domain only                      |
| Social Engineering        | Not permitted                           |
| Denial-of-Service Testing | Not permitted                           |

**Important:** All activities were restricted to the authorized target and agreed scope. No testing outside the engagement scope was performed.

---

## 🛠️ Tools & Technologies

The following tools and services were used during the assessment.

| 🔧 Tool                           | 🎯 Purpose                                                   |
| --------------------------------- | ------------------------------------------------------------ |
| **Kali Linux**                    | Security testing environment                                 |
| **cURL**                          | Retrieve and inspect `robots.txt` and identify exposed paths |
| **Web Browser**                   | Manual testing of the login portal and exposed directories   |
| **Manual SQL Injection Testing**  | Identify and demonstrate authentication bypass               |
| **NetworkWalks Hash Calculator**  | Generate hashes from password-protected PDF files            |
| **NetworkWalks Password Cracker** | Recover PDF passwords using built-in and custom wordlists    |
| **John the Ripper (JTR)**         | Alternative/reference password-cracking tool                 |
| **OnlineHashCrack**               | Alternative/reference hash-cracking service                  |
| **qpdf**                          | Remove PDF password protection after password recovery       |
| **ExifTool**                      | Inspect PDF metadata and discover embedded comments          |

---

# 🔎 Penetration Testing Methodology

The assessment was divided into four milestones, following an attack progression from initial access to final reporting.

## 🪜 Milestone 1 — Initial Access

### 1. Reconnaissance & Directory Discovery

The assessment began by examining the target's `robots.txt` file using cURL.

The file contained several disallowed paths:

- `/patient/`
- `/staff/`
- `/old/`

These entries did not restrict access to the directories. Instead, they provided useful information about potentially sensitive locations that required further investigation.

**Tool:** cURL

### 2. Username Enumeration

The patient login portal was tested using different usernames.

The application returned different error messages depending on whether the submitted username existed:

- Non-existent username: `username not found`
- Valid username: `incorrect password`

This behavior demonstrated a username enumeration vulnerability, allowing an attacker to identify valid accounts.

### 3. SQL Injection — Authentication Bypass

Further testing revealed that the login form was vulnerable to SQL injection.

Submitting a single quote in the username field produced a raw MySQL syntax error, indicating that user input was being incorporated into SQL queries without proper protection.

Further testing demonstrated that the authentication mechanism could be bypassed, granting unauthorized access to the restricted portal.

After gaining access, three confidential, password-protected patient lab reports were identified and retrieved.

**Milestone 1 Result:** Successful authentication bypass and retrieval of three protected PDF documents.

---

## 🔐 Milestone 2 — Data Extraction & Password Cracking

The three retrieved PDF reports were individually password-protected.

The following process was performed:

1. Generate the hash of each protected PDF using the NetworkWalks Hash Calculator.
2. Submit each hash to the NetworkWalks Password Cracker.
3. Attempt password recovery using the built-in default wordlist.
4. Use a larger custom wordlist when the default wordlist failed.
5. Decrypt the recovered PDF files using qpdf.

### Password Recovery Results

| 📄 Document            | 🔎 Hash Generation | 🔓 Password Recovery             |
| ---------------------- | ------------------ | -------------------------------- |
| `patient_report_1.pdf` | Completed          | Recovered using default wordlist |
| `patient_report_2.pdf` | Completed          | Recovered using default wordlist |
| `patient_report_3.pdf` | Completed          | Recovered using custom wordlist  |

The first two PDF passwords were recovered immediately using the default wordlist.

The third document required a larger custom wordlist, demonstrating that its password was comparatively stronger but still recoverable.

After recovering the passwords, qpdf was used to remove the PDF password protection and access the document contents.

**Milestone 2 Result:** All three password-protected PDF documents were successfully decrypted.

---

## 🗂️ Milestone 3 — Critical Data Exposure

### 1. PDF Metadata Analysis

After decrypting the third PDF, its metadata was inspected using ExifTool.

An internal developer comment was discovered:

`DB backup moved to /old before site migration, do not delete`

This comment revealed the location of a potentially sensitive database backup.

It also connected the discovery to the `/old/` directory previously identified during reconnaissance.

### 2. Exposed Database Backup

The `/old` directory was accessed through the browser.

Directory listing was enabled, allowing files within the directory to be viewed without authentication.

Among the exposed files was:

`mediroza_db_backup_2019.sql`

The database backup was downloadable without authentication and contained sensitive hospital information, including employee salary records and shareholder details.

**Milestone 3 Result:** Discovery of an exposed, unprotected database backup containing sensitive corporate and employee financial information.

---

## 📊 Findings & Risk Assessment

The assessment identified eight security findings.

The following table summarizes their severity and potential impact.

| # | 🔍 Vulnerability                                    | 🚨 Risk     |
| - | --------------------------------------------------- | ----------- |
| 1 | Sensitive paths disclosed via `robots.txt`          | 🟢 Low      |
| 2 | Username enumeration on login portal                | 🟡 Medium   |
| 3 | SQL Injection — Authentication Bypass               | 🔴 Critical |
| 4 | Unauthorized access to confidential patient reports | 🔴 Critical |
| 5 | Weak PDF passwords                                  | 🟠 High     |
| 6 | Sensitive information disclosed in file metadata    | 🟡 Medium   |
| 7 | Directory listing enabled on `/old`                 | 🟠 High     |
| 8 | Unprotected database backup exposed publicly        | 🔴 Critical |

### Risk Distribution

| 🚨 Severity | Findings |
| ----------- | -------- |
| 🔴 Critical | 3        |
| 🟠 High     | 2        |
| 🟡 Medium   | 2        |
| 🟢 Low      | 1        |
| **Total**   | **8**    |

The most severe findings were the SQL injection authentication bypass, unauthorized access to confidential patient reports, and publicly exposed database backup.

Together, these vulnerabilities demonstrated a serious risk to patient confidentiality and internal hospital information.

---

## 📸 Evidence & Screenshots

Screenshots were collected throughout the assessment to document the testing process and support the identified findings.

| 📷 Screenshot | 📝 Evidence                                                                          |
| ------------- | ------------------------------------------------------------------------------------ |
| ![Screenshot 1](Screenshot-1.png)  | cURL output showing the target's `robots.txt` entries                                |
| ![Screenshot 2](Screenshot-2.png)  | Patient portal after successful authentication bypass, showing the three lab reports |
| ![Screenshot 3](Screenshot-3.png)  | Hash generation for `patient_report_1.pdf`                                           |
| ![Screenshot 4](Screenshot-4.png)  | Password recovery for `patient_report_1.pdf`                                         |
| ![Screenshot 5](Screenshot-5.png)  | Hash generation for `patient_report_2.pdf`                                           |
| ![Screenshot 6](Screenshot-6.png)  | Password recovery for `patient_report_2.pdf`                                         |
| ![Screenshot 7](Screenshot-7.png)  | Hash generation for `patient_report_3.pdf`                                           |
| ![Screenshot 8](Screenshot-8.png)  | Password recovery using a custom wordlist                                            |
| ![Screenshot 9](Screenshot-9.png)  | qpdf commands showing the decrypted PDF documents                                    |
| ![Screenshot 10](Screenshot-10.png) | ExifTool output revealing the `/old` directory reference                             |
| ![Screenshot 11](Screenshot-11.png) | `/old` directory listing showing the exposed SQL database backup                     |

*Screenshots should be added to the repository with filenames matching the references above. Sensitive patient information, passwords, and personal or financial records must be redacted before publishing evidence publicly.*

---

## 🛠️ Recommendations & Remediation

The following measures were identified as necessary to address the vulnerabilities:

1. **Prevent SQL Injection:** Use parameterized queries and prepared statements for all database operations.
2. **Prevent Username Enumeration:** Return generic authentication error messages regardless of whether a username exists.
3. **Strengthen PDF Passwords:** Enforce strong password policies and avoid common or dictionary-based passwords.
4. **Protect Document Metadata:** Remove internal comments, author notes, and sensitive metadata before publishing documents.
5. **Disable Directory Listing:** Disable directory browsing and remove sensitive directories such as `/old` from the public web root.
6. **Secure Database Backups:** Store backups outside publicly accessible directories, encrypt them, and restrict access.
7. **Review robots.txt:** Never rely on `robots.txt` to protect sensitive directories or files.
8. **Perform Regular Security Assessments:** Conduct authorized penetration testing and code reviews to identify vulnerabilities before deployment.
9. **Implement Secure Data Retention:** Remove outdated and unnecessary backups, including forgotten legacy database files.

---

## 💡 What I Learned

Through this final project, I gained practical experience in conducting an end-to-end black-box penetration test.

The most important concepts and skills I developed include:

### 1. Reconnaissance & Information Gathering

I learned how publicly available information, including `robots.txt` entries, can reveal potentially sensitive application paths.

### 2. Authentication Vulnerabilities

I gained practical experience identifying username enumeration and understanding how SQL injection can compromise authentication mechanisms.

### 3. Password Cracking

I learned how to generate hashes from protected PDF documents, use wordlists to recover passwords, and understand the importance of strong password policies.

### 4. Document Metadata Analysis

I learned how metadata can unintentionally expose internal comments and sensitive information that may help an attacker discover additional targets.

### 5. Post-Exploitation Analysis

I learned how to investigate exposed directories and assess the impact of publicly accessible database backups.

### 6. Vulnerability Assessment & Reporting

I gained experience documenting security findings, collecting evidence, assigning risk ratings, and preparing actionable remediation recommendations.

### 7. Attack Chain Analysis

One of the most important lessons was understanding how multiple vulnerabilities can be chained together.

A seemingly minor information disclosure can lead to the discovery of sensitive resources, while authentication flaws and inadequate access controls can turn those discoveries into a serious data breach.

---

## 🔐 Security & Ethical Use

This project was conducted strictly as part of an authorized cybersecurity training exercise.

All testing was performed within the agreed scope and with written permission.

The techniques demonstrated in this project are intended for educational purposes and authorized security assessments only.

**Never test, access, or exploit systems without explicit written permission from their owners.**

---

## 🔗 Tools & Resources

- **NetworkWalks:** [https://networkwalks.com/](https://networkwalks.com/)
- **NetworkWalks Hash Calculator:** [https://networkwalks.com/hash-calculator](https://networkwalks.com/hash-calculator)
- **NetworkWalks Password Cracker:** [https://networkwalks.com/password-cracker](https://networkwalks.com/password-cracker)
- **Kali Linux:** [https://www.kali.org/](https://www.kali.org/)
- **qpdf:** [https://qpdf.sourceforge.io/](https://qpdf.sourceforge.io/)
- **ExifTool:** [https://exiftool.org/](https://exiftool.org/)
- **John the Ripper:** [https://www.openwall.com/john/](https://www.openwall.com/john/)

---

**NetworkWalks – Cybersecurity Program | Batch B084**
