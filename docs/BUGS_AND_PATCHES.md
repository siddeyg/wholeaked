# Bug Report and Patches for wholeaked

This document details all bugs found in the wholeaked project, their severity, and patches to fix them.

## Critical Security Vulnerabilities

### 1. TLS Certificate Validation Disabled (CRITICAL)

**Location:** `main.go:829`

**Severity:** CRITICAL - Security Vulnerability

**Description:**
The SMTP email function disables TLS certificate verification, making connections vulnerable to Man-in-the-Middle (MITM) attacks. An attacker could intercept sensitive documents being sent via email.

**Vulnerable Code:**
```go
d.TLSConfig = &tls.Config{InsecureSkipVerify: true}
```

**Impact:**
- Allows MITM attacks on SMTP connections
- Compromises confidentiality of leaked document tracking system
- Violates security best practices

**Patch:** See `patches/001-fix-tls-validation.patch`

**Fixed Code:**
```go
d.TLSConfig = &tls.Config{InsecureSkipVerify: false}
```

---

### 2. Unsafe Array Indexing Without Bounds Checking (HIGH)

**Locations:**
- `main.go:134, 140, 146` (sendWithSendgrid/SES/SMTP loops)
- `main.go:192-194` (detectLeak function)
- `main.go:551-552` (createLocalFiles function)
- `main.go:663` (sendWithSendgrid API key parsing)
- `main.go:852-853` (parseConfigFile function)

**Severity:** HIGH - Can cause runtime panics

**Description:**
Multiple locations perform `strings.Split()` operations and immediately index the result without checking array bounds. This can cause panic if the CSV/config format is invalid.

**Vulnerable Code:**
```go
strings.Split(line, ",")[0]  // No check if array has elements
strings.Split(line, ",")[4]  // Assumes 5+ elements exist
```

**Impact:**
- Application crashes on malformed input
- No graceful error handling
- Denial of service vector

**Patch:** See `patches/002-fix-unsafe-indexing.patch`

**Fixed Code:**
```go
parts := strings.Split(line, ",")
if len(parts) < 5 {
    color.Red("Invalid database format: " + line)
    continue
}
name := parts[0]
email := parts[1]
signature := parts[2]
// etc...
```

---

### 3. Incorrect Return Value in exifRead Function (MEDIUM)

**Location:** `main.go:409`

**Severity:** MEDIUM - Logic Error

**Description:**
The `exifRead()` function returns `os.DevNull` (the string "/dev/null") when metadata field is not found, instead of an empty string. This makes detection logic potentially incorrect.

**Vulnerable Code:**
```go
return os.DevNull  // Returns "/dev/null" string
```

**Impact:**
- Could cause false positives in leak detection
- Inconsistent behavior with expected return values
- Logic errors in metadata comparison

**Patch:** See `patches/003-fix-exifread-return.patch`

**Fixed Code:**
```go
return ""  // Return empty string when field not found
```

---

## Code Quality Issues

### 4. Wrong Error Message (MEDIUM)

**Location:** `main.go:100`

**Severity:** MEDIUM - User Experience

**Description:**
Error message says "Targets file does not exist" but the code is actually checking if `baseFile` exists.

**Vulnerable Code:**
```go
if _, err := os.Stat(baseFile); os.IsNotExist(err) {
    color.Red("Targets file does not exist.")  // Wrong message!
    os.Exit(1)
}
```

**Patch:** See `patches/004-fix-error-message.patch`

**Fixed Code:**
```go
if _, err := os.Stat(baseFile); os.IsNotExist(err) {
    color.Red("Base file does not exist.")
    os.Exit(1)
}
```

---

### 5. Ignored Error Returns (MEDIUM)

**Locations:**
- `main.go:36` - `os.Getwd()` error ignored
- `main.go:311` - `ioutil.WriteFile()` error ignored
- `main.go:561` - `CopyTargetFile()` error ignored

**Severity:** MEDIUM - Error Handling

**Description:**
Several error returns are explicitly ignored using `_`, which could lead to silent failures.

**Vulnerable Code:**
```go
var currentDir, _ = os.Getwd()  // Line 36
_ = ioutil.WriteFile(coreFile, []byte(newCreator), 0644)  // Line 311
_ = CopyTargetFile(baseFile, fileLocation)  // Line 561
```

**Impact:**
- Silent failures
- Difficult to debug issues
- Corrupted files may not be detected

**Patch:** See `patches/005-handle-ignored-errors.patch`

---

### 6. Database Write Inside Loop (LOW)

**Location:** `main.go:567`

**Severity:** LOW - Performance/Logic Issue

**Description:**
The database file is written inside the loop on every iteration, causing unnecessary I/O operations. It should be written once after the loop completes.

**Vulnerable Code:**
```go
for _, target := range targets {
    // ... process target ...
    updatedDB += target + "," + fileHash + "," + fileLocation + "\n"

    // Writing inside loop - WRONG!
    err = ioutil.WriteFile(filepath.Join(projectDir, "db.csv"), []byte(updatedDB), 0644)
}
```

**Impact:**
- Inefficient file I/O
- Potential race conditions
- Incomplete database if error occurs mid-loop

**Patch:** See `patches/006-fix-db-write-location.patch`

**Fixed Code:**
```go
for _, target := range targets {
    // ... process target ...
    updatedDB += target + "," + fileHash + "," + fileLocation + "\n"
}

// Write once after loop
err = ioutil.WriteFile(filepath.Join(projectDir, "db.csv"), []byte(updatedDB), 0644)
if err != nil {
    color.Red("Can't write to the database")
    fmt.Println(err)
    os.Exit(1)
}
```

---

### 7. Deprecated ioutil Package Usage (LOW)

**Locations:** Lines 13, 172, 311, 378, 668, 702, 745, 807

**Severity:** LOW - Maintenance

**Description:**
The code uses `ioutil.ReadFile` and `ioutil.WriteFile` which were deprecated in Go 1.16. Should use `os.ReadFile` and `os.WriteFile` instead.

**Deprecated Code:**
```go
import "io/ioutil"

content, err := ioutil.ReadFile(file)
err = ioutil.WriteFile(file, data, 0644)
```

**Patch:** See `patches/007-update-deprecated-ioutil.patch`

**Fixed Code:**
```go
// Remove from imports: "io/ioutil"

content, err := os.ReadFile(file)
err = os.WriteFile(file, data, 0644)
```

---

## Patch Application Instructions

All patches are located in the `patches/` directory and can be applied using:

```bash
# Apply individual patch
git apply patches/001-fix-tls-validation.patch

# Apply all patches
for patch in patches/*.patch; do
    git apply "$patch"
done
```

Alternatively, the patches can be manually applied by making the changes described in each section above.

---

## Summary Statistics

| Severity | Count |
|----------|-------|
| CRITICAL | 1     |
| HIGH     | 1     |
| MEDIUM   | 3     |
| LOW      | 2     |
| **TOTAL**| **7** |

## Recommendations

1. **Immediate Action Required:**
   - Fix TLS certificate validation (Bug #1)
   - Add bounds checking to all array accesses (Bug #2)

2. **High Priority:**
   - Fix incorrect return value in exifRead (Bug #3)
   - Add proper error handling for all ignored errors (Bug #5)

3. **Medium Priority:**
   - Correct error messages (Bug #4)
   - Move database write outside loop (Bug #6)

4. **Low Priority:**
   - Update to modern Go stdlib APIs (Bug #7)

5. **Long Term:**
   - Add comprehensive unit tests
   - Implement proper error handling patterns (return errors instead of os.Exit)
   - Refactor into multiple packages
   - Add input validation
   - Implement structured logging

---

**Report Generated:** 2025-11-17
**Project:** wholeaked
**Analyzed Version:** HEAD (commit ad23152)
