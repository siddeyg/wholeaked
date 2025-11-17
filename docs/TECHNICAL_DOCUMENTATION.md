# wholeaked - Technical Documentation

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Core Components](#core-components)
4. [Data Flow](#data-flow)
5. [File Format Support](#file-format-support)
6. [Detection Mechanisms](#detection-mechanisms)
7. [Email Integration](#email-integration)
8. [Configuration](#configuration)
9. [Database Schema](#database-schema)
10. [Security Considerations](#security-considerations)
11. [API Reference](#api-reference)
12. [Usage Examples](#usage-examples)
13. [Troubleshooting](#troubleshooting)

---

## Overview

**wholeaked** is a document tracking and leak detection tool designed to identify the source of leaked sensitive documents. It works by embedding unique, invisible signatures into documents before distribution, allowing administrators to trace leaks back to specific recipients.

### Key Features

- **Multi-layer Signature Embedding**: Binary, metadata, and watermark signatures
- **Multiple File Format Support**: PDF, DOCX, XLSX, PPTX, images (JPG, PNG, GIF), and more
- **Email Distribution**: SendGrid, AWS SES, and SMTP integration
- **Leak Detection**: Comprehensive validation against signature database
- **SHA256 Hashing**: File integrity verification

### Use Cases

1. **Corporate Document Security**: Track confidential business documents
2. **Legal Discovery**: Identify source of leaked legal materials
3. **Whistleblower Investigation**: Determine leak sources in sensitive organizations
4. **Academic Integrity**: Track distribution of exam materials
5. **Government Security**: Monitor classified document distribution

---

## Architecture

### System Design

```
┌─────────────────────────────────────────────────────────────┐
│                      wholeaked                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐         ┌──────────────┐                 │
│  │  Base File   │────────▶│  Signature   │                 │
│  │  Input       │         │  Generator   │                 │
│  └──────────────┘         └──────┬───────┘                 │
│                                   │                          │
│  ┌──────────────┐                │                          │
│  │  Targets     │                │                          │
│  │  List        │                │                          │
│  └──────┬───────┘                │                          │
│         │                        │                          │
│         │        ┌───────────────▼──────────┐               │
│         └───────▶│  Signature Application   │               │
│                  │  Engine                  │               │
│                  └───────────┬──────────────┘               │
│                              │                              │
│              ┌───────────────┼───────────────┐              │
│              │               │               │              │
│      ┌───────▼──────┐ ┌─────▼─────┐ ┌──────▼──────┐       │
│      │   Binary     │ │ Metadata  │ │  Watermark  │       │
│      │  Signature   │ │ Signature │ │  Signature  │       │
│      └───────┬──────┘ └─────┬─────┘ └──────┬──────┘       │
│              │               │               │              │
│              └───────────────┼───────────────┘              │
│                              │                              │
│                  ┌───────────▼──────────────┐               │
│                  │  Signed File Output      │               │
│                  │  + Database Entry        │               │
│                  └───────────┬──────────────┘               │
│                              │                              │
│              ┌───────────────┼───────────────┐              │
│              │               │               │              │
│      ┌───────▼──────┐ ┌─────▼─────┐ ┌──────▼──────┐       │
│      │  SendGrid    │ │  AWS SES  │ │    SMTP     │       │
│      │ Distribution │ │Distribution│ │ Distribution│       │
│      └──────────────┘ └───────────┘ └─────────────┘       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Component Layers

1. **Input Layer**: Accepts base file and targets list
2. **Processing Layer**: Signature generation and application
3. **Storage Layer**: File system and CSV database
4. **Distribution Layer**: Email service integration
5. **Validation Layer**: Leak detection and verification

---

## Core Components

### 1. Signature Generator

**Function**: `generateSignature()`

Generates unique UUID-based signatures with a custom prefix.

**Signature Format**:
```
75746b7573656e-<UUID>
```

Where:
- `75746b7573656e` is the hex encoding of "utkusen" (author's name)
- UUID is a randomly generated RFC 4122 compliant identifier

**Example**:
```
75746b7573656e-a1b2c3d4-e5f6-4789-a012-3456789abcde
```

### 2. Signature Application Engine

**Function**: `applySignature(file, signature, binaryFlag, metadataFlag, watermarkFlag)`

Applies signatures using three different methods based on file type.

#### Binary Signature (`appendSignature`)
- Appends signature to end of file
- Works for most file types except Office documents (DOCX, XLSX, PPTX)
- Invisible to end users
- Preserved through most file operations

#### Metadata Signature (`addMetadataSignature`)
- Embeds signature in file metadata fields
- **PDF**: Producer field
- **Office Docs**: Creator field in core.xml
- **Images/Videos**: Title field (or Software for MOV)
- Requires exiftool

#### Watermark Signature (`addWatermarkPDF`)
- PDF-specific invisible watermark
- Uses pdfcpu library
- Opacity set to 0 (invisible)
- Extractable using pdftotext

### 3. Database Manager

**Function**: `generateTargetDB(file, targets)`

Creates CSV database with signature mappings.

**Database Columns**:
1. Recipient Name
2. Recipient Email
3. Unique Signature
4. File Hash (SHA256)
5. File Path

### 4. Leak Detector

**Function**: `detectLeak(file, dbPath)`

Validates leaked files against signature database.

**Detection Process**:
1. Read all signatures from database
2. For each signature, check:
   - File hash match
   - Binary signature presence
   - Metadata signature presence
   - Watermark signature presence
3. Report all matches found

---

## Data Flow

### File Creation Flow

```
1. User provides base file + targets list
   │
   ▼
2. Create project directory structure
   │
   ▼
3. Parse targets file
   │
   ▼
4. For each target:
   ├─▶ Generate unique signature
   ├─▶ Copy base file to recipient folder
   ├─▶ Apply binary signature (if enabled)
   ├─▶ Apply metadata signature (if enabled)
   ├─▶ Apply watermark signature (if enabled & PDF)
   ├─▶ Calculate SHA256 hash
   └─▶ Store in database
   │
   ▼
5. Write database to disk
   │
   ▼
6. (Optional) Send files via email
```

### Leak Detection Flow

```
1. User provides leaked file
   │
   ▼
2. Load signature database
   │
   ▼
3. Calculate file hash
   │
   ▼
4. For each database entry:
   ├─▶ Compare file hashes
   ├─▶ Search binary for signature
   ├─▶ Extract and check metadata
   └─▶ Extract and check watermark (PDF only)
   │
   ▼
5. Report all matches
```

---

## File Format Support

### Fully Supported Formats

| Format | Binary | Metadata | Watermark | Hash |
|--------|--------|----------|-----------|------|
| PDF    | ✅     | ✅       | ✅        | ✅   |
| JPG    | ✅     | ✅       | ❌        | ✅   |
| PNG    | ✅     | ✅       | ❌        | ✅   |
| GIF    | ✅     | ✅       | ❌        | ✅   |
| MOV    | ✅     | ✅       | ❌        | ✅   |
| EPS    | ✅     | ✅       | ❌        | ✅   |
| AI     | ✅     | ✅       | ❌        | ✅   |
| PSD    | ✅     | ✅       | ❌        | ✅   |

### Office Document Support

| Format | Binary | Metadata | Watermark | Hash |
|--------|--------|----------|-----------|------|
| DOCX   | ❌     | ✅       | ❌        | ✅   |
| XLSX   | ❌     | ✅       | ❌        | ✅   |
| PPTX   | ❌     | ✅       | ❌        | ✅   |

**Note**: Office documents don't support binary signatures because they are ZIP archives. Modifying the binary would corrupt the file.

### Office Document Requirements

- **Must be created with Microsoft Office**
- Google Docs/LibreOffice may not include required metadata structure
- Requires `docProps/core.xml` with `<dc:creator>` field

---

## Detection Mechanisms

### 1. Hash-based Detection

**Accuracy**: 100% (if file unchanged)
**Resilience**: None (any modification breaks detection)

Calculates SHA256 hash and compares with database. Detects exact file matches only.

```go
fileHash := sha256(file)
if fileHash == databaseHash {
    // Match found
}
```

### 2. Binary Signature Detection

**Accuracy**: High
**Resilience**: Medium (survives minor edits)

Scans file content line-by-line for signature string.

```go
for line in file {
    if strings.Contains(line, signature) {
        // Match found
    }
}
```

**Resilient to**:
- Content edits
- Format conversion (sometimes)
- Compression (sometimes)

**Vulnerable to**:
- Binary editing tools
- File format conversion
- Heavy compression

### 3. Metadata Signature Detection

**Accuracy**: High
**Resilience**: Medium-Low

Extracts specific metadata field and checks for signature.

```go
exifValue := exiftool.Read(file, metadataField)
if strings.Contains(exifValue, signature) {
    // Match found
}
```

**Resilient to**:
- Content edits
- Minor format changes

**Vulnerable to**:
- Metadata stripping
- Screenshot/print/scan
- Format conversion

### 4. Watermark Detection (PDF only)

**Accuracy**: High
**Resilience**: Medium

Extracts text from PDF (including invisible text) and searches for signature.

```bash
pdftotext file.pdf
grep signature file.txt
```

**Resilient to**:
- Content edits
- PDF modification

**Vulnerable to**:
- Print to PDF
- Screenshot
- OCR conversion

---

## Email Integration

### 1. SendGrid Integration

**Configuration**:
```
SENDGRID_API_KEY=your_api_key
```

**Features**:
- REST API based
- High deliverability
- Detailed tracking
- 202 status code on success

**Usage**:
```bash
./wholeaked -n project -f file.pdf -t targets.txt -sendgrid
```

### 2. AWS SES Integration

**Configuration**:
```
AWS_REGION=us-east-2
```

**Requirements**:
- AWS credentials configured (IAM role or ~/.aws/credentials)
- Verified sender email in SES
- Account out of sandbox mode (for production)

**Features**:
- Native AWS integration
- Cost effective
- Scalable

**Usage**:
```bash
./wholeaked -n project -f file.pdf -t targets.txt -ses
```

### 3. SMTP Integration

**Configuration**:
```
SMTP_SERVER=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=user@example.com
SMTP_PASSWORD=password
```

**Features**:
- Works with any SMTP server
- Maximum compatibility
- Custom server support

**Usage**:
```bash
./wholeaked -n project -f file.pdf -t targets.txt -smtp
```

---

## Configuration

### CONFIG File Format

```
# Email Service Configuration
SENDGRID_API_KEY="sg.xxxxxxxxxxxxxxxxxxxxx"
AWS_REGION="us-east-2"

# SMTP Configuration
SMTP_SERVER="smtp.gmail.com"
SMTP_PORT="587"
SMTP_USERNAME="sender@example.com"
SMTP_PASSWORD="app_password"

# Email Template
EMAIL_TEMPLATE_PATH="template.txt"
EMAIL_CONTENT_TYPE="html"
EMAIL_SUBJECT="Confidential Document"

# Sender Information
FROM_NAME="Document System"
FROM_EMAIL="noreply@example.com"
```

### template.txt Format

Email body template with name placeholder:

```html
Dear {{Name}},

Please find attached the confidential document.

Best regards,
The Team
```

The `{{Name}}` placeholder is replaced with each recipient's name.

---

## Database Schema

### db.csv Format

Comma-separated values file with 5 columns:

```csv
Name,Email,Signature,FileHash,FilePath
John Doe,john@example.com,75746b7573656e-uuid1,sha256hash1,/path/to/file1
Jane Smith,jane@example.com,75746b7573656e-uuid2,sha256hash2,/path/to/file2
```

**Column Descriptions**:

1. **Name**: Recipient full name (spaces allowed, converted to underscore in folder names)
2. **Email**: Recipient email address
3. **Signature**: Unique UUID-based signature
4. **FileHash**: SHA256 hash of signed file (64 hex characters)
5. **FilePath**: Absolute path to signed file on disk

### Project Directory Structure

```
project_name/
├── db.csv
└── files/
    ├── John_Doe/
    │   └── document.pdf
    ├── Jane_Smith/
    │   └── document.pdf
    └── Bob_Johnson/
        └── document.pdf
```

---

## Security Considerations

### Strengths

1. **Multi-layer Detection**: Increases likelihood of identifying leaker
2. **Invisible Signatures**: Recipients unaware of tracking
3. **UUID Randomness**: Signatures are cryptographically random
4. **Hash Verification**: Detects exact file matches

### Limitations

1. **Screenshot Attack**: User can screenshot document
2. **OCR Conversion**: Scan and OCR removes all signatures
3. **Print Attack**: Print and re-scan removes digital signatures
4. **Binary Editing**: Advanced users can remove binary signatures
5. **Metadata Stripping**: Many tools can remove metadata
6. **Format Conversion**: May remove signatures depending on method

### Vulnerabilities Found

See `BUGS_AND_PATCHES.md` for detailed security vulnerabilities including:
- TLS certificate validation disabled (CRITICAL)
- Unsafe array indexing (HIGH)
- Error handling issues (MEDIUM)

### Best Practices

1. **Always enable all three signature types** for maximum resilience
2. **Use PDF format when possible** (supports all three methods)
3. **Monitor file distribution** carefully
4. **Combine with DRM** for enhanced protection
5. **Legal agreements** should accompany tracked documents
6. **Regular audits** of distribution database
7. **Secure storage** of signature database (encrypt if possible)

---

## API Reference

### Command Line Interface

#### Create Signed Files

```bash
wholeaked -n <project> -f <file> -t <targets> [options]
```

**Required Flags**:
- `-n`: Project name (creates directory with this name)
- `-f`: Path to base file to sign
- `-t`: Path to targets file (Name,Email per line)

**Optional Flags**:
- `-binary`: Add binary signature (default: true)
- `-metadata`: Add metadata signature (default: true)
- `-watermark`: Add watermark signature (default: true)
- `-sendgrid`: Send files via SendGrid
- `-ses`: Send files via AWS SES
- `-smtp`: Send files via SMTP

#### Validate Leaked File

```bash
wholeaked -n <project> -f <leaked_file> -validate
```

**Flags**:
- `-n`: Project name (uses existing database)
- `-f`: Path to leaked file
- `-validate`: Enable leak detection mode

### Function Reference

#### Signature Functions

**`generateSignature() string`**
- Returns: Unique signature string
- Format: "75746b7573656e-<UUID>"

**`applySignature(file, signature string, binary, metadata, watermark bool)`**
- Applies all enabled signatures to file
- Modifies file in-place

**`appendSignature(file, signature string)`**
- Appends signature to file binary
- Adds space prefix to signature

**`addMetadataSignature(file, signature string)`**
- Embeds signature in file metadata
- Field varies by file type

**`addWatermarkPDF(file, signature string)`**
- Adds invisible watermark to PDF
- Opacity: 0.9 (nearly invisible)

#### Detection Functions

**`detectSignature(file, signature, hash string) (binary, hash, metadata, watermark bool)`**
- Returns: Four booleans indicating detection method success

**`detectLeak(file, dbPath string)`**
- Scans database and reports all matches
- Prints results to stdout

**`getHash(file string) string`**
- Returns: SHA256 hash as hex string

#### File Operations

**`copyFile(src, dest string) error`**
- Standard file copy operation

**`CopyTargetFile(src, dst string) error`**
- Same as copyFile but with explicit close

**`Unzip(src, destination string) ([]string, error)`**
- Extracts ZIP archive (for Office docs)
- Returns list of extracted files

**`officeCompress(source, target string)`**
- Compresses directory into ZIP (for Office docs)
- Overwrites target file

#### Database Functions

**`generateTargetDB(file string, targets []string)`**
- Creates initial database from targets list
- Format: Name,Email,Signature per line

**`readTargets(file string) []string`**
- Reads file line by line
- Returns array of lines

#### Email Functions

**`sendWithSendgrid(toName, toEmail, fromName, fromEmail, subject, bodyFile, contentType, attachment string)`**
- Sends email via SendGrid API
- Returns void, exits on error

**`sendWithSES(toName, toEmail, fromName, fromEmail, subject, bodyFile, contentType, attachment, region string)`**
- Sends email via AWS SES
- Returns void, exits on error

**`sendWithSMTP(toName, toEmail, fromName, fromEmail, subject, bodyFile, contentType, attachment string)`**
- Sends email via SMTP server
- Returns void, exits on error

#### Configuration Functions

**`parseConfigFile() map[string]string`**
- Reads CONFIG file
- Returns key-value map

---

## Usage Examples

### Example 1: Basic PDF Tracking

```bash
# Create targets file
cat > targets.txt <<EOF
Alice Johnson,alice@company.com
Bob Smith,bob@company.com
Carol White,carol@company.com
EOF

# Sign and distribute
./wholeaked -n confidential_q4 -f quarterly_report.pdf -t targets.txt

# Validate leaked file
./wholeaked -n confidential_q4 -f leaked_report.pdf -validate
```

**Output**:
```
Operation started
Local files are created
Operation Done. Bye
```

### Example 2: Office Document with Email

```bash
# Configure email
cat > CONFIG <<EOF
FROM_NAME="Legal Department"
FROM_EMAIL="legal@company.com"
EMAIL_SUBJECT="Confidential: Legal Review Required"
EMAIL_TEMPLATE_PATH="template.txt"
EMAIL_CONTENT_TYPE="html"
SENDGRID_API_KEY="SG.xxxxxxxxxxxxx"
EOF

# Create template
cat > template.txt <<EOF
<html>
<body>
<p>Dear {{Name}},</p>
<p>Please review the attached confidential document.</p>
<p>Best regards,<br>Legal Department</p>
</body>
</html>
EOF

# Sign and email
./wholeaked -n legal_review -f contract.docx -t lawyers.txt -sendgrid
```

### Example 3: Binary Signature Only

```bash
# Disable metadata and watermark
./wholeaked -n project -f file.pdf -t targets.txt \
    -binary=true -metadata=false -watermark=false
```

### Example 4: Detection with Multiple Matches

```bash
./wholeaked -n project -f suspicious.pdf -validate
```

**Output**:
```
File Hash Matched: John_Doe
Signature Detected in Binary: John_Doe
Signature Detected in Metadata: John_Doe
Watermark Matched: John_Doe
```

### Example 5: Batch Processing

```bash
# Process multiple projects
for project in sales marketing engineering; do
    ./wholeaked -n "${project}_docs" \
        -f "documents/${project}.pdf" \
        -t "teams/${project}.txt" \
        -ses
done
```

---

## Troubleshooting

### Common Issues

#### 1. "Targets file does not exist" (when base file is missing)

**Problem**: Error message is incorrect (bug #4)

**Solution**: Check that base file exists. Error message will be fixed in patch.

#### 2. "Document doesn't contain core.xml metadata section"

**Problem**: Office document created with Google Docs or LibreOffice

**Solution**:
- Open document in Microsoft Office
- Save as new file
- Use new file as base

#### 3. "Couldn't run pdftotext binary"

**Problem**: pdftotext not installed or not in current directory

**Solution**:
```bash
# Ubuntu/Debian
sudo apt-get install poppler-utils

# macOS
brew install poppler

# Copy to project directory
cp $(which pdftotext) .
```

#### 4. "Can't read the CONFIG file"

**Problem**: CONFIG file doesn't exist

**Solution**: Create CONFIG file in current directory with required settings

#### 5. Email not sending (SendGrid)

**Possible Causes**:
- Invalid API key
- Sender not verified
- Recipient bounced/invalid

**Solution**:
```bash
# Test API key
curl -X POST https://api.sendgrid.com/v3/mail/send \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json"
```

#### 6. Email not sending (SES)

**Possible Causes**:
- Account in sandbox mode
- Sender email not verified
- AWS credentials not configured

**Solution**:
```bash
# Verify AWS credentials
aws ses verify-email-identity --email-address sender@example.com

# Check sandbox status
aws ses get-account-sending-enabled
```

#### 7. Invalid database format errors

**Problem**: CSV file corrupted or has wrong number of columns

**Solution**:
- Delete project directory
- Recreate from scratch
- Apply patch #2 for better error handling

#### 8. TLS handshake failures (SMTP)

**Problem**: Certificate validation issues or InsecureSkipVerify causing problems

**Solution**:
- Apply patch #1 (fixes TLS validation)
- Verify SMTP server certificate is valid
- Use port 587 for STARTTLS or 465 for TLS

#### 9. Panic: index out of range

**Problem**: Malformed CSV or CONFIG file (bug #2)

**Solution**: Apply patch #2 for bounds checking

### Debug Mode

Enable verbose output:

```bash
# Add debug prints
go run main.go -n test -f file.pdf -t targets.txt 2>&1 | tee debug.log
```

### Performance Issues

**Large files**: Signature application can be slow for large PDFs

**Solution**:
- Use compression before signing
- Distribute processing across multiple machines
- Consider binary-only signatures for large files

**Many recipients**: Email sending is sequential

**Solution**:
- Implement concurrency (requires code modification)
- Use SendGrid/SES APIs which are faster than SMTP

---

## Dependencies

### Go Modules

```
require (
    github.com/aws/aws-sdk-go v1.42.38
    github.com/barasher/go-exiftool v1.7.0
    github.com/fatih/color v1.13.0
    github.com/google/uuid v1.3.0
    github.com/pdfcpu/pdfcpu v0.3.13
    github.com/sendgrid/sendgrid-go v3.10.5+incompatible
    gopkg.in/gomail.v2 v2.0.0-20160411212932-81ebce5c23df
)
```

### External Tools

- **exiftool**: Metadata manipulation (required)
- **pdftotext**: PDF watermark extraction (required for PDF watermark detection)

Installation:
```bash
# Ubuntu/Debian
sudo apt-get install exiftool poppler-utils

# macOS
brew install exiftool poppler

# Windows
# Download from respective websites
```

---

## Future Enhancements

### Recommended Features

1. **Database Encryption**: Encrypt db.csv to protect signatures
2. **Concurrent Email Sending**: Speed up distribution
3. **Web Interface**: GUI for non-technical users
4. **API Server**: RESTful API for integration
5. **Advanced Analytics**: Track distribution patterns
6. **Signature Rotation**: Update signatures periodically
7. **Cloud Storage Integration**: S3, Google Drive, etc.
8. **Audit Logging**: Track all operations
9. **Multi-file Projects**: Sign multiple files per project
10. **Steganography**: Hide signatures in image pixels

### Code Improvements

1. **Unit Tests**: Comprehensive test coverage
2. **Error Handling**: Return errors instead of os.Exit
3. **Modular Design**: Split into packages
4. **Configuration Validation**: Validate CONFIG values
5. **Input Sanitization**: Prevent injection attacks
6. **Structured Logging**: Use proper logging library
7. **CLI Framework**: Use cobra or similar
8. **Progress Bars**: Visual feedback for operations

---

## License

BSD 3-Clause License (see LICENSE file)

## Author

Utku Sen (@utkusen)

---

**Document Version**: 1.0
**Last Updated**: 2025-11-17
**Status**: Production
