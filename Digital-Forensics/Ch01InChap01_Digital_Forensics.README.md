# DIGITAL FORENSIC INVESTIGATION REPORT

## Examination of Ch01InChap01.dd Using Autopsy 2.24

| Report Information | Details |
|---|---|
| Student Name | MARIAM BLESSING AJAO |
| Investigation Title | Digital Forensic Examination of Ch01InChap01.dd |
| Case Name | Ch01InChap01 |
| Host Name | host1 |
| Forensic Tool | Autopsy 2.24 |
| Operating System | Kali Linux |
| Evidence Image | Ch01InChap01.dd |
| Working Image | Ch01InChap01_working.dd |
| Image Format | Raw |
| Investigation Status | Initial examination completed; further analysis pending |

---

## 1. INTRODUCTION

Digital forensics is the process of identifying, collecting, preserving, examining and reporting digital evidence in a manner that maintains its integrity and supports reliable investigation.

This practical exercise involved the examination of a forensic disk image named `Ch01InChap01.dd` using Autopsy 2.24 in a Kali Linux environment.

The purpose of the exercise was to demonstrate the use of a digital forensic investigation tool to examine a disk image, identify deleted files, recover relevant office documents, conduct keyword searches, preserve investigation activities, verify evidence integrity and prepare a technical forensic report.

A working copy of the evidence image was used during the import process. This approach helped reduce the risk of directly modifying the original evidence.

This report documents the investigation environment, initial troubleshooting, case creation, host creation, evidence image importation, hash information, analysis interface and the results of the examination activities performed.

## 2. OBJECTIVES OF THE INVESTIGATION

The main objectives of the practical exercise were:

1. To set up and launch Autopsy successfully.
2. To create a new forensic investigation case.
3. To create a host within the investigation.
4. To import the supplied forensic disk image.
5. To calculate and record the evidence image hash.
6. To examine the file system and identify relevant files.
7. To identify deleted files and attempt recovery where possible.
8. To recover relevant office documents.
9. To perform keyword searches.
10. To preserve investigation records and document the examination process.
11. To verify evidence integrity.
12. To prepare a technical forensic report documenting the results.

## 3. INVESTIGATION ENVIRONMENT AND TOOLS

The investigation was conducted using Kali Linux and Autopsy 2.24.

The following tools and resources were used:

| Tool or Resource | Purpose |
|---|---|
| Kali Linux | Operating system used for the investigation |
| Autopsy 2.24 | Digital forensic examination |
| Firefox | Accessing the Autopsy web interface |
| Terminal | Running commands and troubleshooting |
| Forensic disk image | Evidence source for examination |
| MD5 hashing | Recording the image hash calculated during import |

### 3.1 Evidence Image Location

The working image used during the investigation was located at:

`/home/kali/ICDFA_Forensics_Lab/Ch01InChap01/working_image/Ch01InChap01_working.dd`

The original evidence image was not intentionally used as the working examination copy.

## 4. AUTOPSY INSTALLATION AND INITIAL TROUBLESHOOTING

Autopsy was launched from the Kali Linux terminal using:

```bash
autopsy
```

During the initial launch, the following error appeared:

```text
Can't open log: autopsy.log at /usr/share/autopsy/lib/Print.pm line 383.
```

Firefox was then opened, and the following address was entered:

`http://localhost:9999/autopsy`

Initially, the browser could not connect because the Autopsy service had not started successfully.

### 4.1 Identifying the Permissions Problem

The Autopsy configuration file was located at:

`/usr/share/autopsy/conf.pl`

The evidence locker directory was:

`/var/lib/autopsy/`

An examination of the directory showed that it was owned by the root user:

```text
drwxr-xr-x 2 root root 4096 Feb 22 2024 /var/lib/autopsy
```

This indicated that the Kali user did not have the required write permissions.

### 4.2 Correcting the Permissions

The following command was used to change the directory ownership:

```bash
sudo chown -R kali:kali /var/lib/autopsy
```

A write-permission test was performed afterwards.

The directory became writable by the Kali user.

Autopsy was restarted, and the application successfully opened in Firefox.

**Result:** The initial startup and permissions problem was resolved.

## 5. CREATION OF THE INVESTIGATION CASE

After Autopsy opened successfully, a new investigation case was created.

The following information was entered:

| Case Field | Information |
|---|---|
| Case Name | Ch01InChap01 |
| Case Description | Investigation of Ch01InChap01 |
| Investigator Name | MARIAM_BLESSING_AJAO |

Autopsy created the case directory:

```text
/var/lib/autopsy/Ch01InChap01/
```

The case configuration file was created at:

```text
/var/lib/autopsy/Ch01InChap01/case.aut
```

**Result:** The investigation case was successfully created.

## 6. CREATION OF THE HOST

After creating the investigation case, a host was added.

The following details were used:

| Host Field | Information |
|---|---|
| Host Name | host1 |
| Description | Not specified |
| Time Zone | Not specified |
| Timeskew Adjustment | 0 |
| Alert Hash Database | Not specified |
| Ignore Hash Database | Not specified |

The host directory was created at:

```text
/var/lib/autopsy/Ch01InChap01/host1/
```

The host configuration file was saved at:

```text
/var/lib/autopsy/Ch01InChap01/host1/host.aut
```

**Result:** The host was successfully created and associated with the investigation case.

## 7. IMPORTING THE FORENSIC DISK IMAGE

The next stage involved adding the forensic disk image to the investigation.

A working copy of the image was selected:

```text
/home/kali/ICDFA_Forensics_Lab/Ch01InChap01/working_image/Ch01InChap01_working.dd
```

The following import settings were selected:

| Setting | Selected Value |
|---|---|
| Image Type | Disk |
| Import Method | Symlink |
| Volume System Type | DOS |
| Calculate Image Hash | Enabled |
| Verify Hash After Importing | Checked |

During importation, Autopsy displayed a warning that it could not automatically determine the volume system type.

The DOS option was selected to continue the import process.

### 7.1 Image Hash Calculation

The option to calculate the image hash was enabled.

Autopsy displayed the following output:

```text
Calculating MD5 (this could take a while)

Current MD5: A117773BCF1C88EC0ABBE0A349F8BCB

Testing partitions

Linking image(s) into evidence locker

Image file added with ID img1

Disk image (type dos) added with ID vol1
```

The MD5 hash recorded during import was:

```text
A117773BCF1C88EC0ABBE0A349F8BCB
```

The image was successfully added to the investigation.

**Result:** The working disk image was successfully imported into Autopsy.

## 8. CONFIRMATION OF THE IMPORTED IMAGE

After the import process, the host page displayed the imported image information.

The following details were confirmed:

| Property | Recorded Information |
|---|---|
| Case Name | Ch01InChap01 |
| Host Name | host1 |
| Image Name | Ch01InChap01_working.dd |
| Image Format | Raw |
| Image Type | Disk |
| Volume System Type | DOS |
| Image ID | img1 |
| Volume ID | vol1 |

The image was linked into the Autopsy evidence locker.

The use of a working image helped separate the examination activities from the original evidence source.

## 9. ACCESSING THE FORENSIC ANALYSIS INTERFACE

After confirming that the image had been imported, the image was selected and the ANALYZE option was opened.

The analysis interface displayed the following tabs:

- FILE ANALYSIS
- KEYWORD SEARCH
- FILE TYPE
- IMAGE DETAILS
- META DATA
- DATA UNIT
- HELP
- CLOSE

The interface displayed the instruction:

```text
To start analyzing this volume, choose an analysis mode from the tabs above.
```

This confirmed that the image had been opened in the analysis environment.

## 10. FILE ANALYSIS INTERFACE

An attempt was made to access the FILE ANALYSIS tab.

However, the tab did not respond as expected when clicked.

Other tabs, including KEYWORD SEARCH, IMAGE DETAILS, DATA UNIT, HELP and CLOSE, were confirmed to be accessible.

The FILE ANALYSIS navigation problem was not resolved during the documented examination.

Consequently, the file system contents were not successfully examined through this section.

No deleted files or recovered office documents can be confirmed from the activities documented so far.

## 11. EXAMINATION OF DATA UNIT MODE

The DATA UNIT tab was opened to inspect the available data unit interface.

The following information was displayed:

| Field | Displayed Value |
|---|---|
| Unit Number | Blank |
| Number of Units | 1 |
| Unit Size | 512 |
| Lazarus Addr | Unchecked |
| View Button | Available |

The interface displayed the following instruction:

```text
Here you can view the contents of any Unit in the file system.
Enter the address in the field on the left.
```

The displayed unit size was 512 bytes.

The DATA UNIT interface was successfully accessed. However, an individual unit number was not entered, and the View button was not used.

Therefore, no individual data unit contents were examined or interpreted.

**Result:** The DATA UNIT mode was accessed successfully, and its displayed information was recorded.

## 12. EVIDENCE INTEGRITY AND HASH INFORMATION

Evidence integrity is an important requirement in digital forensic investigations.

A forensic examiner must take reasonable steps to ensure that evidence remains unchanged during examination and that any changes can be detected.

During this investigation:

- A working copy of the disk image was selected for examination.
- The original evidence image was not intentionally used as the working examination copy.
- Autopsy calculated an MD5 hash during image importation.
- The hash value was recorded.
- The option to verify the hash after importing was checked.
- The image was successfully added to the case.

### 12.1 Recorded MD5 Hash

```text
A117773BCF1C88EC0ABBE0A349F8BCB
```

The available import output confirms that Autopsy calculated this hash.

However, a separate successful hash verification result has not yet been documented. A comparison with an independently calculated hash is still required before making a final claim that the evidence integrity has been verified.

### 12.2 Importance of Hashing

Hashing is useful in digital forensics because it produces a value that can be used to check whether a file or disk image has changed.

If the same hashing algorithm produces matching hash values before and after a transfer or examination, this supports the conclusion that the data has remained unchanged.

For this investigation, the recorded MD5 value provides an initial reference for further integrity checks.

## 13. FORENSIC FINDINGS

Based on the activities completed and documented, the following findings can be reported.

### Finding 1: Autopsy Successfully Started

The initial Autopsy startup problem was resolved after correcting the permissions of the evidence locker directory.

### Finding 2: Investigation Case Successfully Created

The case `Ch01InChap01` was successfully created in Autopsy.

### Finding 3: Host Successfully Created

The host `host1` was successfully created and associated with the investigation.

### Finding 4: Disk Image Successfully Imported

The working image `Ch01InChap01_working.dd` was successfully imported into Autopsy.

### Finding 5: MD5 Hash Calculated

Autopsy calculated and displayed the following MD5 hash during importation:

`A117773BCF1C88EC0ABBE0A349F8BCB`

### Finding 6: Analysis Interface Accessed

The forensic analysis interface was successfully opened.

### Finding 7: DATA UNIT Mode Accessed

The DATA UNIT mode was opened, and the displayed unit size was 512 bytes.

### Finding 8: File Analysis Remains Incomplete

The FILE ANALYSIS tab did not respond as expected. Therefore, file examination, deleted-file identification and document recovery have not been established.

### Finding 9: Keyword Search Results Not Yet Available

Although the KEYWORD SEARCH tab was accessible, no completed keyword search results have been documented.

### Finding 10: Independent Hash Verification Still Required

The hash calculation was recorded, but a separate successful verification result has not been documented.

## 14. INVESTIGATION LIMITATIONS

The following limitations affected the documented examination:

1. The FILE ANALYSIS tab did not respond as expected.
2. The contents of individual data units were not examined.
3. Deleted files have not yet been identified.
4. Relevant office documents have not yet been recovered.
5. No completed keyword search results are available.
6. An independent comparison of the image hash has not yet been documented.
7. The final forensic findings are therefore limited to the setup, importation and initial analysis activities completed.

These limitations must be addressed before the investigation can be considered fully complete in relation to all the original practical objectives.

## 15. SUMMARY OF ACTIVITIES

| No. | Activity | Status |
|---|---|---|
| 1 | Launch Autopsy | Completed |
| 2 | Resolve Autopsy permissions issue | Completed |
| 3 | Access Autopsy through Firefox | Completed |
| 4 | Create investigation case | Completed |
| 5 | Create host | Completed |
| 6 | Select working disk image | Completed |
| 7 | Import forensic disk image | Completed |
| 8 | Calculate MD5 hash during import | Completed |
| 9 | Confirm imported image | Completed |
| 10 | Open analysis interface | Completed |
| 11 | Access DATA UNIT mode | Completed |
| 12 | Record DATA UNIT information | Completed |
| 13 | Resolve FILE ANALYSIS navigation issue | Pending |
| 14 | Examine file system contents | Pending |
| 15 | Identify deleted files | Pending |
| 16 | Recover relevant office documents | Pending |
| 17 | Perform keyword searches | Pending |
| 18 | Record recovered-file information | Pending |
| 19 | Independently verify image hash | Pending |
| 20 | Complete final forensic examination | Pending |

## 16. CONCLUSION

This practical exercise demonstrated the initial stages of conducting a digital forensic investigation using Autopsy 2.24 in Kali Linux.

The initial application startup problem was resolved by correcting the permissions of the Autopsy evidence locker directory.

A new investigation case named `Ch01InChap01` and a host named `host1` were successfully created.

The working disk image, `Ch01InChap01_working.dd`, was imported successfully. Autopsy calculated and displayed an MD5 hash of:

```text
A117773BCF1C88EC0ABBE0A349F8BCB
```

The forensic analysis interface was accessed, and the DATA UNIT mode was opened successfully.

However, the FILE ANALYSIS navigation issue prevented the documented examination from progressing to file system analysis. Deleted-file identification, office document recovery and keyword searches remain outstanding. Independent hash verification also requires further documentation.

The results in this report therefore establish the successful completion of the initial setup, case creation, host creation, evidence importation and initial analysis stages. Additional examination is required to achieve all the original objectives of the practical exercise.

The investigation should only be considered fully complete after the outstanding analysis activities have been performed, documented and supported with appropriate evidence.

---

## 17. REPORT DECLARATION

This report has been prepared to document the forensic activities performed during the examination of `Ch01InChap01.dd` using Autopsy 2.24.

The report distinguishes between activities completed, observations recorded and examination tasks that remain outstanding. No unsupported claims about recovered files, deleted data or completed keyword searches have been included.

**Prepared By:** MARIAM BLESSING AJAO  
**Investigation Case:** Ch01InChap01  
**Forensic Tool:** Autopsy 2.24  
**Report Type:** Digital Forensic Examination Report
