# Password Security Auditing & Recovery Lab(By Using John The Ripper Tool)

An educational, hands-on project demonstrating password-hash auditing and recovery with **John the Ripper** in a controlled Windows lab. All tests use files and hashes created for this project or otherwise explicitly authorized for testing.

## Project Overview

The lab explores how password hashes can be audited, how candidate passwords are generated, and why long, unique passwords matter. It includes raw hash formats and password-protected ZIP/PDF file demonstrations.

## Team Members

| Name | Registration / Roll Number |
|---|---|
| Qasim Ali | SU92-BSCBM-F25-140 |
| M. Usman | SU92-BSCBM-F25-089 |
| M. Ahmad | SU92-BSCBM-F25-125 |
| M. Khizir | SU92-BSCBM-F25-137 |
| M. Khubaib | SU92-BSCBM-F25-149 |

## Lab Environment

- **Operating system:** Windows 10, 64-bit
- **Main tool:** John the Ripper 1.9.0 Jumbo
- **Supporting utilities:** `zip2john`, `pdf2john.py`, Python / pyHanko
- **Repository:** [John-the-Ripper-Password-Cracking](https://github.com/qa142714-arch/John-the-Ripper-Password-Cracking)

## Objectives

- Understand password hashing and the difference between hashing algorithms and cracking modes.
- Generate sample hashes and audit them using John the Ripper.
- Compare wordlist, rules, incremental, and mask-based candidate-generation approaches.
- Extract hashes from authorized ZIP and PDF test files.
- Document findings and promote stronger password practices.

## Hash Formats Tested

The sample password used in the raw-hash demonstrations was `Qasim@123`. The following formats were tested with separate John pot files:

| Hash algorithm | John format | Lab result |
|---|---|---|
| MD5 | `Raw-MD5` | Recovered |
| SHA-1 | `Raw-SHA1` | Recovered |
| SHA-256 | `Raw-SHA256` | Recovered |
| SHA-512 | `Raw-SHA512` | Recovered |

**Note:** MD5, SHA-1, SHA-256 and SHA-512 are hash algorithms/formats. Wordlist, rules, incremental and mask are candidate-generation or attack modes.

## Attack Modes and Observations

- **Wordlist attack:** Recovered the sample password because it was present in the lab wordlist.
- **Wordlist with rules:** The rules-based command was run. Since the known password was already in the wordlist, this run does not by itself demonstrate recovery through a transformed rule candidate.
- **Incremental test:** A deliberately bounded test with `--max-length=4` did not recover the 9-character sample password. This was an expected limitation of the test, not evidence that a full incremental search is ineffective.
- **Mask test:** The initial mask run was stopped before completion; no successful recovery is claimed for that run.

## ZIP and PDF Demonstrations

- **ZIP:** Extracted a hash from the lab ZIP file with `zip2john` and ran John against the extracted hash. The ZIP practical was reported completed in the lab. Confirm the final `--show` output and include its screenshot in `Screenshots/` as evidence.
- **PDF:** Extracted the PDF hash using `pdf2john.py` (with the required pyHanko dependency) and successfully recovered the test PDF password, as confirmed during the practical.

The exact encryption type of the ZIP should be identified from the `zip2john` output; do not assume AES unless the output confirms it.

## Example Commands (Windows CMD)

Run John from its installation folder or use the full path to `john.exe`. Adjust file paths to match your local lab.

```bat
john.exe --format=Raw-MD5 --wordlist=lab_words.txt md5_hash.txt
john.exe --show --format=Raw-MD5 md5_hash.txt
```

Extract hashes from authorized test files:

```bat
zip2john.exe test.zip > zip_hash.txt
python pdf2john.py document_protected.pdf > pdf_hash.txt
```

Then audit the extracted hashes with John and verify results using `--show`. Use separate pot files for separate experiments when you need isolated results.

## Repository Structure

- `Documentation/` – project report and supporting documentation.
- `Practical/` – practical materials and command references.
- `Screenshots/` – evidence screenshots from the lab.
- `Video/` – practical demonstration recording.

## Key Findings

- Fast general-purpose hashes such as MD5 and SHA-1 are unsuitable for storing user passwords.
- Passwords present in a wordlist can be recovered quickly; a larger search space can require substantially more time.
- Attack results depend on the candidate-generation strategy, search limits, hash format, and available computing resources.
- Strong, unique passwords and purpose-built password-hashing schemes such as Argon2id, scrypt, bcrypt, or PBKDF2 help reduce offline guessing risk when configured appropriately.

## Ethical Use

This project is strictly for education and authorized password security testing. Only test hashes and files that you own or have explicit permission to audit. Do not use recovered credentials to access another person's accounts or data.

## Contributors

The project was completed as a group practical by the five members listed above.
