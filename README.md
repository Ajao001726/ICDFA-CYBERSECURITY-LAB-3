# DIGITAL FORENSICS PRACTICAL REPORT

## Examination and Recovery of Deleted Files Using Autopsy and The Sleuth Kit

---

## STUDENT INFORMATION

| Particulars | Details |
|---|---|
| Student Name | MARIAM AJAO |
| Registration Number | C11/26/FCDF/17166 |
| Course | Digital Forensics |
| Practical Exercise | Examination and Recovery of Deleted Files |
| Evidence Image | Ch01InChap01.dd |
| Operating System | Kali Linux |
| Date | 4 December 2026 |
| Forensic Tools | The Sleuth Kit 4.14.0 and Autopsy 2.24 |
| Investigation Status | Command-line examination and recovery completed; some Autopsy analysis and integrity verification remain outstanding |

---

# 1. INTRODUCTION

This practical exercise involved the examination of a forensic disk image named `Ch01InChap01.dd` using digital forensic tools available in Kali Linux.

The main purpose of the exercise was to understand how digital forensic investigators examine storage images, identify deleted files, recover relevant evidence, calculate cryptographic hashes, examine recovered documents and properly document their findings.

The practical involved the use of The Sleuth Kit (TSK), including commands such as `img_stat`, `mmls`, `fsstat`, `fls`, `istat`, `icat`, `blkcat` and `tsk_recover`.

Autopsy 2.24 was also used for graphical forensic examination. LibreOffice Calc was installed to examine a recovered Microsoft Excel spreadsheet.

The original forensic image was preserved, and a separate working copy was created for examination. The use of a working copy helped reduce the risk of accidentally modifying the original evidence.

This report documents the preparation of the forensic workspace, examination of the file system, identification and recovery of deleted files, hash calculations, spreadsheet examination and the additional activities performed using Autopsy.

# 2. OBJECTIVES OF THE INVESTIGATION

The objectives of this practical were to:

1. Prepare and organise a digital forensic examination workspace.
2. Identify and preserve the original forensic image.
3. Create a separate working copy of the forensic image.
4. Examine the image structure and identify its file system.
5. Identify existing and deleted files.
6. Locate the metadata address of a specified file.
7. Recover files using different Sleuth Kit tools.
8. Calculate and compare MD5 and SHA-256 hashes.
9. Examine a recovered Microsoft Excel spreadsheet.
10. Create a forensic case and host in Autopsy.
11. Import the working forensic image into Autopsy.
12. Access the Autopsy forensic analysis interface.
13. Document the examination process and findings.
14. Identify outstanding analysis and verification activities.

# 3. TOOLS AND INVESTIGATION ENVIRONMENT

The investigation was conducted using Kali Linux.

The following tools and resources were used:

| Tool | Purpose |
|---|---|
| Kali Linux | Digital forensic examination environment |
| The Sleuth Kit 4.14.0 | File system analysis and file recovery |
| Autopsy 2.24 | Graphical forensic examination |
| LibreOffice Calc | Examination of the recovered Excel spreadsheet |
| `img_stat` | Examination of image information |
| `mmls` | Examination of partition layout |
| `fsstat` | Examination of file system information |
| `fls` | Listing existing and deleted files |
| `istat` | Examination of file metadata |
| `icat` | Extraction of files using metadata addresses |
| `blkcat` | Extraction of data units from the image |
| `tsk_recover` | Recovery of files from the image |
| `md5sum` | MD5 hash calculation |
| `sha256sum` | SHA-256 hash calculation |
| Nano | Creation and editing of examination notes |
| Firefox | Accessing the Autopsy web interface |

# 4. PREPARATION OF THE FORENSIC WORKSPACE

A working directory was created in the Kali Linux home directory.

The main directory was:

```text
~/ICDFA_Forensics_Lab/Ch01InChap01/
```

The following subdirectories were created:

- `original_image`
- `working_image`
- `recovered_files`
- `autopsy`
- `screenshots`
- `command_logs`
- `reports`
- `hashes`
- `worksheet`

These directories were created to organise the original evidence, working copy, recovered files, screenshots, command outputs, reports and hash records.

The forensic image was downloaded from the supplied Dropbox location and saved as:

```text
original_image/Ch01InChap01.dd
```

The original image was protected against accidental modification using:

```bash
chmod 444
```

This changed the file permissions to read-only for the owner, group and other users.

A separate working copy was created and saved as:

```text
working_image/Ch01InChap01_working.dd
```

The working copy was used for the forensic examination instead of directly working on the original image.

# 5. VERIFICATION OF THE FORENSIC IMAGE

Cryptographic hashing was used to record and compare the integrity of the original and working images.

The original image hashes recorded during the initial examination were:

**Original Image MD5:**

```text
a117773bcf1fc88ec0ab8e0a349fbbcb
```

**Original Image SHA-256:**

```text
3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122
```

The SHA-256 hash of the working copy was also calculated and reported to match the original image's SHA-256 hash.

This supported the conclusion that the working copy was identical to the original image at the time of that comparison.

## 5.1 Image Size and Identification

The image size was:

```text
1,474,560 bytes
```

The file identification command reported:

```text
DOS/MBR boot sector, sectors 2880, FAT 12 bit
```

This indicated that the image contained a FAT12 file system.

## 5.2 Hash Discrepancy Requiring Further Verification

During the later Autopsy import, Autopsy displayed a different MD5 value:

```text
A117773BCF1C88EC0ABBE0A349F8BCB
```

This value does not match the MD5 value recorded during the initial examination:

```text
a117773bcf1fc88ec0ab8e0a349fbbcb
```

The difference must be investigated before the image integrity can be considered fully established.

Possible areas to check include:

- Whether both tools examined exactly the same image file.
- Whether the original and working image paths were correct.
- Whether the recorded MD5 values were copied accurately.
- Whether the image changed between the two calculations.
- Whether a fresh MD5 and SHA-256 calculation produces consistent results.

The SHA-256 comparison previously reported should also be repeated if necessary to confirm the identity of the original and working images.

**Important:** The MD5 discrepancy has been documented rather than treated as a successful match.

# 6. FILE SYSTEM EXAMINATION USING THE SLEUTH KIT

The Sleuth Kit tools were used to examine the forensic image and identify its file system structure.

## 6.1 Image Statistics Using img_stat

The `img_stat` command was used to obtain basic information about the forensic image.

Command:

```bash
img_stat working_image/Ch01InChap01_working.dd
```

The examination identified the image as a raw image with a total size of 1,474,560 bytes.

The reported sector size was 512 bytes.

**Finding:** The image was recognised as a raw disk image.

## 6.2 Partition Examination Using mmls

The `mmls` command was used to examine the partition layout.

Command:

```bash
mmls working_image/Ch01InChap01_working.dd
```

No conventional partition entries were displayed.

Further examination using `fsstat` showed that the FAT12 file system began at sector 0.

Therefore, subsequent Sleuth Kit examination commands were performed without a partition offset.

**Finding:** The file system examination indicated that the FAT12 file system started at the beginning of the image.

## 6.3 File System Information Using fsstat

The following command was executed:

```bash
fsstat working_image/Ch01InChap01_working.dd
```

The output identified the file system as FAT12.

Important findings included:

| File System Property | Finding |
|---|---|
| File System Type | FAT12 |
| Sector Size | 512 bytes |
| Boot Sector | Sector 0 |
| FAT 0 | Sectors 1–9 |
| FAT 1 | Sectors 10–18 |
| Root Directory | Sectors 19–32 |
| Data Area | Sectors 19–2879 |
| Cluster Area | Sectors 33–2879 |

This information helped establish the structure of the file system before examining its contents.

# 7. IDENTIFICATION OF EXISTING AND DELETED FILES

The `fls` command was used to list files contained in the forensic image.

Command:

```bash
fls -r -p working_image/Ch01InChap01_working.dd
```

The examination identified the following files:

| Metadata Address | Filename | Status |
|---|---|---|
| 5 | Client Info.mdb | Allocated |
| 8 | Billing Letter.doc | Deleted |
| 11 | confirmation.txt | Deleted |
| 13 | Income.xls | Allocated |
| 15 | letter1.txt | Deleted |
| 17 | Regrets.doc | Deleted |

Four deleted files were identified:

1. Billing Letter.doc
2. confirmation.txt
3. letter1.txt
4. Regrets.doc

The allocated files identified were:

1. Client Info.mdb
2. Income.xls

## 7.1 Listing Deleted Files

A separate deleted-file listing was obtained using:

```bash
fls -r -d -p working_image/Ch01InChap01_working.dd
```

The output confirmed the four deleted entries.

## 7.2 Locating Income.xls

A search was performed for `INCOME.XLS` using:

```bash
fls -r -p working_image/Ch01InChap01_working.dd | grep -i 'INCOME.XLS'
```

The output identified:

```text
r/r 13: Income.xls
```

This showed that `Income.xls` was an allocated file with metadata address 13.

**Finding:** The examination identified six files in total, consisting of four deleted files and two allocated files.

# 8. EXAMINATION OF INCOME.XLS METADATA

The `istat` command was used to examine the metadata information associated with `Income.xls`.

Command:

```bash
istat working_image/Ch01InChap01_working.dd 13
```

The following information was obtained:

| Attribute | Finding |
|---|---|
| Metadata Address | 13 |
| Allocation Status | Allocated |
| File Type | File |
| File Attribute | Archive |
| Filename | INCOME.XLS |
| File Size | 13,824 bytes |
| Written | 9 December 2005, 06:52:18 EST |
| Accessed | 9 December 2005, 00:00:00 EST |
| Created | 9 December 2005, 06:59:07 EST |
| Data Sectors | 285–311 |

The file occupied 27 sectors.

Since each sector contained 512 bytes:

```text
27 × 512 = 13,824 bytes
```

This calculation agreed with the file size reported by `istat`.

**Finding:** The metadata examination identified `Income.xls` as an allocated Microsoft Excel file with a size of 13,824 bytes.

# 9. FILE RECOVERY USING ICAT

The `icat` command was used to recover `Income.xls` using its metadata address.

The recovered file was saved in:

```text
recovered_files/icat/INCOME.XLS
```

Command:

```bash
icat working_image/Ch01InChap01_working.dd 13 > recovered_files/icat/INCOME.XLS
```

The recovered file size was 13,824 bytes.

The `file` command was used to identify the recovered file type.

The output identified it as:

```text
Composite Document File V2 Document
```

The file information also identified Microsoft Excel as the application associated with the document.

## 9.1 Recovered File Hashes

The following hashes were recorded for the recovered file.

**MD5:**

```text
6a2e65afc5af4fc5f9da2859df134eac
```

**SHA-256:**

```text
8d7cd7204d3dae161a8fa879e184865b3bc4a57a4e688abd522a9ff03f62252d
```

The hash values were saved in the hashes directory.

**Finding:** The Excel file was successfully extracted using its metadata address.

# 10. FILE RECOVERY USING BLKCAT

The `blkcat` command was used to extract the data units associated with `Income.xls`.

The sector range identified through `istat` was 285–311.

The raw extraction command used was:

```bash
blkcat working_image/Ch01InChap01_working.dd 285 27 > recovered_files/INCOME_BLKCAT.bin
```

The extracted file size was 13,824 bytes.

The MD5 and SHA-256 hashes were calculated.

**MD5:**

```text
6a2e65afc5af4fc5f9da2859df134eac
```

**SHA-256:**

```text
8d7cd7204d3dae161a8fa879e184865b3bc4a57a4e688abd522a9ff03f62252d
```

These hashes matched the hashes of the file recovered using `icat`.

This demonstrated that the raw data extracted using `blkcat` was identical to the file extracted using `icat`.

**Finding:** Both extraction methods produced matching contents for `Income.xls`.

# 11. FILE RECOVERY USING TSK_RECOVER

The `tsk_recover` command was used to recover files from the forensic image.

A destination directory was created:

```text
recovered_files/tsk_recover/
```

The following command was executed:

```bash
tsk_recover -e -v working_image/Ch01InChap01_working.dd recovered_files/tsk_recover
```

The `-e` option was used to recover all files, including allocated and unallocated files.

The recovery output reported:

```text
Files Recovered: 6
```

Six files were recovered:

1. Billing Letter.doc
2. confirmation.txt
3. letter1.txt
4. Regrets.doc
5. Income.xls
6. Client Info.mdb

The recovery output also displayed some file-system detection and invalid directory-entry messages before processing the FAT file system.

Despite these messages, the recovery process completed and reported six recovered files.

## 11.1 Hash Verification of Recovered Files

The MD5 and SHA-256 hashes of the recovered files were calculated.

### SHA-256 Results

| Recovered File | SHA-256 |
|---|---|
| Billing Letter.doc | `7eefeb4187bb551f366da33bcab5b7224f905bb98f37797c28f183f72aec2e99` |
| letter1.txt | `341065fc2c2168e246aa9a346439dfa4e64c55de4b1b8ecc78eb4bb3206545f` |
| Income.xls | `8d7cd7204d3dae161a8fa879e184865b3bc4a57a4e688abd522a9ff03f62252d` |
| Client Info.mdb | `e0e66e37079c0e429c7ad8436adc68276a71f2b51be2ccda5392ece9ef416809` |
| Regrets.doc | `109048540a0a1a452f9346522a325219b471eae41b85a6298890e94ae750b965` |
| confirmation.txt | `51b981e09b72739fac67c2d0124a2603cae8c35e075f5e2f66f5bad03d53afcc0` |

### MD5 Results

| Recovered File | MD5 |
|---|---|
| Billing Letter.doc | `9fe241d0dde27e83442010b3eee5ad32` |
| letter1.txt | `49f68104660a091a4c015e86f3151237` |
| Income.xls | `6a2e65afc5af4fc5f9da2859df134eac` |
| Client Info.mdb | `eccbad3940b179265dc597b79356770` |
| Regrets.doc | `ebcfbf22bdf81a60f6a16709d30c1dad` |
| confirmation.txt | `18e391549e4a8bc990b264f590fb33bb` |

The hash records were saved in:

```text
hashes/tsk_recover_SHA256.txt
hashes/tsk_recover_MD5.txt
```

The hashes for `Income.xls` recovered using `tsk_recover`, `icat` and `blkcat` were identical.

This provided additional support that the three recovery methods produced matching contents for that file.

# 12. EXAMINATION OF THE RECOVERED EXCEL SPREADSHEET

LibreOffice was initially unavailable on the Kali Linux system.

It was subsequently installed using the package manager.

The installation was confirmed using:

```bash
which libreoffice
```

The output was:

```text
/usr/bin/libreoffice
```

A separate examination directory was created:

```text
recovered_files/examination/
```

The recovered Excel file was copied into this directory using:

```bash
cp ~/ICDFA_Forensics_Lab/Ch01InChap01/recovered_files/icat/INCOME.XLS ~/ICDFA_Forensics_Lab/Ch01InChap01/recovered_files/examination/INCOME_working.xls
```

The copy was confirmed using:

```bash
ls -lh
```

The output showed that `INCOME_working.xls` was approximately 14 KB.

The working copy was then opened using LibreOffice Calc.

The original recovered evidence file was kept separate from the examination copy.

## 12.1 Spreadsheet Findings

The spreadsheet contained a worksheet titled:

**January Cash Flow**

The visible worksheet tabs were:

- January
- February
- March

The January worksheet contained five client records.

The columns were:

1. Name
2. Income
3. Setup
4. Contact Confirmation
5. Total

The spreadsheet showed the following financial summary:

| Description | Amount |
|---|---:|
| Total Income | $2,500.00 |
| Total Setup | $695.00 |
| Total Contact Confirmation | $750.00 |
| Grand Total | $3,945.00 |

## 12.2 Observations

The following observations were recorded:

1. The contact confirmation fee was fixed at $150.00 for each of the five clients.
2. Income values were either $450.00 or $575.00.
3. Setup charges varied between $75.00 and $250.00.
4. Earnest Bell had a total of $850.00, ranking second.
5. Laura Roper had the lowest total of $675.00.
6. Randall Watson had the highest total of $900.00.

The individual totals were:

| Client | Total |
|---|---:|
| Laura Roper | $675.00 |
| Earnest Bell | $850.00 |
| Third client | $800.00 |
| Fourth client | $720.00 |
| Randall Watson | $900.00 |
| **Grand Total** | **$3,945.00** |

The combined total was:

```text
$675.00 + $850.00 + $800.00 + $720.00 + $900.00 = $3,945.00
```

The individual totals therefore agreed with the stated grand total.

## 12.3 Examination Notes

The findings were saved in:

```text
reports/INCOME_XLS_Examination_Findings.txt
```

The file was confirmed using:

```bash
ls -lh INCOME_XLS_Examination_Findings.txt
```

The output showed a file size of approximately 1.2 KB.

**Finding:** The recovered spreadsheet was successfully opened and examined using LibreOffice Calc. Its visible January financial information was recorded and checked.

# 13. AUTOPSY GRAPHICAL FORENSIC EXAMINATION

Autopsy 2.24 was used to provide a graphical forensic examination environment alongside the command-line examination performed using The Sleuth Kit.

## 13.1 Launching Autopsy

Autopsy was launched from the Kali Linux terminal using:

```bash
autopsy
```

During the initial launch, an error appeared:

```text
Can't open log: autopsy.log at /usr/share/autopsy/lib/Print.pm line 383.
```

Firefox was opened, and the following address was entered:

```text
http://localhost:9999/autopsy
```

Initially, the browser could not connect because the Autopsy service had not started successfully.

## 13.2 Resolving the Permissions Problem

The Autopsy configuration file was located at:

```text
/usr/share/autopsy/conf.pl
```

The evidence locker directory was:

```text
/var/lib/autopsy/
```

An examination showed that the directory was initially owned by the root user:

```text
drwxr-xr-x 2 root root 4096 Feb 22 2024 /var/lib/autopsy
```

This prevented the Kali user from writing to the directory.

The following command was used to change the ownership:

```bash
sudo chown -R kali:kali /var/lib/autopsy
```

A write-permission test was then performed.

After correcting the permissions, Autopsy was restarted successfully, and its homepage became accessible through Firefox.

**Result:** The initial Autopsy startup problem was resolved.

## 13.3 Creating the Autopsy Investigation Case

A new case was created with the following details:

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

## 13.4 Creating the Host

A host was created within the investigation case.

The following details were entered:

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

## 13.5 Importing the Working Evidence Image

The working image selected for Autopsy was:

```text
/home/kali/ICDFA_Forensics_Lab/Ch01InChap01/working_image/Ch01InChap01_working.dd
```

The following settings were selected:

| Setting | Selected Option |
|---|---|
| Image Type | Disk |
| Import Method | Symlink |
| Volume System Type | DOS |
| Calculate Image Hash | Enabled |
| Verify Hash After Importing | Checked |

Autopsy displayed a warning that it could not automatically determine the volume system type.

The DOS option was selected to continue the import process.

The import output displayed:

```text
Calculating MD5 (this could take a while)

Current MD5: A117773BCF1C88EC0ABBE0A349F8BCB

Testing partitions

Linking image(s) into evidence locker

Image file added with ID img1

Disk image (type dos) added with ID vol1
```

The image was successfully imported.

The image details displayed the following information:

| Property | Value |
|---|---|
| Case | Ch01InChap01 |
| Host | host1 |
| Image Name | Ch01InChap01_working.dd |
| Image Type | Raw |
| Volume | Disk |
| Volume System Type | DOS |
| Image ID | img1 |
| Volume ID | vol1 |

**Result:** The working image was successfully added to Autopsy.

The import output confirms that Autopsy calculated and displayed an MD5 value. The separate discrepancy identified in Section 5.2 still requires investigation.

## 13.6 Accessing the Analysis Interface

After importing the image, it was selected and the ANALYZE option was opened.

The following analysis tabs were displayed:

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

This confirmed that the imported image was available in the analysis interface.

## 13.7 FILE ANALYSIS Navigation Issue

An attempt was made to open the FILE ANALYSIS tab.

However, the tab did not respond as expected when clicked.

Other tabs, including KEYWORD SEARCH, IMAGE DETAILS, DATA UNIT, HELP and CLOSE, were confirmed to be accessible.

The FILE ANALYSIS navigation problem remained unresolved during the documented Autopsy examination.

This did not prevent the earlier command-line examination and file recovery performed using The Sleuth Kit.

## 13.8 DATA UNIT Examination Mode

The DATA UNIT tab was opened successfully.

The following information was displayed:

| Field | Displayed Value |
|---|---|
| Unit Number | Blank |
| Number of Units | 1 |
| Unit Size | 512 |
| Lazarus Addr | Unchecked |
| View Button | Available |

The interface displayed:

```text
Here you can view the contents of any Unit in the file system. Enter the address in the field on the left.
```

The displayed unit size was 512 bytes.

An individual unit number was not entered, and the View button was not used.

Therefore, individual data unit contents were not examined.

**Result:** The DATA UNIT analysis mode was successfully accessed, and its displayed information was recorded.

## 13.9 Autopsy Examination Status

The following activities were completed in Autopsy:

- Autopsy startup troubleshooting.
- Correction of evidence locker permissions.
- Access to the Autopsy web interface.
- Creation of the investigation case.
- Creation of the host.
- Importation of the working forensic image.
- Calculation and recording of an MD5 hash during import.
- Confirmation of the imported image.
- Access to the analysis interface.
- Access to DATA UNIT mode.

The following activities remain outstanding:

- Resolving the FILE ANALYSIS navigation issue.
- Completing graphical file examination.
- Examining deleted files through Autopsy.
- Performing keyword searches.
- Tagging relevant evidence.
- Generating the Autopsy report.

# 14. EVIDENCE AND DOCUMENTATION MANAGEMENT

The practical workspace contains separate directories for storing evidence and documentation.

The important directories include:

| Directory | Purpose |
|---|---|
| `original_image` | Preserved original forensic image |
| `working_image` | Working copy used for examination |
| `recovered_files` | Files recovered from the image |
| `recovered_files/icat` | File recovered using icat |
| `recovered_files/tsk_recover` | Files recovered using tsk_recover |
| `recovered_files/examination` | Separate spreadsheet examination copy |
| `hashes` | MD5 and SHA-256 records |
| `command_logs` | Saved command outputs |
| `screenshots` | Visual evidence of practical activities |
| `reports` | Examination findings and final report |
| `worksheet` | Evidence documentation |
| `autopsy` | Autopsy-related working materials |

Maintaining an organised directory structure makes it easier to locate evidence, review examination activities and prepare the final submission.

# 15. SUMMARY OF FORENSIC FINDINGS

The following table summarises the major findings from the examination.

| No. | Examination Activity | Finding |
|---|---|---|
| 1 | Image identification | Raw disk image |
| 2 | Image size | 1,474,560 bytes |
| 3 | File system | FAT12 |
| 4 | Sector size | 512 bytes |
| 5 | Files identified | 6 |
| 6 | Allocated files | 2 |
| 7 | Deleted files | 4 |
| 8 | Deleted-file recovery | Four deleted entries identified and included in the six-file recovery output |
| 9 | Income.xls metadata address | 13 |
| 10 | Income.xls size | 13,824 bytes |
| 11 | Income.xls recovery using icat | Successful |
| 12 | Income.xls extraction using blkcat | Successful |
| 13 | Recovery using tsk_recover | Six files reported recovered |
| 14 | Income.xls hash comparison | Matching MD5 and SHA-256 across three recovery methods |
| 15 | Spreadsheet examination | Completed using LibreOffice Calc |
| 16 | Autopsy case creation | Successful |
| 17 | Autopsy host creation | Successful |
| 18 | Autopsy image import | Successful |
| 19 | Autopsy DATA UNIT mode | Accessed |
| 20 | Autopsy FILE ANALYSIS | Navigation issue unresolved |
| 21 | Autopsy keyword search | Not completed |
| 22 | Independent image hash verification | Requires further investigation |

# 16. INVESTIGATION LIMITATIONS AND OUTSTANDING ACTIVITIES

Although significant examination and recovery activities were completed, some tasks remain outstanding.

## 16.1 Hash Discrepancy

The MD5 value recorded during the initial examination differs from the MD5 value displayed during Autopsy import.

Both values must be checked against the exact original and working image files.

The SHA-256 comparison should also be independently repeated and documented.

## 16.2 Autopsy File Analysis

The FILE ANALYSIS tab did not respond as expected.

Further troubleshooting is required to complete the graphical examination of the file system.

## 16.3 Keyword Searches

The KEYWORD SEARCH tab was accessible, but no completed search results have been documented.

The required keyword searches must be performed and their results recorded.

## 16.4 Evidence Tagging and Autopsy Report

Relevant evidence should be tagged where supported by the examination.

The Autopsy report should be generated after the outstanding graphical analysis activities are completed.

## 16.5 Final Evidence Packaging

The final submission should include:

1. The completed practical report.
2. The original evidence image, if required by the submission instructions and permitted by the evidence-handling requirements.
3. The working image, if required.
4. Recovered files.
5. Hash records.
6. Command logs.
7. Screenshots.
8. Spreadsheet examination notes.
9. Chain-of-custody documentation.
10. The final evidence ZIP archive.

# 17. CONCLUSION

This practical exercise provided practical experience in examining a forensic disk image using The Sleuth Kit and Autopsy in Kali Linux.

The forensic image was identified as a raw disk image containing a FAT12 file system. Its size was recorded as 1,474,560 bytes, with a sector size of 512 bytes.

The Sleuth Kit examination identified six files, consisting of four deleted files and two allocated files.

The deleted files identified were:

- Billing Letter.doc
- confirmation.txt
- letter1.txt
- Regrets.doc

The allocated files identified were:

- Client Info.mdb
- Income.xls

The metadata of `Income.xls` was examined using `istat`. The file was successfully extracted using `icat`, and its data sectors were also extracted using `blkcat`.

The matching MD5 and SHA-256 hashes from the `icat` and `blkcat` extraction methods demonstrated that both methods produced identical contents for `Income.xls`.

The `tsk_recover` tool also reported recovering six files from the forensic image.

The recovered Excel spreadsheet was opened using LibreOffice Calc. Its January Cash Flow worksheet was examined, and the financial information was recorded. The individual client totals were checked against the spreadsheet's grand total of $3,945.00.

Autopsy 2.24 was also successfully launched after resolving an initial permissions problem. The investigation case `Ch01InChap01` and host `host1` were created, and the working forensic image was successfully imported.

The Autopsy analysis interface and DATA UNIT mode were accessed. However, the FILE ANALYSIS navigation problem remains unresolved, and the graphical keyword-search and reporting activities have not yet been completed.

A difference was also identified between the MD5 value recorded during the initial examination and the value displayed during Autopsy import. This discrepancy requires further verification before the image integrity can be conclusively established.

Overall, the practical demonstrated the importance of preserving original evidence, creating working copies, examining file systems, identifying deleted files, recovering digital evidence, calculating cryptographic hashes, examining recovered documents and documenting forensic activities.

The command-line examination and recovery activities were successfully performed. 

# 18. REPORT DECLARATION

This report documents the examination activities performed on the forensic disk image `Ch01InChap01.dd` using The Sleuth Kit 4.14.0 and Autopsy 2.24.

The findings are based on the recorded command outputs, file recovery results, hash records, spreadsheet examination and Autopsy activities.

Activities that remain outstanding or require further verification have been clearly identified. No unsupported conclusions have been made about examination results that have not yet been obtained.

**Student Name:** MARIAM AJAO  
**Registration Number:** C11/26/FCDF/17166  
**Course:** Digital Forensics  
**Date:** 4 December 2026

---

**END OF REPORT**
