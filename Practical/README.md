# Practical Commands – John the Ripper

This document records the commands used during the **Password Security Auditing & Recovery Lab** on Windows 10 (64-bit). All tests were performed on self-created lab hashes and password-protected files with permission.

## 1. Official download and reference websites

- **Openwall – John the Ripper official website:** https://www.openwall.com/john/
- **Openwall – official download page:** https://www.openwall.com/john/
- **John the Ripper Jumbo source repository (GitHub):** https://github.com/openwall/john
- **John the Ripper Jumbo releases:** https://github.com/openwall/john/releases
- **John the Ripper documentation:** https://www.openwall.com/john/doc/

Use the official Openwall website or the Openwall GitHub repository. Avoid unofficial download mirrors.

## 2. Lab environment and paths

- John executable: `D:\\JtR\\run\\john.exe`
- Lab hash files: `D:\\Hashes`
- Wordlist: `%USERPROFILE%\\document\\JTR-Lab\\lab_words.txt`
- ZIP lab: `D:\\Hashes\\ZIP-Lab`
- PDF lab: `D:\\Hashes\\PDF-Lab`

Open Command Prompt and move to the lab directory:

```bat
cd /d D:\\Hashes
```

Check John help:

```bat
D:\\JtR\\run\\john.exe --help
```

## 3. Hash identification and wordlist attack

The following commands test the four hash formats generated for the lab password. Each format uses a separate pot file to keep results independent.

### MD5

```bat
D:\\JtR\\run\\john.exe --no-log --pot=MD5.pot --format=Raw-MD5 --wordlist="%USERPROFILE%\\document\\JTR-Lab\\lab_words.txt" md5_hash.txt
D:\\JtR\\run\\john.exe --show --format=Raw-MD5 --pot=MD5.pot md5_hash.txt
```

### SHA-1

```bat
D:\\JtR\\run\\john.exe --no-log --pot=sha1.pot --format=Raw-SHA1 --wordlist="%USERPROFILE%\\document\\JTR-Lab\\lab_words.txt" sha1_hash.txt
D:\\JtR\\run\\john.exe --show --format=Raw-SHA1 --pot=sha1.pot sha1_hash.txt
```

### SHA-256

```bat
D:\\JtR\\run\\john.exe --no-log --pot=sha256.pot --format=Raw-SHA256 --wordlist="%USERPROFILE%\\document\\JTR-Lab\\lab_words.txt" sha256_hash.txt
D:\\JtR\\run\\john.exe --show --format=Raw-SHA256 --pot=sha256.pot sha256_hash.txt
```

### SHA-512

```bat
D:\\JtR\\run\\john.exe --no-log --pot=sha512.pot --format=Raw-SHA512 --wordlist="%USERPROFILE%\\document\\JTR-Lab\\lab_words.txt" sha512_hash.txt
D:\\JtR\\run\\john.exe --show --format=Raw-SHA512 --pot=sha512.pot sha512_hash.txt
```

## 4. Additional password-testing modes

### Wordlist with rules

```bat
D:\\JtR\\run\\john.exe --no-log --pot=rules.pot --format=Raw-MD5 --wordlist="%USERPROFILE%\\document\\JTR-Lab\\lab_words.txt" --rules md5_hash.txt
```

Rules generate candidate variations from words in the wordlist. The target password was already present in the lab wordlist, so this run does not independently prove that a rule-generated variation was responsible for recovery.

### Incremental mode (bounded test)

```bat
D:\\JtR\\run\\john.exe --no-log --pot=incremental.pot --format=Raw-MD5 --incremental=ASCII --max-length=4 md5_hash.txt
```

This was deliberately limited to a maximum candidate length of four characters. The lab password was longer, so the run ended without a recovery. This is a bounded demonstration, not a full incremental search.

### Mask mode (attempted test)

```bat
D:\\JtR\\run\\john.exe --no-log --pot=mask.pot --format=Raw-MD5 --mask="?u?l?l?l?l?s?d?d?d" md5_hash.txt
```

The mask run was stopped before completion. It is documented as an attempted test only; no successful recovery is claimed for this run.

## 5. ZIP file practical

Move to the ZIP lab directory:

```bat
cd /d D:\\Hashes\\ZIP-Lab
```

Extract the ZIP hash using the included `zip2john.exe` utility:

```bat
D:\\JtR\\run\\zip2john.exe test.zip > zip_hash.txt
```

Run John against the extracted hash:

```bat
D:\\JtR\\run\\john.exe --no-log --pot=zip.pot --wordlist="%USERPROFILE%\\document\\JTR-Lab\\lab_words.txt" zip_hash.txt
D:\\JtR\\run\\john.exe --show --pot=zip.pot zip_hash.txt
```

The extracted hash identified a PKZIP-encrypted entry. Do not assume AES encryption unless the archive's encryption method has been independently verified.

## 6. PDF file practical

Move to the PDF lab directory:

```bat
cd /d D:\\Hashes\\PDF-Lab
```

Extract the PDF hash with the included Python utility:

```bat
python "D:\\JtR\\run\\pdf2john.py" document_protected.pdf > pdf_hash.txt
```

If the required PDF library is missing, the lab setup used:

```bat
python -m pip install --user pyhanko==0.20.1
```

Run John and display the result:

```bat
D:\\JtR\\run\\john.exe --no-log --pot=pdf.pot --wordlist="%USERPROFILE%\\document\\JTR-Lab\\lab_words.txt" pdf_hash.txt
D:\\JtR\\run\\john.exe --show --pot=pdf.pot pdf_hash.txt
```

## 7. Important notes

- Hash formats such as MD5, SHA-1, SHA-256 and SHA-512 describe how a hash is represented or calculated; wordlist, rules, incremental and mask are password-candidate testing modes.
- `--show` displays recovered passwords recorded in the selected pot file.
- Separate pot files were used to keep the practical results organized.
- The incremental test was length-limited and the mask test was interrupted; neither is reported as a successful recovery.
- RAR practical was intentionally excluded from this project.
- These procedures are for authorized password-security auditing and educational lab files only. Do not test hashes or files without the owner's permission.
