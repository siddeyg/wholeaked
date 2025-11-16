# wholeaked Command Reference

## Synopsis

```bash
wholeaked [OPTIONS]
```

wholeaked - A tool to identify the source of file leaks through unique signature embedding.

## Options

### Required Flags

#### `-n <project_name>`
**Description:** Name of the project. Creates a directory with this name containing the database and signed files.

**Type:** String
**Required:** Yes
**Example:**
```bash
wholeaked -n Q4_Financial_Report -f report.pdf -t executives.txt
```

**Creates:**
```
Q4_Financial_Report/
├── db.csv
└── files/
    ├── John_Doe/
    │   └── report.pdf
    └── Jane_Smith/
        └── report.pdf
```

---

#### `-f <file_path>`
**Description:** Path to the base file to be signed and distributed.

**Type:** String
**Required:** Yes (both modes)
**Supported Formats:** All files (PDF, DOCX, XLSX, PPTX, MOV, images, etc.)
**Example:**
```bash
wholeaked -n MyProject -f /path/to/document.pdf -t targets.txt
```

---

#### `-t <targets_file>`
**Description:** Path to a file containing recipient information (name and email).

**Type:** String
**Required:** Yes (distribution mode only)
**Format:** CSV without header: `Name,Email`
**Example:**
```bash
wholeaked -n MyProject -f document.pdf -t /path/to/recipients.csv
```

**Example targets.txt:**
```
John Doe,john@example.com
Jane Smith,jane@example.com
Bob Wilson,bob@company.org
```

---

### Signature Method Flags

#### `-binary`
**Description:** Enable/disable binary signature embedding. Appends signature to the end of file.

**Type:** Boolean
**Default:** `true`
**Formats:** All except DOCX, XLSX, PPTX (skipped for ZIP archives)
**Example:**
```bash
# Disable binary signature
wholeaked -n MyProject -f file.pdf -t targets.txt -binary=false

# Enable explicitly (redundant, as it's default)
wholeaked -n MyProject -f file.pdf -t targets.txt -binary=true
```

**Detection Method:** Line-by-line string search through file

**Use Case:** Disable for large files to improve performance, or for ZIP-based formats

---

#### `-metadata`
**Description:** Enable/disable metadata signature embedding. Writes signature to file metadata fields.

**Type:** Boolean
**Default:** `true`
**Formats:**
- PDF (Producer field)
- MOV (Software field)
- DOCX/XLSX/PPTX (Creator field in core.xml)
- Images: JPG, PNG, GIF, PSD (Title field)

**Example:**
```bash
# Disable metadata signature
wholeaked -n MyProject -f document.docx -t targets.txt -metadata=false

# Use only metadata signature
wholeaked -n MyProject -f photo.jpg -t targets.txt -binary=false -watermark=false
```

**Dependencies:** Requires ExifTool for PDF/MOV/Images

**Detection Method:** ExifTool read or XML parsing (Office docs)

---

#### `-watermark`
**Description:** Enable/disable invisible watermark embedding in PDFs.

**Type:** Boolean
**Default:** `true`
**Formats:** PDF only
**Example:**
```bash
# Disable watermark
wholeaked -n MyProject -f report.pdf -t targets.txt -watermark=false

# Use only watermark (no binary or metadata)
wholeaked -n MyProject -f report.pdf -t targets.txt -binary=false -metadata=false
```

**Technical Details:**
- Opacity: 0 (invisible)
- Scale: 0.9
- Embedded as text in PDF content stream

**Dependencies:** Uses pdfcpu library (built-in)
**Detection Dependency:** Requires pdftotext utility

**Use Case:** Invisible watermark survives printing/scanning if OCR'd

---

### Email Sending Flags

#### `-sendgrid`
**Description:** Send signed files to recipients via Sendgrid email service.

**Type:** Boolean
**Default:** `false`
**Example:**
```bash
wholeaked -n MyProject -f document.pdf -t targets.txt -sendgrid
```

**Configuration Required:** CONFIG file must contain:
```ini
SENDGRID_API_KEY="your_api_key_here"
FROM_NAME="Your Name"
FROM_EMAIL="noreply@yourdomain.com"
EMAIL_TEMPLATE_PATH="template.txt"
EMAIL_SUBJECT="A file is shared with you"
EMAIL_CONTENT_TYPE="html"
```

**API Endpoint:** `https://api.sendgrid.com/v3/mail/send`

**Features:**
- HTML/text email support
- Automatic MIME type detection
- Base64 attachment encoding
- Name personalization with `{{Name}}` template

**Error Handling:** Displays error message if sending fails, continues to next recipient

---

#### `-ses`
**Description:** Send signed files via Amazon Simple Email Service (SES).

**Type:** Boolean
**Default:** `false`
**Example:**
```bash
wholeaked -n MyProject -f document.pdf -t targets.txt -ses
```

**Configuration Required:**

1. **AWS CLI credentials configured:**
   ```bash
   aws configure
   # Enter AWS Access Key ID, Secret Key, and Region
   ```

2. **CONFIG file:**
   ```ini
   AWS_REGION="us-east-1"
   FROM_NAME="Your Name"
   FROM_EMAIL="verified@yourdomain.com"
   EMAIL_TEMPLATE_PATH="template.txt"
   EMAIL_SUBJECT="A file is shared with you"
   ```

**Prerequisites:**
- AWS account with SES enabled
- From email address verified in SES
- If in SES sandbox, recipient emails must also be verified

**Error Handling:** Fails with AWS SDK error if credentials invalid

---

#### `-smtp`
**Description:** Send signed files via generic SMTP server.

**Type:** Boolean
**Default:** `false`
**Example:**
```bash
wholeaked -n MyProject -f document.pdf -t targets.txt -smtp
```

**Configuration Required:** CONFIG file must contain:
```ini
SMTP_SERVER="smtp.gmail.com"
SMTP_PORT="587"
SMTP_USERNAME="your_email@gmail.com"
SMTP_PASSWORD="your_app_password"
FROM_NAME="Your Name"
FROM_EMAIL="your_email@gmail.com"
EMAIL_TEMPLATE_PATH="template.txt"
EMAIL_SUBJECT="A file is shared with you"
EMAIL_CONTENT_TYPE="html"
```

**Supported SMTP Servers:**
- Gmail (smtp.gmail.com:587)
- Office 365 (smtp.office365.com:587)
- Yahoo (smtp.mail.yahoo.com:587)
- Custom SMTP servers

**TLS:** Enabled with InsecureSkipVerify (accepts self-signed certificates)

**Authentication:** PLAIN or LOGIN

---

### Validation Flag

#### `-validate`
**Description:** Analyze a file to identify if it was leaked and who leaked it.

**Type:** Boolean
**Default:** `false`
**Example:**
```bash
wholeaked -n MyProject -f leaked_document.pdf -validate
```

**Required Flags for Validation:**
- `-n` (project name to load database)
- `-f` (suspected leaked file)

**Not Required for Validation:**
- `-t` (targets file)
- Email flags

**Detection Methods Used:**
1. **Hash Check:** SHA256 comparison (detects unmodified files)
2. **Binary Scan:** String search for signature
3. **Metadata Read:** ExifTool or XML parsing
4. **Watermark Extract:** PDF text extraction (if PDF)

**Output Format:**
```
File leaked by: John Doe (john@example.com)
Email Address: john@example.com

Detection Methods:
Hash: ✓ (exact match)
Binary: ✓ (signature found)
Metadata: ✓ (signature in Producer field)
Watermark: ✗ (signature not found in text)
```

**Multiple Matches:** If file matches multiple signatures (e.g., forwarded between recipients), all matches are displayed.

---

## Configuration Files

### CONFIG File

**Location:** Same directory as wholeaked binary

**Format:** Key-value pairs (INI-style)

**Full Example:**
```ini
# Sendgrid Configuration
SENDGRID_API_KEY="SG.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

# AWS SES Configuration
AWS_REGION="us-east-1"

# SMTP Configuration
SMTP_SERVER="smtp.gmail.com"
SMTP_PORT="587"
SMTP_USERNAME="myemail@gmail.com"
SMTP_PASSWORD="myapppassword"

# Email Content
EMAIL_TEMPLATE_PATH="template.txt"
EMAIL_CONTENT_TYPE="html"
EMAIL_SUBJECT="Confidential Document Shared"
FROM_NAME="Document Management System"
FROM_EMAIL="noreply@company.com"
```

**Security Note:** Protect this file with restrictive permissions:
```bash
chmod 600 CONFIG
```

---

### template.txt File

**Location:** Specified in CONFIG by `EMAIL_TEMPLATE_PATH`

**Format:** Plain text or HTML (specified by `EMAIL_CONTENT_TYPE`)

**Placeholder:** `{{Name}}` is replaced with recipient's name

**Example (HTML):**
```html
Dear {{Name}},<br><br>

A confidential document has been shared with you. Please find it attached.<br><br>

<b style="color: red;">⚠️ CONFIDENTIAL - DO NOT FORWARD ⚠️</b><br>
This document is uniquely watermarked. Unauthorized distribution will be detected.<br><br>

Best regards,<br>
Document Management Team
```

**Example (Plain Text):**
```
Dear {{Name}},

A confidential document has been shared with you. Please find it attached.

⚠️ CONFIDENTIAL - DO NOT FORWARD ⚠️
This document is uniquely watermarked. Unauthorized distribution will be detected.

Best regards,
Document Management Team
```

---

## Usage Examples

### Example 1: Basic Distribution (No Email)

**Scenario:** Create signed copies for 10 executives, no email sending

```bash
wholeaked -n Q1_Earnings -f earnings_report.pdf -t executives.txt
```

**Output:**
```
          _           _            _            _
__      _| |__   ___ | | ___  __ _| | _____  __| |
\ \ /\ / / '_ \ / _ \| |/ _ \/ _` | |/ / _ \/ _` |
 \ V  V /| | | | (_) | |  __/ (_| |   <  __/ (_| |
  \_/\_/ |_| |_|\___/|_|\___|\__,_|_|\_\___|\__,_|

         https://github.com/utkusen/wholeaked

[*] Project directory created: Q1_Earnings
[*] Target database created
[*] Creating signed files...
[+] File created for: John Doe
[+] File created for: Jane Smith
[+] File created for: Bob Wilson
...
[✓] Process completed successfully!
[*] Files are ready in: Q1_Earnings/files/
```

**Result:**
```
Q1_Earnings/
├── db.csv
└── files/
    ├── John_Doe/
    │   └── earnings_report.pdf
    ├── Jane_Smith/
    │   └── earnings_report.pdf
    └── ...
```

---

### Example 2: Distribution with Sendgrid Email

**Scenario:** Create and email signed copies via Sendgrid

**Prerequisites:**
1. Configure CONFIG with Sendgrid API key
2. Create template.txt

```bash
wholeaked -n Product_Launch -f launch_plan.pdf -t stakeholders.txt -sendgrid
```

**Output:**
```
[*] Project directory created: Product_Launch
[*] Target database created
[*] Creating signed files...
[+] File created for: Alice Johnson
[+] Email sent to: Alice Johnson (alice@company.com)
[+] File created for: Bob Martinez
[+] Email sent to: Bob Martinez (bob@company.com)
...
[✓] Process completed successfully!
```

---

### Example 3: DOCX with Metadata Only

**Scenario:** Office document, use only metadata signature (binary would corrupt ZIP)

```bash
wholeaked -n Contract_Review -f contract_draft.docx -t reviewers.txt \
  -binary=false -watermark=false
```

**Explanation:**
- `-binary=false`: Skip binary signature (DOCX is ZIP archive)
- `-watermark=false`: Not applicable to DOCX anyway
- Only metadata signature in `docProps/core.xml` Creator field

---

### Example 4: Large PDF with Minimal Signatures

**Scenario:** 100MB PDF, optimize for performance

```bash
wholeaked -n Architecture_Spec -f specification.pdf -t architects.txt \
  -binary=false -metadata=true -watermark=true
```

**Explanation:**
- `-binary=false`: Skip appending 100MB file (slow)
- `-metadata=true`: Use metadata (fast)
- `-watermark=true`: Use invisible watermark (fast with pdfcpu)

---

### Example 5: Validation of Leaked File

**Scenario:** Suspected leak, identify source

```bash
wholeaked -n Q1_Earnings -f leaked_earnings.pdf -validate
```

**Output (Match Found):**
```
[*] Loading database from: Q1_Earnings/db.csv
[*] Analyzing file: leaked_earnings.pdf

[!] LEAK DETECTED

File leaked by: John Doe (john@company.com)
Email Address: john@company.com

Detection Methods:
✓ Hash: Exact match (file unmodified)
✓ Binary: Signature found (75746b7573656e-abc123...)
✓ Metadata: Signature in Producer field
✓ Watermark: Signature in PDF text

Confidence: VERY HIGH (all methods matched)
```

**Output (No Match):**
```
[*] Loading database from: Q1_Earnings/db.csv
[*] Analyzing file: leaked_earnings.pdf

[✓] No matches found

This file does not match any signatures in the database.
Possible reasons:
- File is not from this distribution
- All signatures were removed
- File was converted to different format
```

---

### Example 6: Multi-Format Distribution

**Scenario:** Same content in multiple formats for different audiences

```bash
# PDF for executives
wholeaked -n Launch_Exec -f launch_plan.pdf -t executives.txt -sendgrid

# DOCX for editors
wholeaked -n Launch_Editors -f launch_plan.docx -t editors.txt \
  -binary=false -smtp

# PPTX for presenters
wholeaked -n Launch_Presenters -f launch_slides.pptx -t presenters.txt \
  -binary=false -ses
```

---

### Example 7: Image File Distribution

**Scenario:** Confidential product photo to reviewers

```bash
wholeaked -n Product_Photo -f prototype.jpg -t reviewers.txt \
  -watermark=false
```

**Explanation:**
- `-watermark=false`: Not applicable to JPG
- Uses binary and metadata signatures
- Metadata in Title field (visible in image properties)

---

### Example 8: Disable All Signatures (Hash Only)

**Scenario:** Only track who received which copy, no embedded signatures

```bash
wholeaked -n Distribution_Log -f document.pdf -t recipients.txt \
  -binary=false -metadata=false -watermark=false
```

**Result:**
- Files created are identical to original
- Database tracks hash and recipients
- Can only detect leaks of completely unmodified files
- Useful for logging distribution without modification

---

## Advanced Usage

### Combining Flags

**All signatures enabled (default):**
```bash
wholeaked -n Project1 -f file.pdf -t targets.txt
```

**Email with custom signatures:**
```bash
wholeaked -n Project2 -f file.pdf -t targets.txt \
  -metadata=true -watermark=true -binary=false \
  -sendgrid
```

**Validation with multiple projects:**
```bash
# Check against multiple project databases
wholeaked -n Project_A -f leaked.pdf -validate
wholeaked -n Project_B -f leaked.pdf -validate
wholeaked -n Project_C -f leaked.pdf -validate
```

---

### Automation with Scripts

**Bash Script for Batch Distribution:**
```bash
#!/bin/bash

PROJECTS=("Q1_Report" "Q2_Report" "Q3_Report")
BASE_DIR="/documents"
TARGETS="/config/executives.txt"

for project in "${PROJECTS[@]}"; do
  echo "Processing $project..."
  wholeaked -n "$project" \
    -f "$BASE_DIR/${project}.pdf" \
    -t "$TARGETS" \
    -sendgrid
done

echo "All projects distributed"
```

**Python Script for Conditional Validation:**
```python
import subprocess
import sys

leaked_file = sys.argv[1]
projects = ["Project_A", "Project_B", "Project_C"]

for project in projects:
    result = subprocess.run(
        ["./wholeaked", "-n", project, "-f", leaked_file, "-validate"],
        capture_output=True,
        text=True
    )

    if "LEAK DETECTED" in result.stdout:
        print(f"Match found in project: {project}")
        print(result.stdout)
        break
else:
    print("No matches in any project")
```

---

## Error Messages

### Common Errors

**Missing Required Flag:**
```
Error: -n, -f, and -t flags are required
```
**Solution:** Provide all required flags

**File Not Found:**
```
Error: Base file not found: /path/to/file.pdf
```
**Solution:** Check file path, use absolute paths

**Invalid Targets File Format:**
```
Error: Invalid format in targets file (line 5)
Expected format: Name,Email
```
**Solution:** Ensure each line has exactly one comma separating name and email

**Project Already Exists:**
```
Error: Project directory already exists: MyProject
```
**Solution:** Use different project name or delete existing directory

**Email Sending Failed:**
```
Error: Failed to send email to john@example.com: 401 Unauthorized
```
**Solution:** Check API key or SMTP credentials in CONFIG

**ExifTool Not Found:**
```
Warning: ExifTool not found, skipping metadata signature
```
**Solution:** Install ExifTool (`apt-get install libimage-exiftool-perl`)

**pdftotext Not Found:**
```
Warning: pdftotext not found, skipping watermark detection
```
**Solution:** Install poppler-utils (`apt-get install poppler-utils`)

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error (missing flags, file not found, etc.) |
| 2 | File I/O error |
| 3 | Email sending error |

---

## Environment Variables

wholeaked does not currently use environment variables. All configuration is via flags and CONFIG file.

**Future Enhancement:** Support environment variable overrides:
```bash
export WHOLEAKED_SENDGRID_KEY="..."
export WHOLEAKED_PROJECT_DIR="/projects"
```

---

## Performance Considerations

### Signature Method Performance

| Method | Speed | File Size Impact |
|--------|-------|------------------|
| Hash | Fast | O(n) read |
| Binary | Very Fast | O(1) append |
| Metadata | Medium | Format-dependent |
| Watermark | Medium | O(pages) for PDF |

### Optimization Tips

**Large Files (>50MB):**
```bash
wholeaked -n Project -f large.pdf -t targets.txt -binary=false
```

**Many Recipients (>100):**
```bash
# Disable email, use external bulk mailer
wholeaked -n Project -f file.pdf -t targets.txt
# Then use dedicated email service with rate limiting
```

**Office Documents:**
```bash
# Always disable binary for DOCX/XLSX/PPTX
wholeaked -n Project -f doc.docx -t targets.txt -binary=false
```

---

## Security Best Practices

### Command-Line Usage

**Protect CONFIG file:**
```bash
chmod 600 CONFIG
```

**Use absolute paths:**
```bash
wholeaked -n Project -f /secure/documents/file.pdf -t /secure/lists/targets.txt
```

**Verify signatures after distribution:**
```bash
# Test detection immediately after distribution
wholeaked -n Project -f Project/files/John_Doe/file.pdf -validate
```

### Project Management

**Secure project directories:**
```bash
chmod 700 MyProject
chmod 600 MyProject/db.csv
```

**Backup databases:**
```bash
cp MyProject/db.csv backups/MyProject_db_$(date +%Y%m%d).csv
```

**Audit distributions:**
```bash
# Keep log of all distributions
echo "$(date) | Project: MyProject | Recipients: 25" >> distribution_log.txt
```

---

## Troubleshooting

### Validation Not Finding Signatures

**Problem:** Validation reports no match but file was distributed

**Checks:**
1. Verify project name matches distribution
2. Check if file was modified (different hash)
3. Install ExifTool and pdftotext
4. Run validation with verbose output (check each method)

### Email Not Sending

**Problem:** Files created but emails not sent

**Checks:**
1. Verify CONFIG file exists and has correct format
2. Check API keys/credentials are valid
3. Test email service separately
4. Check recipient email format in targets file

### Office Documents Corrupted

**Problem:** DOCX/XLSX/PPTX won't open after signing

**Solution:**
```bash
# Always use -binary=false for Office documents
wholeaked -n Project -f doc.docx -t targets.txt -binary=false
```

---

## See Also

- **Installation Guide:** See README.md
- **Architecture Documentation:** See docs/architecture.md
- **Security Analysis:** See docs/security-analysis.md
- **Project Homepage:** https://github.com/utkusen/wholeaked

---

## Version Information

**Command-Line Interface:** v1.0 (inferred from codebase)
**Go Version Requirement:** 1.17+
**Last Updated:** 2024

---

*This command reference covers all flags and options available in wholeaked. For implementation details and architecture, see the full documentation.*
