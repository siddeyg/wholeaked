# wholeaked - Documentation Index

Welcome to the wholeaked documentation. This index will guide you to the right documentation based on your needs.

## Quick Navigation

| I want to... | Read this document |
|--------------|-------------------|
| **Understand what wholeaked does** | [README.md](../README.md) |
| **Get started using wholeaked** | [README.md](../README.md) |
| **Learn technical details** | [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) |
| **Fix bugs or apply patches** | [BUGS_AND_PATCHES.md](BUGS_AND_PATCHES.md) |
| **Get AI assistance context** | [claude.md](../claude.md) |
| **Read about the project in German** | [ARTIKEL_DEUTSCH.md](ARTIKEL_DEUTSCH.md) |

---

## Documentation Files

### User Documentation

#### [README.md](../README.md)
**Audience**: End users, administrators
**Purpose**: Getting started guide and user manual
**Contents**:
- What is wholeaked?
- Installation instructions
- Basic usage examples
- Configuration guide
- FAQ

**Read this if you**: Want to start using wholeaked

---

### Technical Documentation

#### [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)
**Audience**: Developers, system integrators, power users
**Purpose**: Comprehensive technical reference
**Contents**:
- Architecture overview
- Core components explained
- Data flow diagrams
- File format support matrix
- Detection mechanisms
- Email integration details
- API reference
- Usage examples
- Troubleshooting guide
- Performance characteristics

**Read this if you**: Need deep technical understanding, want to integrate wholeaked, or need to troubleshoot complex issues

**Sections**: 13 major sections, ~400 lines

---

### Development Documentation

#### [BUGS_AND_PATCHES.md](BUGS_AND_PATCHES.md)
**Audience**: Developers, maintainers, contributors
**Purpose**: Bug documentation and fix tracking
**Contents**:
- 7 documented bugs with severity ratings
- Detailed bug descriptions
- Impact analysis
- Patch files for each bug
- Application instructions
- Recommendations for fixes

**Bugs Covered**:
1. **CRITICAL**: TLS certificate validation disabled
2. **HIGH**: Unsafe array indexing
3. **MEDIUM**: Incorrect return value in exifRead
4. **MEDIUM**: Wrong error message
5. **MEDIUM**: Ignored error returns
6. **LOW**: Database write location
7. **LOW**: Deprecated ioutil usage

**Read this if you**: Want to fix bugs, contribute patches, or understand code quality issues

**Related files**: See [patches/](../patches/) directory for patch files

---

#### [claude.md](../claude.md)
**Audience**: AI assistants (Claude, ChatGPT, etc.), developers using AI tools
**Purpose**: Provide context for AI-assisted development
**Contents**:
- Project quick facts
- Core functionality summary
- Known issues reference
- Code characteristics
- Development guidelines
- API quick reference
- Common user mistakes
- Troubleshooting quick reference

**Read this if you**: Are using AI tools to work with this project, or want a concise technical overview

---

### Multilingual Documentation

#### [ARTIKEL_DEUTSCH.md](ARTIKEL_DEUTSCH.md)
**Audience**: German-speaking users and stakeholders
**Purpose**: Comprehensive German-language article about wholeaked
**Contents**:
- Project introduction (German)
- Use cases and applications
- Technical architecture
- Security analysis
- Practical examples
- Recommendations

**Length**: ~2000 words

**Read this if you**: Prefer German-language documentation or need to present the project to German-speaking audiences

---

## Patches Directory

#### [patches/](../patches/)
**Contents**: 7 patch files that fix documented bugs

| Patch | Bug Fixed | Severity |
|-------|-----------|----------|
| 001-fix-tls-validation.patch | TLS certificate validation | CRITICAL |
| 002-fix-unsafe-indexing.patch | Array bounds checking | HIGH |
| 003-fix-exifread-return.patch | Wrong return value | MEDIUM |
| 004-fix-error-message.patch | Incorrect error text | MEDIUM |
| 005-handle-ignored-errors.patch | Error handling | MEDIUM |
| 006-fix-db-write-location.patch | Database write logic | LOW |
| 007-update-deprecated-ioutil.patch | Deprecated API | LOW |

**Apply with**:
```bash
git apply patches/001-fix-tls-validation.patch
```

Or apply all:
```bash
for patch in patches/*.patch; do git apply "$patch"; done
```

---

## Documentation by Role

### I'm a User

**Start here**: [README.md](../README.md)
1. Read the README to understand what wholeaked does
2. Follow installation instructions
3. Try basic examples
4. Configure email settings if needed
5. Refer to [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) troubleshooting section if issues arise

### I'm a Developer

**Start here**: [claude.md](../claude.md) for overview, then [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)
1. Read claude.md for quick project context
2. Review TECHNICAL_DOCUMENTATION.md for architecture
3. Check BUGS_AND_PATCHES.md for known issues
4. Apply patches before making changes
5. Refer to API reference in TECHNICAL_DOCUMENTATION.md

### I'm a Security Researcher

**Start here**: [BUGS_AND_PATCHES.md](BUGS_AND_PATCHES.md)
1. Review documented security vulnerabilities
2. Check TECHNICAL_DOCUMENTATION.md security section
3. Analyze signature mechanisms in technical docs
4. Review attack vectors and limitations
5. Consider contributing additional security patches

### I'm a System Administrator

**Start here**: [README.md](../README.md), then [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)
1. Read README for basic deployment
2. Check email integration section in TECHNICAL_DOCUMENTATION.md
3. Review configuration section
4. Set up email services (SendGrid/SES/SMTP)
5. Test with small pilot before production deployment

### I'm Using AI Tools

**Start here**: [claude.md](../claude.md)
1. Feed claude.md to your AI assistant for context
2. Reference TECHNICAL_DOCUMENTATION.md for detailed questions
3. Use BUGS_AND_PATCHES.md when fixing issues
4. Ask AI to apply patches or make improvements

### I'm a German Speaker

**Start here**: [ARTIKEL_DEUTSCH.md](ARTIKEL_DEUTSCH.md)
1. Read the German article for comprehensive overview
2. Refer to README.md for English documentation
3. Check TECHNICAL_DOCUMENTATION.md for technical details (English)

---

## Documentation Standards

All documentation in this project follows these standards:

### Markdown Format
- GitHub-flavored Markdown
- Code blocks with language specification
- Tables for structured data
- Clear headings hierarchy

### Structure
- Table of contents for long documents
- Clear sections with descriptive headings
- Examples for complex concepts
- Quick reference tables

### Maintenance
- Date stamps on technical documents
- Version numbers where applicable
- Clear indication of status (draft/production)

---

## How to Contribute Documentation

1. **Found an Error?**
   - Create an issue describing the error
   - Submit a pull request with the fix
   - Update "Last Updated" date

2. **Want to Add Documentation?**
   - Follow existing markdown style
   - Add entry to this index
   - Submit pull request

3. **Translating Documentation?**
   - Create new file: ARTICLE_[LANGUAGE].md
   - Add to "Multilingual Documentation" section
   - Submit pull request

---

## Documentation Statistics

| Document | Lines | Words | Size | Audience |
|----------|-------|-------|------|----------|
| README.md | ~200 | ~1500 | ~10KB | Users |
| TECHNICAL_DOCUMENTATION.md | ~850 | ~6500 | ~50KB | Developers |
| BUGS_AND_PATCHES.md | ~400 | ~3000 | ~23KB | Developers |
| claude.md | ~350 | ~2000 | ~15KB | AI/Developers |
| ARTIKEL_DEUTSCH.md | ~300 | ~2000 | ~15KB | German speakers |
| INDEX.md | ~250 | ~1200 | ~10KB | All |
| **TOTAL** | **~2350** | **~16200** | **~123KB** | - |

---

## Project Files Reference

### Source Code
- **main.go**: Single source file (858 lines, all application code)

### Configuration
- **CONFIG**: Email service configuration
- **template.txt**: Email template with {{Name}} placeholder
- **go.mod**: Go module dependencies
- **go.sum**: Dependency checksums

### Legal
- **LICENSE**: BSD 3-Clause license

### Version Control
- **.gitignore**: Git ignore rules

---

## External Resources

### Official Resources
- **GitHub Repository**: [github.com/utkusen/wholeaked](https://github.com/utkusen/wholeaked)
- **Author**: Utku Sen (@utkusen)

### Dependencies Documentation
- **Go**: https://golang.org/doc/
- **AWS SDK Go**: https://docs.aws.amazon.com/sdk-for-go/
- **SendGrid API**: https://docs.sendgrid.com/
- **pdfcpu**: https://github.com/pdfcpu/pdfcpu
- **exiftool**: https://exiftool.org/

### Related Tools
- **exiftool**: Metadata manipulation
- **pdftotext**: Part of Poppler utils

---

## Quick Start Paths

### Path 1: Just Want to Use It (5 minutes)
1. README.md → Installation
2. README.md → Basic Example
3. Done!

### Path 2: Professional Deployment (30 minutes)
1. README.md → Overview
2. TECHNICAL_DOCUMENTATION.md → Email Integration
3. TECHNICAL_DOCUMENTATION.md → Configuration
4. BUGS_AND_PATCHES.md → Apply critical patches
5. Test with pilot project

### Path 3: Development/Contribution (2 hours)
1. claude.md → Quick context
2. TECHNICAL_DOCUMENTATION.md → Full read
3. BUGS_AND_PATCHES.md → Review all bugs
4. Apply all patches
5. Review main.go source code
6. Set up development environment
7. Run manual tests

### Path 4: Security Audit (1 hour)
1. BUGS_AND_PATCHES.md → Security vulnerabilities
2. TECHNICAL_DOCUMENTATION.md → Security Considerations
3. TECHNICAL_DOCUMENTATION.md → Detection Mechanisms
4. Review source code (main.go)
5. Test signature resilience

---

## Frequently Asked Questions

### Where should I start?

**Users**: [README.md](../README.md)
**Developers**: [claude.md](../claude.md)
**Security Researchers**: [BUGS_AND_PATCHES.md](BUGS_AND_PATCHES.md)

### Which bugs should I fix first?

Apply patches in this order:
1. 001 (CRITICAL: TLS validation)
2. 002 (HIGH: Array bounds)
3. 003-007 (Other improvements)

### Is there a getting started guide?

Yes, see [README.md](../README.md)

### Where is the API documentation?

See [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) → API Reference section

### How do I troubleshoot issues?

See [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) → Troubleshooting section

### Are there tests?

No automated tests currently exist. See BUGS_AND_PATCHES.md recommendations.

### Can I contribute?

Yes! Check BUGS_AND_PATCHES.md for known issues, or submit new bug reports/features via GitHub.

---

## Documentation Changelog

### 2025-11-17 - v1.0 (Initial Release)
- Created TECHNICAL_DOCUMENTATION.md (comprehensive technical reference)
- Created BUGS_AND_PATCHES.md (7 bugs documented with patches)
- Created claude.md (AI assistant context)
- Created ARTIKEL_DEUTSCH.md (German article)
- Created INDEX.md (this file)
- Created 7 patch files in patches/ directory

---

## Contact and Support

For issues, questions, or contributions:
- **GitHub Issues**: Report bugs or request features
- **Pull Requests**: Submit code improvements
- **Documentation**: Submit documentation improvements

---

**Index Version**: 1.0
**Last Updated**: 2025-11-17
**Maintained By**: Project contributors
