# wholeaked Documentation Index

## Welcome

This is the comprehensive documentation for **wholeaked**, a forensic file leak detection tool that identifies the source of leaked documents through multi-layered signature embedding.

**Project:** wholeaked
**Author:** Utku Sen
**License:** BSD 3-Clause
**Repository:** https://github.com/utkusen/wholeaked
**Documentation Version:** 1.0
**Last Updated:** 2025-11-16

---

## Quick Navigation

### Getting Started
- [README.md](../README.md) - Project overview and installation
- [Quick Start Guide](#quick-start)
- [Command Reference](command-reference.md) - Complete flag and option documentation

### Core Documentation
- [Architecture Documentation](architecture.md) - System design and implementation
- [Security Analysis](security-analysis.md) - Threat modeling and vulnerability assessment
- [Claude's Analysis](../claude.md) - Comprehensive project analysis by AI

### Language-Specific
- [German Article](artikel-deutsch.md) - Ausführlicher Artikel auf Deutsch (2000+ Wörter)

---

## Documentation Structure

### 1. Overview Documents

#### README.md (Project Root)
**Purpose:** Project introduction and basic usage
**Audience:** First-time users, developers
**Topics:**
- What wholeaked does
- Installation instructions
- Basic usage examples
- Requirements and dependencies

**Start here if:** You're new to wholeaked

---

#### claude.md (Project Root)
**Purpose:** Comprehensive analysis of the wholeaked project
**Audience:** Developers, security analysts, technical managers
**Topics:**
- Executive summary
- Core concepts and features
- Technical implementation details
- Architecture overview
- Use cases and workflows
- Security considerations
- Performance analysis
- Future enhancements
- Legal and compliance considerations

**Length:** ~15,000 words
**Start here if:** You need a complete understanding of the project

**Key Sections:**
- [Core Concept](../claude.md#core-concept)
- [Key Features](../claude.md#key-features)
- [Architecture Overview](../claude.md#architecture-overview)
- [Technical Implementation](../claude.md#technical-implementation)
- [Dependencies](../claude.md#dependencies)
- [Security Analysis](../claude.md#security-analysis)
- [Use Cases](../claude.md#use-cases)
- [Operational Workflows](../claude.md#operational-workflows)
- [Limitations](../claude.md#limitations--known-issues)

---

### 2. Technical Documentation

#### docs/architecture.md
**Purpose:** Deep dive into system architecture and design
**Audience:** Developers, software architects
**Topics:**
- System architecture diagrams
- Component breakdown
- Data flow analysis
- Design patterns used
- Technology choices and rationale
- Performance characteristics
- Scalability analysis
- Extension points
- Deployment architectures

**Length:** ~8,000 words
**Start here if:** You're modifying the code or planning integrations

**Key Sections:**
- [High-Level Architecture](architecture.md#high-level-architecture)
- [Component Breakdown](architecture.md#component-breakdown)
- [Signature Embedding Engines](architecture.md#signature-embedding-engines)
- [Data Flow](architecture.md#data-flow)
- [Design Patterns](architecture.md#design-patterns)
- [Performance Characteristics](architecture.md#performance-characteristics)
- [Scalability Analysis](architecture.md#scalability-analysis)

---

#### docs/security-analysis.md
**Purpose:** Comprehensive security assessment
**Audience:** Security professionals, compliance officers, risk managers
**Topics:**
- Threat modeling (4 adversary profiles)
- Vulnerability assessment
- Attack scenarios with detection probabilities
- Security controls analysis
- Cryptographic analysis
- Compliance considerations (GDPR)
- Security recommendations (prioritized)
- Incident response procedures

**Length:** ~10,000 words
**Start here if:** You're assessing security posture or compliance

**Key Sections:**
- [Threat Model](security-analysis.md#threat-model)
- [Vulnerability Assessment](security-analysis.md#vulnerability-assessment)
- [Attack Scenarios](security-analysis.md#attack-scenarios)
- [Security Controls](security-analysis.md#security-controls-analysis)
- [Compliance & Legal](security-analysis.md#compliance--legal-considerations)
- [Recommendations](security-analysis.md#security-recommendations)
- [Incident Response](security-analysis.md#incident-response)

---

#### docs/command-reference.md
**Purpose:** Complete command-line reference with examples
**Audience:** All users (reference document)
**Topics:**
- All command-line flags documented
- Configuration file formats
- Usage examples for every scenario
- Error messages and solutions
- Performance optimization tips
- Troubleshooting guide

**Length:** ~6,000 words
**Start here if:** You need specific command syntax or examples

**Key Sections:**
- [Required Flags](command-reference.md#required-flags)
- [Signature Method Flags](command-reference.md#signature-method-flags)
- [Email Sending Flags](command-reference.md#email-sending-flags)
- [Usage Examples](command-reference.md#usage-examples)
- [Configuration Files](command-reference.md#configuration-files)
- [Error Messages](command-reference.md#error-messages)
- [Troubleshooting](command-reference.md#troubleshooting)

---

### 3. Language-Specific Documentation

#### docs/artikel-deutsch.md
**Purpose:** Comprehensive German-language article about wholeaked
**Audience:** German-speaking security professionals and managers
**Topics:**
- Project overview and motivation
- Technical implementation
- Security analysis
- Use cases for German organizations
- Compliance with German/EU regulations
- Recommendations for deployment

**Length:** ~2,000 words (German)
**Start here if:** You need German-language documentation

---

## Quick Start

### Installation

```bash
# Clone repository
git clone https://github.com/utkusen/wholeaked.git
cd wholeaked

# Build from source
go build -o wholeaked main.go

# Optional: Install dependencies
apt-get install libimage-exiftool-perl  # For metadata signatures
apt-get install poppler-utils            # For PDF watermark detection
```

### First Distribution

1. **Create targets file** (`targets.txt`):
   ```
   John Doe,john@example.com
   Jane Smith,jane@example.com
   ```

2. **Run wholeaked**:
   ```bash
   ./wholeaked -n MyFirstProject -f document.pdf -t targets.txt
   ```

3. **Check output**:
   ```
   MyFirstProject/
   ├── db.csv
   └── files/
       ├── John_Doe/document.pdf
       └── Jane_Smith/document.pdf
   ```

4. **Distribute files** to recipients (manually or via email flag)

### First Validation

```bash
./wholeaked -n MyFirstProject -f leaked_document.pdf -validate
```

**See:** [Command Reference](command-reference.md) for more examples

---

## Documentation by Use Case

### I want to...

#### Understand what wholeaked does
→ Read [README.md](../README.md) and [claude.md Core Concept](../claude.md#core-concept)

#### Set up wholeaked for my organization
→ Read [Quick Start](#quick-start) and [Command Reference](command-reference.md)

#### Configure email distribution
→ Read [Command Reference: Email Flags](command-reference.md#email-sending-flags)

#### Understand the technical architecture
→ Read [Architecture Documentation](architecture.md)

#### Assess security and risk
→ Read [Security Analysis](security-analysis.md)

#### Validate a leaked file
→ Read [Command Reference: Validation](command-reference.md#validation-flag)

#### Integrate wholeaked into my workflow
→ Read [Architecture: Extension Points](architecture.md#extension-points)

#### Understand legal/compliance implications
→ Read [Security Analysis: Compliance](security-analysis.md#compliance--legal-considerations)

#### Troubleshoot issues
→ Read [Command Reference: Troubleshooting](command-reference.md#troubleshooting)

#### Learn about vulnerabilities
→ Read [Security Analysis: Vulnerabilities](security-analysis.md#vulnerability-assessment)

#### Contribute to the project
→ Read [Architecture](architecture.md) and [claude.md](../claude.md)

#### Read in German
→ Read [Artikel auf Deutsch](artikel-deutsch.md)

---

## Documentation by Audience

### For End Users
**Your goal:** Use wholeaked to track document distribution

**Read:**
1. [README.md](../README.md) - Overview
2. [Command Reference](command-reference.md) - How to use
3. [Quick Start](#quick-start) - Get started quickly

**Skip:**
- Architecture details
- Source code analysis

---

### For Security Professionals
**Your goal:** Assess security and risk

**Read:**
1. [Security Analysis](security-analysis.md) - Complete security assessment
2. [claude.md Security Section](../claude.md#security-analysis) - Security overview
3. [Architecture](architecture.md) - Understanding internals

**Focus on:**
- Threat model
- Vulnerabilities
- Attack scenarios
- Compliance requirements

---

### For Developers
**Your goal:** Understand, modify, or extend wholeaked

**Read:**
1. [Architecture](architecture.md) - System design
2. [claude.md Technical Implementation](../claude.md#technical-implementation) - Code details
3. [Command Reference](command-reference.md) - CLI behavior

**Focus on:**
- Component breakdown
- Data flow
- Extension points
- Technology stack

---

### For Compliance Officers
**Your goal:** Ensure regulatory compliance

**Read:**
1. [Security Analysis: Compliance](security-analysis.md#compliance--legal-considerations) - GDPR and legal
2. [claude.md Legal Section](../claude.md#legal--compliance-considerations) - Compliance overview

**Focus on:**
- GDPR requirements
- Data retention
- Evidence admissibility
- Terms of use

---

### For Managers/Decision Makers
**Your goal:** Understand capabilities and limitations

**Read:**
1. [claude.md Executive Summary](../claude.md#executive-summary) - High-level overview
2. [claude.md Use Cases](../claude.md#use-cases) - Practical applications
3. [Security Analysis: Threat Model](security-analysis.md#threat-model) - What it protects against

**Focus on:**
- Capabilities
- Limitations
- Use cases
- ROI considerations

---

## Key Concepts

### Signature Methods

wholeaked uses four independent signature embedding methods:

1. **Hash Signature**
   - SHA256 of entire file
   - Detects unmodified files
   - Stored in database, not in file

2. **Binary Signature**
   - Appends UUID to end of file
   - Works across formats
   - Easy to detect but provides redundancy

3. **Metadata Signature**
   - Embeds in file metadata (EXIF, XML)
   - Format-specific fields
   - Survives many editing operations

4. **Watermark (PDF only)**
   - Invisible text watermark
   - Survives print/scan (if OCR'd)
   - Requires pdftotext for detection

**Learn more:** [claude.md: Signature Methods](../claude.md#signature-embedding-methods)

---

### Distribution Workflow

```
Base File + Recipients → Generate Unique Signatures →
Embed Signatures → Store Database → Create Files →
[Optional] Send Emails → Complete
```

**Learn more:** [Architecture: Data Flow](architecture.md#distribution-data-flow)

---

### Validation Workflow

```
Leaked File + Project Database → Extract Signatures →
Compare All Methods → Identify Matches → Report Results
```

**Learn more:** [Architecture: Validation Flow](architecture.md#validation-data-flow)

---

## Technical Specifications

### Supported File Formats

| Format | Hash | Binary | Metadata | Watermark |
|--------|------|--------|----------|-----------|
| PDF | ✓ | ✓ | ✓ | ✓ |
| DOCX | ✓ | ✗* | ✓ | ✗ |
| XLSX | ✓ | ✗* | ✓ | ✗ |
| PPTX | ✓ | ✗* | ✓ | ✗ |
| MOV | ✓ | ✓ | ✓ | ✗ |
| JPG/PNG | ✓ | ✓ | ✓ | ✗ |
| Other | ✓ | ✓ | ✗ | ✗ |

*Skipped (would corrupt ZIP structure)

**Learn more:** [claude.md: File Format Support](../claude.md#broad-file-format-support)

---

### System Requirements

**Runtime:**
- Go 1.17+ (for building from source)
- Linux/macOS/Windows

**Optional Dependencies:**
- ExifTool (for metadata signatures)
- pdftotext (for PDF watermark detection)

**For Email Sending:**
- Sendgrid API key OR
- AWS CLI configured OR
- SMTP server credentials

**Learn more:** [claude.md: Dependencies](../claude.md#dependencies)

---

### Performance Metrics

| Operation | Typical Time |
|-----------|--------------|
| Signature generation | <1ms |
| Binary signature embed | <10ms |
| Metadata signature | 50-200ms |
| PDF watermark | 100ms-1s |
| Hash calculation (10MB) | ~50ms |
| Validation (all methods) | 200ms-2s |

**Learn more:** [Architecture: Performance](architecture.md#performance-characteristics)

---

## Security Summary

### Effective Against
✅ Casual leakers (no awareness)
✅ Aware leakers (basic counter-measures)
⚠️ Sophisticated attackers (partial effectiveness)

### Not Effective Against
❌ Determined attackers with forensic tools
❌ Insiders with database access
❌ Screenshot/re-photograph attacks

### Critical Vulnerabilities
- Unencrypted database (signature theft)
- Plaintext signatures (easy removal)
- No access controls (unauthorized access)

**Learn more:** [Security Analysis](security-analysis.md)

---

## Best Practices

### Before Distribution
1. ✓ Test validation on signed files
2. ✓ Backup database securely
3. ✓ Configure email credentials
4. ✓ Review legal agreements
5. ✓ Inform recipients about watermarking

### During Distribution
1. ✓ Use secure email channels
2. ✓ Log all distributions
3. ✓ Verify delivery
4. ✓ Store database separately from files
5. ✓ Restrict database access

### If Leak Occurs
1. ✓ Obtain leaked file copy
2. ✓ Run validation immediately
3. ✓ Preserve evidence (file + logs)
4. ✓ Document discovery details
5. ✓ Consult legal before action

**Learn more:** [claude.md: Best Practices](../claude.md#best-practices)

---

## Common Questions

### Can signatures be removed?
Yes, with enough effort. wholeaked uses multiple independent signatures to increase resilience, but determined attackers can remove all signatures. It's most effective against casual and moderately sophisticated leakers.

**Learn more:** [Security Analysis: Attack Scenarios](security-analysis.md#attack-scenarios)

### Does it work with Google Docs?
No. Google Docs strips metadata signatures on import/export. Use desktop Office applications (Microsoft Office, LibreOffice with caution).

**Learn more:** [claude.md: Limitations](../claude.md#limitations--known-issues)

### Is it GDPR compliant?
It can be, with proper configuration. The database contains personal data (names, emails), requiring appropriate safeguards, retention policies, and recipient rights procedures.

**Learn more:** [Security Analysis: GDPR](security-analysis.md#gdpr-compliance)

### Can I use it for images?
Yes. Images support hash, binary, and metadata signatures. Visual watermarks are not implemented but could be added.

**Learn more:** [Command Reference: Example 7](command-reference.md#example-7-image-file-distribution)

### How do I secure the database?
Encrypt the database file, restrict permissions to 0600, store in access-controlled location, implement HMAC for integrity, and audit all access.

**Learn more:** [Security Analysis: Recommendations](security-analysis.md#security-recommendations)

---

## Contributing

This documentation was created through comprehensive analysis of the wholeaked codebase. To contribute:

1. **Report Issues:** https://github.com/utkusen/wholeaked/issues
2. **Submit Patches:** Fork and pull request
3. **Update Docs:** Edit markdown files and submit PR
4. **Security Issues:** Report privately to maintainer

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-16 | Initial comprehensive documentation |

---

## License

wholeaked is licensed under the BSD 3-Clause License.

Documentation is provided as-is for the benefit of the wholeaked community.

---

## Additional Resources

- **GitHub Repository:** https://github.com/utkusen/wholeaked
- **Author:** Utku Sen (https://utkusen.com)
- **Issue Tracker:** https://github.com/utkusen/wholeaked/issues

---

## Documentation Feedback

This documentation was generated through AI-assisted analysis. If you find errors, omissions, or have suggestions for improvement, please open an issue on GitHub.

**Analysis conducted by:** Claude (Anthropic)
**Analysis date:** 2025-11-16
**Codebase analyzed:** wholeaked main.go (859 lines)

---

*Navigate to any document above to explore wholeaked in depth.*
