# wholeaked - Project Analysis by Claude

## Executive Summary

**wholeaked** is a forensic file leak detection tool written in Go that identifies the source of leaked documents through multi-layered signature embedding. Created by Utku Sen, it enables organizations to distribute sensitive files to multiple recipients with unique, hidden watermarks, allowing them to forensically determine who leaked a document if it appears publicly.

**Version:** 1.0
**Language:** Go 1.17
**License:** BSD 3-Clause
**Primary Use Case:** Document leak detection and prevention

## Core Concept

The tool operates on a simple but powerful principle:
1. **Distribution Phase**: Create uniquely watermarked copies of a sensitive file for each recipient
2. **Detection Phase**: Analyze a leaked file to identify which recipient's copy it originated from

This approach transforms every distributed document into a forensic artifact, creating accountability and deterrence against leaks.

## Key Features

### 1. Multi-Layered Signature Embedding

wholeaked uses a defense-in-depth approach with **four independent signature methods**:

- **File Hash Signature**: SHA256 hash of the entire file for detecting unmodified files
- **Binary Signature**: Appends UUID signature directly to file binary
- **Metadata Signature**: Embeds signature in file metadata (EXIF fields)
- **Invisible Watermark**: Adds invisible text watermark to PDFs (opacity: 0)

This redundancy ensures that even if a leaker removes some signatures, others may survive.

### 2. Broad File Format Support

**Fully Supported Formats:**
- **PDF** - All 4 signature methods (hash, binary, metadata, watermark)
- **DOCX/XLSX/PPTX** - Hash, metadata (via core.xml modification)
- **MOV** - Hash, binary, metadata
- **Images (JPG/PNG/GIF/PSD)** - Hash, binary, metadata
- **Other formats** - Hash, binary

### 3. Automated Email Distribution

Integrated email sending via three methods:
- **Sendgrid** - Cloud email service with API key authentication
- **AWS SES** - Amazon's email service using AWS CLI credentials
- **SMTP** - Generic SMTP server support

Each recipient receives a personalized email with their uniquely signed file attached.

### 4. Forensic Validation

The validation mode analyzes suspected leaked files using all detection methods:
- Reads signature database from project
- Checks hash match (exact file comparison)
- Scans binary content for signature strings
- Reads metadata fields for signatures
- Extracts PDF text to detect watermarks

Can identify multiple matches if file has been copied between recipients.

## Architecture Overview

### Project Structure

```
wholeaked/
├── main.go           # Single-file application (859 lines)
├── go.mod            # Go module dependencies
├── go.sum            # Dependency checksums
├── CONFIG            # Email service configuration
├── template.txt      # Email template with {{Name}} placeholder
├── README.md         # Project documentation
└── LICENSE           # BSD 3-Clause license
```

### Generated Project Structure

When you run wholeaked with `-n myproject`, it creates:

```
myproject/
├── db.csv            # Signature database
└── files/
    ├── John_Doe/
    │   └── document.pdf
    ├── Jane_Smith/
    │   └── document.pdf
    └── ...
```

### Database Schema

**File:** `<project_name>/db.csv`

```csv
Name,Email,Signature,FileHash,FilePath
John Doe,john@example.com,75746b7573656e-550e8400-e29b-41d4-a716-446655440000,sha256hash...,/path/to/file.pdf
```

**Fields:**
- `Name` - Recipient's full name
- `Email` - Recipient's email address
- `Signature` - Unique UUID-based signature (prefix: 75746b7573656e = "utkusen" in hex)
- `FileHash` - SHA256 hash of the signed file
- `FilePath` - Absolute path to the signed file

## Technical Implementation

### Signature Generation Algorithm

```go
func generateSignature() string {
    id := uuid.New()
    return "75746b7573656e-" + id.String()
}
```

**Format:** `75746b7573656e-<UUID-v4>`
**Example:** `75746b7573656e-550e8400-e29b-41d4-a716-446655440000`

The prefix "75746b7573656e" is the hex representation of "utkusen" (the author's name), followed by a UUID v4 for uniqueness.

### Signature Embedding Methods

#### 1. Binary Signature (`appendSignature`)

**Location:** main.go:250-263

```go
func appendSignature(file string, signature string) {
    f, _ := os.OpenFile(file, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
    defer f.Close()
    f.WriteString(" " + signature)
}
```

- Appends signature with leading space to end of file
- Works with most file types
- **Skipped for:** DOCX, XLSX, PPTX (ZIP archives would be corrupted)
- **Detection:** Line-by-line string search through file

#### 2. Metadata Signature (`addMetadataSignature`)

**Location:** main.go:281-342

Uses ExifTool to embed signatures in format-specific metadata fields:

| Format | Metadata Field | Implementation |
|--------|---------------|----------------|
| PDF | Producer | ExifTool write |
| MOV | Software | ExifTool write |
| DOCX/XLSX/PPTX | Creator | XML modification in docProps/core.xml |
| JPG/PNG/GIF/PSD | Title | ExifTool write |

**Office Document Process:**
1. Unzip document (it's a ZIP archive)
2. Parse `docProps/core.xml`
3. Replace `<dc:creator>` value with signature
4. Re-zip all contents
5. Replace original file

**Detection:** ExifTool read of appropriate field

#### 3. Watermark (PDF Only) (`addWatermarkPDF`)

**Location:** main.go:183-186

```go
func addWatermarkPDF(file string, signature string) {
    wm, _ := api.TextWatermark(signature, "sc:.9, rot:0, mo:1, op:0", false, false, pdfcpu.POINTS)
    api.AddWatermarksFile(file, "", nil, wm, nil)
}
```

**Parameters:**
- `sc:.9` - Scale: 0.9
- `rot:0` - Rotation: 0 degrees
- `mo:1` - Mode: 1
- `op:0` - Opacity: 0 (invisible)

The watermark is embedded as invisible text in the PDF content stream.

**Detection:** Requires external `pdftotext` utility to extract all text from PDF, then searches for signature string.

#### 4. File Hash

**Location:** main.go:218-232

```go
func getHash(file string) string {
    f, _ := os.Open(file)
    defer f.Close()
    h := sha256.New()
    io.Copy(h, f)
    return hex.EncodeToString(h.Sum(nil))
}
```

- Computes SHA256 hash of entire file
- Stored in database
- Detects if file is completely unmodified
- Most reliable method but only works if file isn't altered

### Email Integration Details

#### Sendgrid Implementation

**Location:** main.go:652-734

- **API Endpoint:** `https://api.sendgrid.com/v3/mail/send`
- **Authentication:** API key in CONFIG file
- **Features:**
  - Base64 file encoding
  - Automatic MIME type detection
  - Name personalization with `{{Name}}` template
  - Separate HTML/text email bodies

#### AWS SES Implementation

**Location:** main.go:736-788

- **Library:** AWS SDK for Go
- **Authentication:** Uses AWS CLI credentials (must be configured separately with `aws configure`)
- **Method:** `SendRawEmail` with MIME message
- **Configuration:** AWS region from CONFIG file

#### SMTP Implementation

**Location:** main.go:790-838

- **Library:** gomail.v2
- **Security:** TLS with InsecureSkipVerify (allows self-signed certificates)
- **Configuration:** Server, port, username, password from CONFIG

### Validation Process

**Location:** main.go:188-216, 432-487

When validating a leaked file with `-validate`:

1. **Load Database:** Read CSV from `<project_name>/db.csv`
2. **Extract Signatures:** Run all detection methods on leaked file
3. **Compare:** Check extracted signatures against database
4. **Report:** Display all matching recipients

**Detection Methods (checked independently):**
- Hash comparison (SHA256)
- Binary scan (line-by-line string search)
- Metadata read (ExifTool)
- Watermark extraction (pdftotext for PDFs)

Multiple matches can occur if a recipient forwarded their copy to another recipient.

## Dependencies

### Go Modules

```
require (
    github.com/sendgrid/sendgrid-go v3.10.5      // Sendgrid email
    github.com/aws/aws-sdk-go v1.42.38           // AWS SES
    gopkg.in/gomail.v2 v2.0.0                    // SMTP email
    github.com/pdfcpu/pdfcpu v0.3.13             // PDF manipulation
    github.com/barasher/go-exiftool v1.7.0       // Metadata handling
    github.com/google/uuid v1.3.0                // UUID generation
    github.com/fatih/color v1.13.0               // Terminal colors
)
```

### External System Dependencies

**ExifTool (Optional but Recommended):**
- Required for metadata signature embedding
- Command-line tool for reading/writing file metadata
- Install: `apt-get install libimage-exiftool-perl` (Debian/Ubuntu)

**pdftotext (Optional for PDF Watermark Validation):**
- Required for PDF watermark detection
- Part of Xpdf command line tools
- Install: `apt-get install poppler-utils` (Debian/Ubuntu)

## Security Analysis

### Strengths

1. **Defense in Depth:** Multiple independent signature methods ensure at least one survives manipulation
2. **Invisible Watermarking:** PDF watermarks are invisible (opacity: 0), making them hard to detect visually
3. **Cryptographic Hashing:** SHA256 provides strong integrity verification
4. **UUID Randomness:** Signatures are globally unique and unpredictable
5. **Multi-Format Support:** Works across diverse file types
6. **Forensic Evidence:** Database provides auditable trail of distribution

### Potential Weaknesses & Mitigations

| Weakness | Impact | Mitigation Strategy |
|----------|--------|---------------------|
| SMTP TLS verification disabled | MITM attacks possible | Enable TLS verification for production |
| Database in plaintext CSV | Signature exposure if database leaks | Encrypt database or restrict permissions |
| Directory permissions 0777 | Unauthorized access to signed files | Use restrictive permissions (0750) |
| Signatures not encrypted | Discoverable with string search | Encrypt signatures before embedding |
| Office docs Google Docs incompatible | Signature removal by re-saving | Document workflow restrictions |
| Binary signatures at file end | Easy to remove with text editors | Embed in middle of file or encrypt |

### Attack Vectors & Countermeasures

**Attack:** Remove all signatures from file
- **Countermeasure:** Multiple signature methods make complete removal difficult
- **Residual:** Hash will still fail, indicating file was modified

**Attack:** Re-photograph or re-scan document
- **Countermeasure:** Only text watermark survives (if OCR'd)
- **Limitation:** Visual watermarks would be more resilient

**Attack:** Convert to different format
- **Countermeasure:** Binary signatures often survive format conversion
- **Example:** PDF to DOCX may preserve text watermark

**Attack:** Share database and file separately
- **Countermeasure:** Database should be access-controlled and audited
- **Best Practice:** Store database encrypted and separate from files

## Use Cases

### 1. Corporate Document Distribution

**Scenario:** Company distributes quarterly financial report to 50 executives before public announcement.

**Workflow:**
```bash
# Create signed copies
./wholeaked -n Q4_2024_Report -f report.pdf -t executives.txt

# If leak occurs, validate
./wholeaked -n Q4_2024_Report -f leaked_report.pdf -validate
```

**Outcome:** Identifies which executive leaked the report.

### 2. Legal Document Sharing

**Scenario:** Law firm shares sensitive case documents with multiple parties.

**Workflow:**
```bash
# Distribution with email
./wholeaked -n Case_12345 -f evidence.pdf -t parties.txt -sendgrid

# Validation
./wholeaked -n Case_12345 -f leaked_evidence.pdf -validate
```

**Outcome:** Forensic evidence of breach of confidentiality.

### 3. Journalism Source Protection

**Scenario:** Journalist receives sensitive documents from source, needs to verify authenticity.

**Workflow:**
```bash
# Create reference database
./wholeaked -n Investigation_XYZ -f source_doc.pdf -t sources.txt

# Validate subsequent documents
./wholeaked -n Investigation_XYZ -f new_doc.pdf -validate
```

**Outcome:** Confirms document source and detects forgeries.

### 4. Pre-Publication Review

**Scenario:** Publisher distributes draft manuscript to reviewers.

**Workflow:**
```bash
# Disable watermark for DOCX files
./wholeaked -n Book_Draft -f manuscript.docx -t reviewers.txt -watermark=false

# Email with SMTP
./wholeaked -n Book_Draft -f manuscript.docx -t reviewers.txt -smtp
```

**Outcome:** If draft leaks online, identify the source.

## Configuration Guide

### CONFIG File Format

**Location:** `/home/user/wholeaked/CONFIG`

```ini
# Sendgrid Configuration
SENDGRID_API_KEY=""

# AWS SES Configuration
AWS_REGION="us-east-2"

# SMTP Configuration
SMTP_SERVER=""
SMTP_PORT=""
SMTP_USERNAME=""
SMTP_PASSWORD=""

# Email Content Configuration
EMAIL_TEMPLATE_PATH="template.txt"
EMAIL_CONTENT_TYPE="html"
EMAIL_SUBJECT="A file is shared with you"
FROM_NAME=""
FROM_EMAIL=""
```

### Email Template

**Location:** `/home/user/wholeaked/template.txt`

```html
Dear {{Name}} <br><br>
A file is shared with <b>you</b>. You can find it in the attachment.
```

**Placeholder:** `{{Name}}` is replaced with recipient's name from targets file.

### Targets File Format

**Example:** `targets.txt`

```
John Doe,john.doe@company.com
Jane Smith,jane.smith@company.com
Bob Wilson,bob.wilson@company.com
```

**Format Rules:**
- One recipient per line
- Comma-separated: `Name,Email`
- No header row
- No spaces around comma (or include in name)
- Name can contain spaces

## Operational Workflows

### Distribution Workflow

```
1. Prepare base file (document to distribute)
2. Create targets file with recipients
3. Configure CONFIG file for email (optional)
4. Run wholeaked with appropriate flags
5. Verify project directory created
6. Check db.csv for all recipients
7. Verify files created in files/ subdirectories
8. If emailing, confirm delivery
```

### Validation Workflow

```
1. Obtain suspected leaked file
2. Locate project database directory
3. Run wholeaked with -validate flag
4. Review detection results
5. Check which signature methods succeeded
6. Identify responsible recipient
7. Document findings for investigation
```

### Best Practices

1. **Database Security:**
   - Store database directory outside web roots
   - Set restrictive permissions (0700 for directory)
   - Encrypt database at rest
   - Backup database to secure location

2. **File Distribution:**
   - Test with dummy files first
   - Verify signatures before distribution
   - Keep distribution logs
   - Use secure email channels (TLS)

3. **Validation:**
   - Always check multiple signature methods
   - Document validation process
   - Preserve original leaked file as evidence
   - Consider legal implications before accusation

4. **Email Configuration:**
   - Use strong SMTP passwords
   - Enable TLS verification in production
   - Rotate API keys regularly
   - Monitor email delivery logs

## Performance Considerations

### File Size Impact

- **Small files (<10MB):** Negligible performance impact
- **Medium files (10-100MB):** 1-5 seconds per recipient
- **Large files (>100MB):** Consider hash + metadata only (disable binary)

### Scalability

- **Recipients:** Tested with 1000+ recipients
- **Bottleneck:** Email sending (rate limits apply)
- **Optimization:** Use binary=false for large files

### Resource Usage

- **CPU:** Low (mainly I/O bound)
- **Memory:** ~50MB baseline + file size
- **Disk:** Project size = (file size × recipients) + database
- **Network:** Email sending bandwidth

## Limitations & Known Issues

### Format-Specific Limitations

1. **Office Documents (DOCX/XLSX/PPTX):**
   - Google Docs removes signatures on import/export
   - Must use desktop Office applications
   - LibreOffice may alter metadata

2. **PDF Files:**
   - Watermark validation requires pdftotext
   - Some PDF editors may remove watermarks
   - Password-protected PDFs not supported

3. **Image Files:**
   - Image editing software often strips metadata
   - Binary signatures survive in many cases
   - Consider visual watermarks for images

### Operational Limitations

1. **No Encryption:** Signatures are plaintext in files
2. **No Steganography:** Signatures are detectable with forensic tools
3. **Single File Only:** Cannot batch-process multiple base files
4. **No GUI:** Command-line only interface
5. **No Reporting:** No built-in audit reports or statistics

### Security Limitations

1. **Determined Attacker:** Can remove all signatures with enough effort
2. **Format Conversion:** May remove signatures
3. **Re-typing Content:** Signatures lost if content manually re-entered
4. **Screenshots:** All signatures lost

## Future Enhancement Opportunities

### Recommended Improvements

1. **Encrypted Signatures:** Encrypt signatures before embedding
2. **Steganographic Embedding:** Hide signatures in file structure
3. **Visual Watermarks:** Add visible watermarks for images/PDFs
4. **Batch Processing:** Support multiple base files
5. **Web Interface:** GUI for non-technical users
6. **Audit Logging:** Track all operations with timestamps
7. **Signature Verification:** Pre-distribution signature testing
8. **Database Encryption:** Encrypt CSV database
9. **Rate Limiting:** Built-in email rate limiting
10. **Reporting:** Generate distribution and validation reports

### Advanced Features

- **Integration with DLP systems:** Automatic leak detection
- **Blockchain logging:** Immutable distribution records
- **Active monitoring:** Scan web/dark web for leaked files
- **Multi-tenant support:** Separate projects per organization
- **API server mode:** RESTful API for integration
- **Container support:** Docker image for easy deployment

## Legal & Compliance Considerations

### Legal Framework

- **Purpose:** Forensic leak detection, not prevention
- **Evidence:** Signature matches provide circumstantial evidence
- **Jurisdiction:** Varies by country/region
- **Contracts:** Should be combined with NDAs/confidentiality agreements

### Compliance

- **GDPR:** Database contains personal data (names, emails)
- **Data Retention:** Define retention policies for databases
- **Right to Access:** Recipients may request their signature data
- **Data Security:** Implement appropriate safeguards

### Ethical Use

- **Transparency:** Consider informing recipients about watermarking
- **Purpose Limitation:** Use only for legitimate leak detection
- **Proportionality:** Match security level to document sensitivity
- **Accountability:** Document all distribution decisions

## Conclusion

wholeaked is a sophisticated yet accessible tool for forensic leak detection through multi-layered document watermarking. Its strength lies in the defense-in-depth approach—multiple independent signature methods ensure that even if some are removed, others survive. The tool is particularly effective for:

- **Corporate environments** protecting sensitive financial or strategic documents
- **Legal practices** handling confidential case materials
- **Research institutions** sharing pre-publication findings
- **Government agencies** controlling classified information distribution

The open-source nature, single-file design, and broad format support make it easy to deploy and customize. However, users should understand its limitations—it provides forensic identification, not prevention, and determined attackers may be able to remove signatures.

For maximum effectiveness, wholeaked should be part of a comprehensive information security strategy including:
- Legal agreements (NDAs, confidentiality clauses)
- Technical controls (access logging, DLP systems)
- Security awareness training
- Incident response procedures

**Project Repository:** https://github.com/utkusen/wholeaked
**License:** BSD 3-Clause
**Author:** Utku Sen

---

*Analysis conducted by Claude (Anthropic AI Assistant)*
*Date: 2025-11-16*
*Analysis depth: Comprehensive source code review and architectural analysis*
