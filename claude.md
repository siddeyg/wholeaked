# Claude AI - Project Context: wholeaked

This document provides context for AI assistants (like Claude) working with the wholeaked project.

## Project Summary

**wholeaked** is a document leak detection and tracking tool written in Go. It embeds unique, invisible signatures into documents before distribution, allowing administrators to identify the source of leaked documents by analyzing the signatures.

## Quick Facts

- **Language**: Go 1.17+
- **Architecture**: Single-file monolithic application (main.go, 858 lines)
- **Purpose**: Document tracking and leak source identification
- **License**: BSD 3-Clause
- **Author**: Utku Sen (@utkusen)
- **Dependencies**: 7 external Go modules + exiftool and pdftotext binaries

## Core Functionality

### What It Does

1. **Signature Generation**: Creates unique UUID-based signatures for each recipient
2. **Multi-layer Embedding**: Applies signatures via three methods:
   - Binary signature (appended to file)
   - Metadata signature (embedded in EXIF/metadata)
   - Watermark signature (invisible text in PDFs)
3. **Distribution**: Sends signed files via SendGrid, AWS SES, or SMTP
4. **Leak Detection**: Validates leaked files against signature database

### File Support

- **Full Support**: PDF, JPG, PNG, GIF, MOV, EPS, AI, PSD
- **Partial Support**: DOCX, XLSX, PPTX (metadata only, no binary signatures)

## Project Structure

```
wholeaked/
├── main.go              # Single source file (all code)
├── CONFIG               # Email configuration
├── template.txt         # Email template
├── go.mod              # Go dependencies
├── go.sum              # Dependency checksums
├── README.md           # User documentation
├── LICENSE             # BSD 3-Clause
├── .gitignore
├── docs/               # Created by analysis
│   ├── BUGS_AND_PATCHES.md
│   └── TECHNICAL_DOCUMENTATION.md
└── patches/            # Created by analysis
    ├── 001-fix-tls-validation.patch
    ├── 002-fix-unsafe-indexing.patch
    ├── 003-fix-exifread-return.patch
    ├── 004-fix-error-message.patch
    ├── 005-handle-ignored-errors.patch
    ├── 006-fix-db-write-location.patch
    └── 007-update-deprecated-ioutil.patch
```

### Runtime Structure

When a project is created, the following structure is generated:

```
<project_name>/
├── db.csv              # Signature database
└── files/
    ├── <recipient_1>/
    │   └── <signed_file>
    ├── <recipient_2>/
    │   └── <signed_file>
    └── ...
```

## Key Design Patterns

### Signature Format

```
75746b7573656e-<UUID>

where:
- 75746b7573656e = hex("utkusen")
- UUID = RFC 4122 compliant UUID
```

### Database Format (CSV)

```
Name,Email,Signature,FileHash,FilePath
```

### Detection Methods (in order of resilience)

1. **File Hash** (SHA256): 100% accurate, 0% resilient (any change breaks it)
2. **Binary Signature**: High accuracy, medium resilience
3. **Metadata Signature**: High accuracy, low-medium resilience
4. **Watermark** (PDF only): High accuracy, medium resilience

## Common Operations

### Creating Signed Files

```bash
./wholeaked -n project_name -f base_file.pdf -t targets.txt
```

### Detecting Leaks

```bash
./wholeaked -n project_name -f leaked_file.pdf -validate
```

### With Email Distribution

```bash
./wholeaked -n project_name -f file.pdf -t targets.txt -sendgrid
./wholeaked -n project_name -f file.pdf -t targets.txt -ses
./wholeaked -n project_name -f file.pdf -t targets.txt -smtp
```

## Known Issues and Bugs

See `docs/BUGS_AND_PATCHES.md` for comprehensive bug documentation.

### Critical Issues

1. **TLS Certificate Validation Disabled** (main.go:829)
   - Security vulnerability in SMTP email function
   - Allows MITM attacks
   - **Fix**: Apply patch 001

2. **Unsafe Array Indexing** (multiple locations)
   - No bounds checking on string splits
   - Can cause runtime panics
   - **Fix**: Apply patch 002

### Other Issues

- Incorrect return value in exifRead (returns "/dev/null" instead of "")
- Wrong error messages
- Ignored error returns
- Database written inside loop (should be outside)
- Deprecated ioutil package usage

## Code Characteristics

### Good Practices

- Clear function names
- Logical separation of concerns
- Good use of external libraries
- Color-coded terminal output

### Areas for Improvement

1. **No Tests**: Zero unit or integration tests
2. **Error Handling**: Uses os.Exit(1) instead of returning errors
3. **Monolithic**: All code in single file
4. **No Logging**: Only stdout prints
5. **Hard-coded Values**: Magic numbers and strings
6. **No Input Validation**: Assumes well-formed input
7. **Deprecated APIs**: Uses ioutil instead of os package

## Development Guidelines

### When Making Changes

1. **Read First**: Check `docs/TECHNICAL_DOCUMENTATION.md` for detailed API reference
2. **Test Manually**: No automated tests exist, so manual testing is critical
3. **Check Patches**: Review `docs/BUGS_AND_PATCHES.md` before modifying code
4. **Maintain Compatibility**: Single-file design should be preserved unless refactoring
5. **Update Documentation**: Keep docs in sync with code changes

### Testing Checklist

- [ ] Create project with sample file
- [ ] Verify all three signature types are applied
- [ ] Check database is created correctly
- [ ] Validate detection works for all signature types
- [ ] Test with multiple file formats
- [ ] Verify email sending (if implemented)
- [ ] Test error handling with invalid inputs

## Dependencies Explained

### Go Modules

- **aws-sdk-go**: AWS SES email integration
- **go-exiftool**: Metadata reading/writing (requires exiftool binary)
- **fatih/color**: Terminal color output
- **google/uuid**: UUID generation for signatures
- **pdfcpu**: PDF manipulation and watermarking
- **sendgrid-go**: SendGrid email API
- **gomail.v2**: SMTP email sending

### External Binaries

- **exiftool**: Metadata manipulation (Perl script)
- **pdftotext**: Extract text from PDF including invisible watermarks

## Security Considerations

### What This Tool Protects Against

- ✅ Naive file sharing (email forwarding, upload to public sites)
- ✅ Minor file modifications
- ✅ Format preservation leaks

### What This Tool Doesn't Protect Against

- ❌ Screenshots
- ❌ Print and scan
- ❌ OCR conversion
- ❌ Binary hex editing
- ❌ Metadata stripping tools
- ❌ Sophisticated attackers

### Privacy and Ethics

This tool is designed for **legitimate document tracking** in:
- Corporate environments
- Legal discovery
- Government security
- Academic integrity

**Not intended for**:
- Unauthorized surveillance
- Privacy violations
- Malicious tracking

## Common User Mistakes

1. **Using Google Docs for Office files**: Must use Microsoft Office
2. **Forgetting to install exiftool/pdftotext**: Required dependencies
3. **Not configuring email settings**: Required for distribution
4. **Assuming signatures are unbreakable**: They can be removed with effort
5. **Not testing detection before trusting it**: Always validate detection works

## Troubleshooting Quick Reference

| Error | Cause | Solution |
|-------|-------|----------|
| "Document doesn't contain core.xml" | Google Docs/LibreOffice | Use Microsoft Office |
| "Couldn't run pdftotext binary" | Binary not found | Install poppler-utils, copy to current dir |
| "Invalid database format" | Corrupted CSV | Delete project, recreate (or apply patch 002) |
| Email not sending | API key/credentials | Check CONFIG file |
| Panic: index out of range | Malformed CSV | Apply patch 002 |

## API Quick Reference

### Key Functions

```go
// Signature operations
generateSignature() string
applySignature(file, signature string, binary, metadata, watermark bool)

// Detection
detectLeak(file, dbPath string)
detectSignature(file, signature, hash string) (binary, hash, metadata, watermark bool)

// File operations
copyFile(src, dest string) error
getHash(file string) string

// Email
sendWithSendgrid(toName, toEmail, fromName, fromEmail, subject, bodyFile, contentType, attachment string)
sendWithSES(..., region string)
sendWithSMTP(...)

// Database
generateTargetDB(file string, targets []string)
readTargets(file string) []string
```

## Performance Characteristics

- **Small files (<10MB)**: Very fast (< 1 second per file)
- **Large PDFs (>100MB)**: Slow watermark application (10-30 seconds)
- **Many recipients (>100)**: Sequential processing, email sending is bottleneck
- **Detection**: Fast (< 1 second for most files)

## Recommended Improvements

If asked to enhance the project:

1. **Add Tests**: Unit tests for all core functions
2. **Refactor Error Handling**: Return errors instead of os.Exit
3. **Modularize**: Split into packages
4. **Add Logging**: Structured logging with levels
5. **Input Validation**: Validate all user inputs
6. **Concurrent Email**: Use goroutines for email sending
7. **Web Interface**: Add optional web UI
8. **Database**: Use SQLite instead of CSV

## Git History Notes

Recent fixes (already in codebase):
- Fixed resource leak with defer in for loop
- Fixed expression that would always be false
- Added .gitignore

## Documentation Files

All documentation created during analysis:

1. **TECHNICAL_DOCUMENTATION.md**: Comprehensive technical reference
2. **BUGS_AND_PATCHES.md**: Bug reports and patch files
3. **claude.md**: This file (AI context)
4. **Patches (001-007)**: Git-applicable patch files for all bugs

## Questions to Ask User

When working on this project, consider asking:

1. "Which patches would you like me to apply?"
2. "Should I add tests for the changes?"
3. "Do you want me to refactor any specific part?"
4. "Should I maintain backward compatibility?"
5. "Do you need additional file format support?"

## Important Notes for AI Assistants

1. **Single File Design**: All code is in main.go - this is intentional for simplicity
2. **No Breaking Changes**: Unless explicitly requested, maintain CLI compatibility
3. **Test Thoroughly**: No automated tests means manual testing is critical
4. **Document Changes**: Update docs if making significant changes
5. **Security First**: Pay special attention to security issues (see BUGS_AND_PATCHES.md)
6. **Patch Order**: If applying multiple patches, apply in order (001, 002, etc.)

## Related Resources

- **Original README**: User-focused documentation
- **LICENSE**: BSD 3-Clause license terms
- **Go Modules**: See go.mod for exact dependency versions

---

**Document Purpose**: Provide AI assistants with quick, comprehensive context about the wholeaked project to enable effective assistance without requiring extensive code analysis.

**Last Updated**: 2025-11-17
**Version**: 1.0
