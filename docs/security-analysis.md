# wholeaked Security Analysis

## Executive Summary

This document provides a comprehensive security analysis of wholeaked, covering threat modeling, vulnerability assessment, attack scenarios, and security recommendations. wholeaked is designed for forensic leak detection rather than leak prevention, which shapes its security model and trade-offs.

**Key Finding:** wholeaked provides effective forensic identification for casual to moderate adversaries but can be circumvented by determined attackers with advanced technical capabilities.

## Threat Model

### Adversary Profiles

#### Profile 1: Casual Leaker
**Characteristics:**
- No awareness of wholeaked
- Basic computer skills
- Forwards file unchanged

**Capabilities:**
- Email forwarding
- File upload to websites
- Basic file viewing

**Effectiveness Against:** ✅ High (all signatures intact)

#### Profile 2: Aware Leaker
**Characteristics:**
- Knows about watermarking
- Intermediate computer skills
- Attempts basic signature removal

**Capabilities:**
- Metadata stripping tools
- File format conversion
- PDF editing software

**Effectiveness Against:** ⚠️ Medium (some signatures survive)

#### Profile 3: Sophisticated Leaker
**Characteristics:**
- Knows specifically about wholeaked
- Advanced technical skills
- Forensic counter-measures

**Capabilities:**
- Hex editors
- Reverse engineering
- Format-specific manipulation
- Steganography analysis

**Effectiveness Against:** ❌ Low (can remove all signatures)

#### Profile 4: Insider with Database Access
**Characteristics:**
- Access to wholeaked database
- Knows all signatures
- Can forge evidence

**Capabilities:**
- Database manipulation
- Signature substitution
- False attribution

**Effectiveness Against:** ❌ None (can frame others)

### Assets

#### Primary Assets
1. **Signature Uniqueness**: Each signature must be unique to one recipient
2. **Database Integrity**: Database must accurately map signatures to recipients
3. **Detection Reliability**: Validation must correctly identify signatures
4. **Attribution Accuracy**: Matches must conclusively identify leakers

#### Secondary Assets
1. **Email Credentials**: API keys and passwords in CONFIG
2. **Project Files**: Signed files on disk
3. **Base Files**: Original unsigned documents
4. **Configuration Data**: Settings and templates

### Attack Goals

#### Adversary Goals
1. **Leak Without Detection**: Remove all signatures before leaking
2. **Frame Another User**: Replace signature with someone else's
3. **Deny Leaking**: Claim signature was planted
4. **Compromise Database**: Alter attribution records
5. **Steal Signatures**: Obtain database to understand signatures

#### Defender Goals
1. **Reliable Detection**: Identify leaker from leaked file
2. **Prevent Forgery**: Ensure signatures can't be faked
3. **Maintain Evidence**: Preserve forensic integrity
4. **Secure Distribution**: Protect credentials and files

## Vulnerability Assessment

### Critical Vulnerabilities

#### V1: Unencrypted Database (CVSS: 7.5 HIGH)

**Description:** Database stored as plaintext CSV

**Location:** `<project_name>/db.csv`

**Impact:**
- Signature disclosure
- Recipient list exposure
- Enables forgery attacks

**Exploitation:**
```bash
# Attacker with filesystem access
cat myproject/db.csv
# Sees all signatures, can replace in their file
```

**Mitigation:**
- Encrypt database with AES-256
- Use password-protected key
- Implement HMAC for integrity

**Fix Difficulty:** Medium

#### V2: SMTP TLS Verification Disabled (CVSS: 6.5 MEDIUM)

**Description:** TLS certificate verification skipped

**Location:** main.go:829
```go
d.TLSConfig = &tls.Config{InsecureSkipVerify: true}
```

**Impact:**
- Man-in-the-middle attacks
- Email interception
- Credential theft

**Exploitation:**
```
Attacker on network → MITM TLS → Intercept email with file
```

**Mitigation:**
```go
d.TLSConfig = &tls.Config{InsecureSkipVerify: false}
```

**Fix Difficulty:** Easy

#### V3: Plaintext Signatures (CVSS: 5.5 MEDIUM)

**Description:** Signatures embedded as plaintext strings

**Impact:**
- Easy to detect with strings command
- Simple to remove manually
- Searchable in forensic tools

**Exploitation:**
```bash
strings signed.pdf | grep "75746b7573656e"
# Find signature: 75746b7573656e-abc123...

# Remove it
sed -i 's/75746b7573656e-abc123...//g' signed.pdf
```

**Mitigation:**
- Encrypt signatures before embedding
- Use steganographic techniques
- Obfuscate signature format

**Fix Difficulty:** Hard (architectural change)

### High Vulnerabilities

#### V4: World-Writable Directories (CVSS: 5.9 MEDIUM)

**Description:** Project directories created with 0777 permissions

**Location:** main.go (various os.MkdirAll calls)

**Impact:**
- Unauthorized file access
- Database tampering
- Signature theft

**Mitigation:**
```go
os.MkdirAll(dir, 0700) // Owner only
```

**Fix Difficulty:** Easy

#### V5: CONFIG File Credential Exposure (CVSS: 6.0 MEDIUM)

**Description:** Plaintext credentials in CONFIG file

**Impact:**
- Email service compromise
- Unauthorized email sending
- Account takeover

**Exploitation:**
```bash
cat CONFIG | grep API_KEY
# Use stolen key for unauthorized actions
```

**Mitigation:**
- Environment variables
- Encrypted credential store
- OS keychain integration
- Restrict file permissions (0600)

**Fix Difficulty:** Medium

### Medium Vulnerabilities

#### V6: No Signature Verification (CVSS: 4.5 MEDIUM)

**Description:** No validation that signatures were actually embedded

**Impact:**
- Signature failure not detected
- False sense of security
- Attribution failures

**Mitigation:**
- Verify signatures after embedding
- Alert on embedding failures
- Test detection before distribution

**Fix Difficulty:** Easy

#### V7: Deterministic Signature Generation (CVSS: 4.0 LOW)

**Description:** Signatures use standard UUID v4 without additional entropy

**Impact:**
- Theoretical prediction if RNG compromised
- Pattern analysis possible

**Mitigation:**
- Additional entropy sources
- Hardware RNG
- Timestamp inclusion

**Fix Difficulty:** Easy

#### V8: No Database Backup (CVSS: 5.0 MEDIUM)

**Description:** No automatic database backup mechanism

**Impact:**
- Database loss = loss of attribution
- Accidental deletion catastrophic
- No recovery mechanism

**Mitigation:**
- Automatic backup on creation
- Remote storage option
- Version control integration

**Fix Difficulty:** Medium

## Attack Scenarios

### Scenario 1: Basic Signature Removal

**Attacker:** Aware Leaker (Profile 2)

**Attack Steps:**
1. Receive signed PDF
2. Use ExifTool to strip all metadata:
   ```bash
   exiftool -all= signed.pdf
   ```
3. Leak stripped file

**Defenses Bypassed:**
- ✅ Metadata signature removed

**Remaining Defenses:**
- ✅ Binary signature still present
- ✅ Watermark still present
- ❌ Hash signature broken (file modified)

**Detection Probability:** 90% (binary or watermark likely detected)

**Mitigation:**
- Multiple signature methods provide redundancy
- Binary signature survives metadata stripping

### Scenario 2: Format Conversion Attack

**Attacker:** Aware Leaker (Profile 2)

**Attack Steps:**
1. Receive signed PDF
2. Convert to DOCX using Zamzar/CloudConvert
3. Download DOCX and leak

**Defenses Bypassed:**
- ✅ All PDF-specific signatures lost

**Remaining Defenses:**
- ⚠️ Text content may preserve watermark (if converter does full OCR)
- ❌ Binary signature lost
- ❌ Metadata lost
- ❌ Hash broken

**Detection Probability:** 20% (only if watermark text survives)

**Mitigation:**
- Document usage policies preventing conversion
- DLP tools monitoring conversions
- Multiple file format distribution

### Scenario 3: Targeted Signature Removal

**Attacker:** Sophisticated Leaker (Profile 3)

**Attack Steps:**
1. Receive signed PDF
2. Run strings command to find signature:
   ```bash
   strings signed.pdf | grep "75746b7573656e"
   ```
3. Use hex editor to remove signature occurrences
4. Strip metadata with exiftool
5. Re-create PDF without watermark using pdftotext + converter
6. Leak cleaned file

**Defenses Bypassed:**
- ✅ Binary signature removed (hex edit)
- ✅ Metadata signature removed (exiftool)
- ✅ Watermark removed (PDF recreation)
- ✅ Hash broken (file modified)

**Remaining Defenses:**
- ❌ None

**Detection Probability:** 0%

**Mitigation:**
- Encrypt signatures
- Embed signatures in content structure, not just appended
- Use visual watermarks (survive printing/re-scanning)
- Legal deterrence

### Scenario 4: Signature Substitution (Framing)

**Attacker:** Insider with Database Access (Profile 4)

**Attack Steps:**
1. Access database: `cat myproject/db.csv`
2. Identify target victim's signature
3. Replace own signature in file with victim's signature:
   ```bash
   sed -i 's/75746b7573656e-attacker/75746b7573656e-victim/g' file.pdf
   ```
4. Leak file, victim is identified

**Defenses Bypassed:**
- ✅ All signature methods fooled
- ✅ Validation will match victim

**Remaining Defenses:**
- ❌ None (database compromise is game over)

**Detection Probability:** 0% (false positive for victim)

**Mitigation:**
- **Critical:** Encrypt and HMAC database
- Access control on database
- Audit logging of database access
- Digital signatures on database entries

### Scenario 5: Screenshot/Re-photograph

**Attacker:** Casual/Aware Leaker (Profiles 1-2)

**Attack Steps:**
1. Receive signed PDF
2. Take screenshots of each page
3. Leak screenshots

**Defenses Bypassed:**
- ✅ All signatures lost (new image files)

**Remaining Defenses:**
- ⚠️ Visual watermarks would survive (not implemented)

**Detection Probability:** 0%

**Mitigation:**
- Add visible watermarks (user name)
- Document "no photography" policies
- DRM/IRM for sensitive documents

### Scenario 6: Social Engineering Distribution

**Attacker:** Casual Leaker (Profile 1)

**Attack Steps:**
1. Alice receives signed file
2. Bob asks Alice to share the file
3. Alice forwards to Bob
4. Bob leaks the file
5. Alice is identified as leaker

**Defenses Bypassed:**
- ❌ None (system works as designed)

**Remaining Defenses:**
- ✅ All signatures intact
- ✅ Alice correctly identified as distribution point

**Detection Probability:** 100% (but identifies proxy, not ultimate leaker)

**Mitigation:**
- Policy: No forwarding allowed
- Education: Explain watermarking
- Legal: Forwarding = leaking in agreements
- Email warning in distribution: "This file is uniquely watermarked to you"

## Security Controls Analysis

### Existing Controls

| Control | Effectiveness | Coverage |
|---------|--------------|----------|
| Multi-layer signatures | High | All file types |
| UUID randomness | High | Signature uniqueness |
| SHA256 hashing | High | Unmodified files |
| Invisible watermarks | Medium | PDFs only |
| Metadata embedding | Medium | ExifTool-supported formats |
| Binary embedding | Low | Easy to remove |
| Database tracking | High | Attribution mapping |

### Missing Controls

| Control | Priority | Benefit |
|---------|----------|---------|
| Database encryption | Critical | Prevents signature theft |
| Signature encryption | High | Prevents easy removal |
| Access logging | High | Audit trail |
| TLS verification | High | Secure communications |
| File permission hardening | Medium | Access control |
| Signature verification | Medium | Quality assurance |
| Rate limiting | Low | Abuse prevention |

## Cryptographic Analysis

### Current Cryptography

#### UUID Generation
**Library:** `github.com/google/uuid`

**Implementation:**
```go
func (UUID) New() UUID {
    uuid := make([]byte, 16)
    io.ReadFull(rand.Reader, uuid) // crypto/rand
    // Set version and variant bits
    return uuid
}
```

**Strength:**
- Uses crypto/rand (cryptographically secure)
- 122 bits of entropy
- Collision probability: ~2.7 × 10^-18 for 100K UUIDs

**Verdict:** ✅ Strong

#### SHA256 Hashing
**Library:** `crypto/sha256`

**Strength:**
- 256-bit security
- Collision resistant
- Pre-image resistant

**Verdict:** ✅ Strong

### Cryptographic Gaps

#### No Signature Encryption

**Current:** Signatures stored as plaintext
```
75746b7573656e-550e8400-e29b-41d4-a716-446655440000
```

**Recommended:** Encrypt with AES-256
```go
func encryptSignature(sig string, key []byte) string {
    block, _ := aes.NewCipher(key)
    gcm, _ := cipher.NewGCM(block)
    nonce := make([]byte, gcm.NonceSize())
    io.ReadFull(rand.Reader, nonce)
    ciphertext := gcm.Seal(nonce, nonce, []byte(sig), nil)
    return base64.StdEncoding.EncodeToString(ciphertext)
}
```

#### No Database HMAC

**Current:** CSV with no integrity protection

**Recommended:** Add HMAC column
```csv
Name,Email,Signature,Hash,FilePath,HMAC
John,john@example.com,75746b...,abc123...,/path,hmac_value
```

```go
func computeHMAC(entry string, key []byte) string {
    mac := hmac.New(sha256.New, key)
    mac.Write([]byte(entry))
    return hex.EncodeToString(mac.Sum(nil))
}
```

## Compliance & Legal Considerations

### GDPR Compliance

**Personal Data Collected:**
- Names
- Email addresses
- File distribution records

**GDPR Requirements:**

1. **Lawful Basis:** Legitimate interest (leak detection)
2. **Purpose Limitation:** Only for leak detection
3. **Data Minimization:** ✅ Only essential fields
4. **Accuracy:** ✅ Direct from targets file
5. **Storage Limitation:** ⚠️ No automatic deletion
6. **Integrity & Confidentiality:** ❌ Unencrypted database
7. **Right to Access:** ✅ Easy to provide (CSV)
8. **Right to Erasure:** ⚠️ Manual deletion required
9. **Right to Rectification:** ✅ Edit CSV
10. **Data Breach Notification:** ⚠️ No automated detection

**Recommendations:**
- Add database encryption
- Implement automatic expiration
- Add audit logging
- Create data retention policy
- Notify recipients of watermarking

### Evidence Admissibility

**Legal Challenges:**
1. **Chain of Custody:** Database must be protected from tampering
2. **Evidence Integrity:** Requires cryptographic verification
3. **Attribution Certainty:** Single signature match is circumstantial
4. **Defense Arguments:**
   - "My file was stolen"
   - "Signature was planted"
   - "Database was modified"

**Strengthening Evidence:**
- Implement database HMAC
- Add creation timestamps
- Log all database access
- Use digital signatures on database
- Multiple signature method matches
- Combine with access logs, email headers

### Terms of Use

**Recommended Recipient Agreement:**
```
By receiving this document, you agree:
1. This document is uniquely watermarked to you
2. You will not share, forward, or publish this document
3. You understand that leaked copies can be traced to you
4. Violation may result in legal action
```

**Distribution Email Addendum:**
```
⚠️ CONFIDENTIAL - DO NOT FORWARD ⚠️
This document contains unique watermarking that identifies you as the recipient.
Unauthorized distribution will be detected and may result in termination and legal action.
```

## Security Recommendations

### Immediate (Priority 1)

1. **Enable TLS Verification**
   ```go
   d.TLSConfig = &tls.Config{
       InsecureSkipVerify: false,
       MinVersion: tls.VersionTLS12,
   }
   ```

2. **Harden File Permissions**
   ```go
   os.MkdirAll(dir, 0700)
   os.WriteFile(file, data, 0600)
   ```

3. **Secure CONFIG File**
   ```bash
   chmod 600 CONFIG
   ```

### Short-term (Priority 2)

4. **Encrypt Database**
   ```go
   // Encrypt db.csv with AES-256
   // Password-derive key with PBKDF2
   ```

5. **Add HMAC to Database**
   ```go
   // Add HMAC column for integrity verification
   ```

6. **Implement Access Logging**
   ```go
   // Log all operations to audit.log
   log.Printf("Distribution: project=%s target=%s timestamp=%s", ...)
   ```

7. **Signature Verification**
   ```go
   // After embedding, verify detection works
   if !detectSignature(file, sig) {
       log.Fatal("Signature embedding failed")
   }
   ```

### Medium-term (Priority 3)

8. **Encrypt Signatures**
   ```go
   // Encrypt signatures before embedding
   encSig := encryptSignature(sig, projectKey)
   ```

9. **Add Visual Watermarks**
   ```go
   // PDF: Add visible text with recipient name
   // Images: Add overlay watermark
   ```

10. **Implement Key Management**
    ```go
    // Store encryption keys in OS keychain
    // Support key rotation
    ```

11. **Database Backup**
    ```go
    // Auto-backup to secure location
    // Version control integration
    ```

### Long-term (Priority 4)

12. **Steganographic Embedding**
    ```go
    // Hide signatures in file structure, not just append
    // Use format-specific hiding techniques
    ```

13. **Blockchain Audit Trail**
    ```go
    // Record distribution events on blockchain
    // Immutable timestamp proof
    ```

14. **Advanced Detection**
    ```go
    // Machine learning for similar document detection
    // Fuzzy signature matching
    ```

## Security Testing

### Penetration Test Scenarios

1. **Signature Removal Test**
   - Use all available tools to remove signatures
   - Measure detection rate

2. **Database Compromise Test**
   - Gain unauthorized database access
   - Attempt signature forgery

3. **MITM Test**
   - Intercept SMTP email delivery
   - Capture credentials and files

4. **Format Fuzzing**
   - Convert files through various formats
   - Test signature survival rate

### Security Audit Checklist

```
[ ] Database encrypted at rest
[ ] Database includes HMAC for integrity
[ ] File permissions set to 0600/0700
[ ] TLS verification enabled
[ ] CONFIG file permissions set to 0600
[ ] Signatures encrypted before embedding
[ ] Access logging implemented
[ ] Signature verification after embedding
[ ] Key management system in place
[ ] Automated backup configured
[ ] Audit trail immutable
[ ] GDPR compliance documented
[ ] Legal agreements in place
[ ] Security testing completed
[ ] Incident response plan created
```

## Incident Response

### Leak Detection Response

```
1. Verify Leak
   - Confirm file is actually leaked
   - Obtain copy of leaked file

2. Run Validation
   - Execute wholeaked -validate
   - Document all detection methods that matched
   - Preserve validation output as evidence

3. Preserve Evidence
   - Copy leaked file to secure location
   - Create checksum (SHA256)
   - Document discovery timestamp and location

4. Investigate
   - Interview identified recipient
   - Check access logs
   - Review email headers
   - Look for forwarding evidence

5. Legal Action
   - Consult legal counsel
   - Prepare evidence package
   - Consider law enforcement involvement

6. Remediation
   - Revoke access for leaker
   - Re-distribute to remaining recipients
   - Update security controls

7. Post-Incident Review
   - Document lessons learned
   - Update procedures
   - Enhance detection methods
```

### Database Compromise Response

```
1. Detect Compromise
   - Verify HMAC mismatch (if implemented)
   - Check access logs
   - Review file modification times

2. Containment
   - Immediately backup current state
   - Restrict database access
   - Change all encryption keys

3. Assessment
   - Determine what data was accessed
   - Identify modifications made
   - Assess impact on active projects

4. Recovery
   - Restore from backup (if available)
   - Re-generate signatures for affected projects
   - Re-distribute files to recipients

5. Notification
   - Notify affected parties
   - GDPR breach notification (if applicable)
   - Update legal counsel
```

## Conclusion

wholeaked provides effective forensic leak detection against casual and moderately sophisticated adversaries, but has significant security gaps that can be exploited by determined attackers or insiders.

**Key Security Findings:**
- ✅ Strong: Multi-layer detection, cryptographic randomness
- ⚠️ Medium: Plaintext signatures, metadata-based detection
- ❌ Weak: Database security, insider threats

**Critical Recommendations:**
1. Encrypt database immediately
2. Enable TLS verification
3. Implement access controls and auditing
4. Add legal agreements to distribution

**Risk Assessment:**
- **For casual leaks:** High effectiveness
- **For aware leakers:** Medium effectiveness
- **For sophisticated attackers:** Low effectiveness
- **For insider threats:** Ineffective without database security

wholeaked should be viewed as one component of a comprehensive information security program, not a standalone solution. Combine with legal agreements, access controls, security awareness training, and monitoring for maximum effectiveness.
