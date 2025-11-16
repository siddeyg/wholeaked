# wholeaked Architecture Documentation

## Overview

wholeaked is designed as a single-binary, stateless application that performs two primary operations:
1. **Distribution Mode**: Sign and distribute files with unique watermarks
2. **Validation Mode**: Analyze leaked files to identify their source

This document provides an in-depth look at the system architecture, design decisions, and implementation details.

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         wholeaked CLI                        │
├─────────────────────────────────────────────────────────────┤
│  Command Line Interface (flag parsing)                      │
└────────────────┬────────────────────────────────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
┌───────▼────────┐  ┌────▼──────────┐
│ Distribution   │  │  Validation   │
│ Mode           │  │  Mode         │
└───────┬────────┘  └────┬──────────┘
        │                │
        │                │
┌───────▼────────────────▼──────────┐
│     Core Components               │
├───────────────────────────────────┤
│ • Signature Generator             │
│ • File Processor                  │
│ • Database Manager                │
│ • Email Sender                    │
│ • Detection Engine                │
└───────┬───────────────────────────┘
        │
┌───────▼───────────────────────────┐
│     External Dependencies         │
├───────────────────────────────────┤
│ • ExifTool (metadata)             │
│ • pdftotext (PDF extraction)      │
│ • Email APIs (Sendgrid/SES/SMTP)  │
└───────────────────────────────────┘
```

### Component Breakdown

#### 1. Command Line Interface

**File:** main.go:38-83

**Responsibilities:**
- Parse command-line flags
- Validate required parameters
- Route to appropriate mode (distribution or validation)
- Display help and error messages

**Key Flags:**
- Project identification: `-n`
- File paths: `-f`, `-t`
- Signature toggles: `-binary`, `-metadata`, `-watermark`
- Email methods: `-sendgrid`, `-ses`, `-smtp`
- Mode selection: `-validate`

#### 2. Distribution Mode Components

##### 2.1 Signature Generator

**Function:** `generateSignature()` (main.go:508-511)

```
Input: None
Process: Generate UUID v4
Output: "75746b7573656e-<UUID>"
```

**Design Decision:** Prefix with hex-encoded author name for attribution and easier filtering in forensic analysis.

##### 2.2 Database Manager

**Functions:**
- `generateTargetDB()` (main.go:513-535)

```
Input: Targets file, base file path
Process:
  1. Parse targets file (CSV format)
  2. Generate unique signature per target
  3. Calculate file hash
  4. Create database entries
Output: CSV database file
```

**Database Schema:**
```
Name,Email,Signature,FileHash,FilePath
```

**Storage Location:** `<project_name>/db.csv`

##### 2.3 File Processor

**Functions:**
- `applySignature()` (main.go:234-248)
- `createLocalFiles()` (main.go:537-574)
- `CopyTargetFile()` (main.go:576-593)

**Processing Pipeline:**
```
Base File → Copy File → Apply Binary Sig → Apply Metadata Sig →
Apply Watermark → Calculate Hash → Store in Project Directory
```

**File Organization:**
```
<project_name>/
  files/
    <Name_Underscored>/
      <original_filename>
```

##### 2.4 Signature Embedding Engines

###### Binary Signature Engine

**Function:** `appendSignature()` (main.go:250-263)

```go
Algorithm:
1. Open file in append mode
2. Write space + signature to end
3. Close file

Skipped for: DOCX, XLSX, PPTX (ZIP archives)
```

**Trade-offs:**
- ✅ Simple and fast
- ✅ Works across file types
- ❌ Easy to detect/remove
- ❌ Corrupts some formats (ZIP-based)

###### Metadata Signature Engine

**Function:** `addMetadataSignature()` (main.go:281-342)

```go
For PDF/MOV/Images:
  Algorithm:
    1. Initialize ExifTool
    2. Read existing metadata
    3. Write signature to appropriate field
    4. Close ExifTool

For Office Documents (DOCX/XLSX/PPTX):
  Algorithm:
    1. Unzip document to temp directory
    2. Read docProps/core.xml
    3. Parse XML for <dc:creator> element
    4. Replace creator with signature
    5. Write modified XML
    6. Re-zip document
    7. Replace original file
```

**Metadata Field Mapping:**
```
PDF     → Producer
MOV     → Software
DOCX    → Creator (in core.xml)
XLSX    → Creator (in core.xml)
PPTX    → Creator (in core.xml)
JPG/PNG → Title
```

**Trade-offs:**
- ✅ Survives many editing operations
- ✅ Format-specific and harder to detect
- ❌ Can be stripped by "export" operations
- ❌ Requires ExifTool dependency

###### Watermark Engine (PDF Only)

**Function:** `addWatermarkPDF()` (main.go:183-186)

```go
Algorithm:
1. Create text watermark object with parameters:
   - Scale: 0.9
   - Rotation: 0°
   - Mode: 1
   - Opacity: 0 (invisible)
2. Apply watermark to all pages
3. Save modified PDF
```

**Implementation Detail:**
Uses pdfcpu library to embed text in PDF content stream. Opacity 0 makes it invisible to viewers but present in extracted text.

**Trade-offs:**
- ✅ Invisible to end users
- ✅ Survives printing/scanning if OCR'd
- ❌ Requires pdftotext for detection
- ❌ PDF format only
- ❌ Advanced PDF editors may remove

###### Hash Engine

**Function:** `getHash()` (main.go:218-232)

```go
Algorithm:
1. Open file for reading
2. Create SHA256 hash object
3. Stream file to hash (memory-efficient)
4. Return hex-encoded digest
```

**Purpose:** Detect if file is completely unmodified.

**Trade-offs:**
- ✅ Cryptographically secure
- ✅ Detects any file modification
- ❌ Single byte change breaks match
- ❌ Not a signature (comparison only)

##### 2.5 Email Sender

**Functions:**
- `sendWithSendgrid()` (main.go:652-734)
- `sendWithSES()` (main.go:736-788)
- `sendWithSMTP()` (main.go:790-838)

**Email Pipeline:**
```
Read CONFIG → Parse Template → Replace {{Name}} →
Attach File → Encode Base64 → Send via API/SMTP
```

**Template Processing:**
```go
Template: "Dear {{Name}}, ..."
Replacement: strings.ReplaceAll(body, "{{Name}}", recipientName)
```

**Architecture Choice:** Three independent implementations for flexibility and vendor independence.

#### 3. Validation Mode Components

##### 3.1 Detection Engine

**Function:** `detectSignature()` (main.go:432-487)

```
Input: File path, signature to search
Process: Run all detection methods
Output: Detection results (hash, binary, metadata, watermark)
```

**Detection Pipeline:**
```
Leaked File → Hash Check → Binary Scan → Metadata Read →
Watermark Extract → Compare All → Report Matches
```

**Method Independence:** Each detection method runs independently. Failure of one doesn't affect others.

##### 3.2 Hash Detector

```go
Algorithm:
1. Calculate SHA256 of leaked file
2. Compare with database hash
3. Return boolean match
```

**Use Case:** Detect completely unmodified files.

##### 3.3 Binary Detector

```go
Algorithm:
1. Open file for reading
2. Create buffered scanner (line-by-line)
3. For each line:
   - Check if signature string present
4. Return boolean match
```

**Complexity:** O(n) where n = file size in lines

##### 3.4 Metadata Detector

```go
For PDF/MOV/Images:
  Algorithm:
    1. Initialize ExifTool
    2. Read metadata field
    3. Compare with signature
    4. Return boolean match

For Office Documents:
  Algorithm:
    1. Unzip document
    2. Read docProps/core.xml
    3. Parse <dc:creator> element
    4. Compare with signature
    5. Return boolean match
```

##### 3.5 Watermark Detector (PDF)

**Function:** `detectWatermarkPDF()` (main.go:154-181)

```go
Algorithm:
1. Execute external pdftotext command
2. Read generated text file
3. Search for signature string
4. Delete temporary text file
5. Return boolean match
```

**External Dependency:** Requires `pdftotext` in system PATH or current directory.

##### 3.6 Leak Reporter

**Function:** `detectLeak()` (main.go:188-216)

```go
Algorithm:
1. Read database CSV
2. For each entry:
   - Run detectSignature()
   - If any method matches, report entry
3. Display all matches with detection methods
```

**Output Format:**
```
File leaked by: [Name] ([Email])
Email Address: [Email]
Methods: Hash: ✓ Binary: ✓ Metadata: ✓ Watermark: ✗
```

## Data Flow

### Distribution Data Flow

```
1. User Input
   ├─ Base File (secret.pdf)
   ├─ Targets File (recipients.csv)
   └─ Flags (-n, -binary, -metadata, -watermark, -email)

2. Initialization
   ├─ Parse flags
   ├─ Validate files exist
   └─ Create project directory

3. Database Generation
   ├─ Read targets file
   ├─ For each target:
   │  ├─ Generate UUID signature
   │  └─ Calculate base file hash
   └─ Write db.csv

4. File Processing (for each target)
   ├─ Copy base file to target directory
   ├─ Apply binary signature (if enabled)
   ├─ Apply metadata signature (if enabled)
   ├─ Apply watermark (if PDF and enabled)
   └─ Calculate final file hash

5. Email Distribution (optional)
   ├─ Read CONFIG file
   ├─ Read email template
   ├─ For each target:
   │  ├─ Replace {{Name}} in template
   │  ├─ Encode file as base64
   │  └─ Send email via selected method
   └─ Report delivery status

6. Completion
   └─ Display success message with project location
```

### Validation Data Flow

```
1. User Input
   ├─ Project Name (-n)
   └─ Leaked File (-f)

2. Initialization
   ├─ Parse flags
   ├─ Validate project directory exists
   └─ Validate leaked file exists

3. Database Loading
   ├─ Read <project_name>/db.csv
   └─ Parse all entries into memory

4. Detection Process (for each database entry)
   ├─ Hash Detection
   │  ├─ Calculate SHA256 of leaked file
   │  └─ Compare with database hash
   │
   ├─ Binary Detection
   │  ├─ Scan leaked file line-by-line
   │  └─ Search for signature string
   │
   ├─ Metadata Detection
   │  ├─ Read metadata field (ExifTool or XML)
   │  └─ Compare with signature
   │
   └─ Watermark Detection (PDF only)
      ├─ Execute pdftotext
      ├─ Read extracted text
      └─ Search for signature string

5. Matching
   ├─ Collect all entries where any method matched
   └─ Store detection method results

6. Reporting
   ├─ Display each match
   ├─ Show which detection methods succeeded
   └─ Provide recipient details
```

## Design Patterns

### 1. Single Responsibility

Each function has one clear purpose:
- `generateSignature()` - Only signature generation
- `appendSignature()` - Only binary signature
- `addMetadataSignature()` - Only metadata signature
- `detectSignature()` - Only detection orchestration

### 2. Fail-Fast Validation

```go
// Immediate validation at startup
if *projectName == "" || *baseFile == "" {
    fmt.Println("Required parameters missing")
    os.Exit(1)
}
```

### 3. Dependency Injection

Configuration passed via CONFIG file rather than hard-coded, allowing runtime customization.

### 4. Defense in Depth

Multiple independent signature methods ensure redundancy.

### 5. Separation of Concerns

Clear separation between:
- CLI handling (main function)
- Business logic (signature functions)
- I/O operations (file functions)
- External integrations (email functions)

## Technology Choices

### Go Language

**Rationale:**
- ✅ Single binary compilation (easy deployment)
- ✅ Cross-platform support
- ✅ Strong standard library (crypto, IO, HTTP)
- ✅ Fast execution
- ✅ Static typing (fewer runtime errors)

### Single-File Design

**File:** main.go (859 lines)

**Rationale:**
- ✅ Simple to understand and audit
- ✅ Easy to deploy (one file + dependencies)
- ✅ No complex module system
- ❌ Limited scalability for large features

**Refactoring Opportunity:** Could split into packages:
```
cmd/wholeaked/main.go
pkg/signature/generator.go
pkg/signature/embedder.go
pkg/detection/detector.go
pkg/email/sender.go
```

### External Tools Integration

**ExifTool:** Mature, battle-tested metadata tool with broad format support

**pdftotext:** Standard PDF text extraction with wide availability

**Alternative Considered:** Pure Go implementations exist but lack feature parity.

### CSV Database

**Rationale:**
- ✅ Human-readable
- ✅ No database server required
- ✅ Easy to parse and edit
- ❌ Not suitable for large scale (1000+ recipients)
- ❌ No built-in encryption

**Alternative:** SQLite for larger deployments.

## Performance Characteristics

### Time Complexity

| Operation | Complexity | Dominant Factor |
|-----------|------------|-----------------|
| Signature Generation | O(1) | UUID generation |
| Binary Signature | O(1) | Append operation |
| Metadata Signature | O(n) | XML parsing for Office docs |
| Watermark | O(p) | PDF pages (p) |
| Hash Calculation | O(n) | File size (n) |
| Binary Detection | O(n) | File size (n) |
| Metadata Detection | O(1) or O(n) | Format-dependent |
| Distribution | O(r × (n + e)) | Recipients (r), file size (n), email latency (e) |
| Validation | O(r × n) | Recipients (r), file size (n) |

### Space Complexity

**Disk Usage:**
```
Project Size = db.csv + (file_size × recipients)
db.csv ≈ 150 bytes per recipient
```

**Example:**
- 10MB file
- 100 recipients
- Database: ~15KB
- Files: 1GB
- Total: ~1.015GB

**Memory Usage:**
```
Base: ~50MB
File Processing: +file_size (streaming, not loaded entirely)
Database: +recipients × 150 bytes
Email: +file_size (for base64 encoding)
```

### Optimization Strategies

1. **Large Files:** Use `-binary=false` to skip append operation
2. **Many Recipients:** Disable email sending, use external bulk mailer
3. **Office Documents:** Metadata-only mode (skip binary to avoid ZIP overhead)
4. **Validation:** Early exit on first match (current implementation checks all)

## Security Architecture

### Threat Model

**Adversary Capabilities:**
- Access to signed file
- Knowledge of wholeaked tool existence
- Forensic analysis tools
- File editing software

**Assets to Protect:**
- Signature uniqueness (prevents forgery)
- Database integrity (ensures attribution accuracy)
- Email credentials (prevents unauthorized sending)

**Attack Surfaces:**
1. Signed files (adversary has full access)
2. Database files (must be protected)
3. CONFIG file (contains credentials)
4. Network communication (email sending)

### Security Controls

#### 1. Signature Unpredictability

**Control:** UUID v4 generation (cryptographically random)

```go
id := uuid.New() // Uses crypto/rand
```

**Strength:** 122 bits of entropy (UUID v4)

#### 2. Hash Integrity

**Control:** SHA256 cryptographic hash

```go
h := sha256.New()
```

**Strength:** Collision resistance, 256-bit security

#### 3. Multi-Layer Defense

**Control:** Four independent signature methods

**Strength:** Adversary must remove all signatures to avoid detection

#### 4. File Permissions

**Current:** 0644 (files), 0777 (directories)

**Recommendation:** 0600 (files), 0700 (directories)

### Security Weaknesses

| Weakness | Severity | Mitigation |
|----------|----------|------------|
| Plaintext signatures | Medium | Encrypt signatures |
| Database unencrypted | High | Implement encryption |
| TLS verification disabled | Medium | Enable in production |
| World-writable directories | Medium | Restrict permissions |
| No signature encryption | Medium | Add encryption layer |
| Watermark visibility with tools | Low | Expected trade-off |

## Scalability Analysis

### Current Limits

**Recipients:**
- Theoretical: Unlimited (UUID space)
- Practical: ~10,000 (disk space, processing time)
- Email: Depends on service limits

**File Sizes:**
- Theoretical: Unlimited
- Practical: Limited by memory for email base64 encoding
- Recommendation: <100MB per file

**Projects:**
- Unlimited (separate directories)

### Scaling Strategies

**Horizontal:**
- Run multiple instances with different project names
- Partition recipients across instances

**Vertical:**
- Use SSD for faster I/O
- Increase memory for larger files
- Use streaming email encoding

**Database:**
- Migrate to SQLite for >10,000 recipients
- Index on signature field for faster lookups

## Extension Points

### Adding New Signature Methods

```go
// In applySignature()
if customFlag {
    addCustomSignature(file, signature)
}

// In detectSignature()
customMatch := detectCustomSignature(file, signature)
```

### Adding New Email Providers

```go
func sendWithCustomProvider(targets [][]string, ...) {
    // Implement custom API
}

// In main()
if *customProviderFlag {
    sendWithCustomProvider(...)
}
```

### Adding New File Formats

```go
// Extend metadata signature
if strings.HasSuffix(file, ".newformat") {
    // Custom metadata handling
}
```

## Deployment Architecture

### Standalone Deployment

```
Server/Workstation
├─ wholeaked (binary)
├─ CONFIG
├─ template.txt
├─ exiftool (system installed)
├─ pdftotext (system installed)
└─ projects/
    ├─ project1/
    ├─ project2/
    └─ ...
```

### Docker Deployment (Future)

```dockerfile
FROM golang:1.17-alpine
RUN apk add exiftool poppler-utils
COPY wholeaked /usr/local/bin/
WORKDIR /projects
ENTRYPOINT ["wholeaked"]
```

### Multi-User Deployment

```
Shared Server
├─ wholeaked (shared binary)
├─ users/
    ├─ alice/
    │   ├─ CONFIG
    │   ├─ template.txt
    │   └─ projects/
    └─ bob/
        ├─ CONFIG
        ├─ template.txt
        └─ projects/
```

**Access Control:**
- User directories: 0700 permissions
- Shared binary: 0755 permissions
- Project databases: 0600 permissions

## Monitoring & Observability

### Current State

**Logging:**
- Minimal (colored console output only)
- No file logging
- No structured logging

**Metrics:**
- None

**Tracing:**
- None

### Recommendations

**Logging:**
```go
import "log/slog"

logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("Signature generated", "project", projectName, "target", targetName)
```

**Metrics:**
- Files processed
- Signatures generated
- Emails sent
- Detection matches
- Processing time per file

**Audit Trail:**
```csv
Timestamp,Project,Operation,Target,Success
2024-01-15T10:30:00Z,Q4Report,distribute,john@example.com,true
2024-01-20T14:22:00Z,Q4Report,validate,leaked.pdf,match:john@example.com
```

## Configuration Management

### Current Approach

**File:** CONFIG (INI-style format)

```ini
KEY=value
```

**Parser:** `parseConfigFile()` (main.go:840-858)

### Environment Variables (Future)

```bash
export WHOLEAKED_SENDGRID_KEY="..."
export WHOLEAKED_AWS_REGION="us-east-1"
```

### Configuration Hierarchy (Recommended)

1. Command-line flags (highest priority)
2. Environment variables
3. CONFIG file
4. Defaults (lowest priority)

## Conclusion

wholeaked's architecture prioritizes simplicity and effectiveness over scalability and enterprise features. The single-file design makes it easy to audit, deploy, and modify. The multi-layered signature approach provides robust leak detection despite potential signature removal attempts.

Key architectural strengths:
- Clear separation between distribution and validation
- Multiple independent detection methods
- Flexible email integration
- Minimal external dependencies

Areas for architectural improvement:
- Modularization for better code organization
- Database encryption and access control
- Comprehensive logging and auditing
- Configuration management enhancement
- Scalability optimizations

The architecture is well-suited for small to medium deployments (up to 1000 recipients per project) with moderate file sizes (under 100MB). For larger scale deployments, architectural changes would be needed, particularly around database management and email sending.
