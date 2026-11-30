# HashGuard

[![CI](https://github.com/RipLiquid/HashGuard/actions/workflows/ci.yml/badge.svg)](https://github.com/RipLiquid/HashGuard/actions/workflows/ci.yml)

HashGuard records SHA-256 hashes for a directory in a JSON baseline. Scan the same directory later to see which files are unchanged, modified, new, or deleted. It uses the Python standard library.

## How It Works

HashGuard creates a SHA-256 hash for every file in the monitored directory.

A cryptographic hash acts as a digital fingerprint. Even a small change to a file produces a different SHA-256 hash.

```text
             Initial Scan
                  |
                  v
          Calculate SHA-256
                  |
                  v
          Save baseline.json
                  |
                  v
             Future Scan
                  |
                  v
          Calculate SHA-256
                  |
                  v
         Compare to Baseline
                  |
        +---------+---------+
        |         |         |
        v         v         v
   MODIFIED      NEW     DELETED
        |
        v
       OK
   (if unchanged)
```

## Detection States

| Output | Meaning |
|---|---|
| `OK` | Same path and SHA-256 hash as the baseline |
| `MODIFIED` | Same path, different hash |
| `NEW` | Path exists only in the current scan |
| `DELETED` | Path exists only in the baseline |

## Example

From the repository root, run the checker and choose `1` to save a baseline for `test_files/`.

```bash
cd src
python integrity_checker.py
```

Edit `../test_files/sample.txt`, then run `python integrity_checker.py` again from `src/` and choose `2`.

```text
[MODIFIED] sample.txt
```

## Project Structure

- [src/integrity_checker.py](src/integrity_checker.py) is the CLI and scan logic.
- [test_files/](test_files/) is the sample directory to monitor.
- `baseline.json` is generated in the repository root when you create a baseline.
- [tests/](tests/) covers hashing and change detection.

## Requirements

Use Python **3.11 or newer**. HashGuard needs only the standard library. Run [integrity_checker.py](src/integrity_checker.py) from `src/` so its relative paths point to `test_files/` and `baseline.json` in the repository root.

## Usage

Clone the repository:

```bash
git clone https://github.com/RipLiquid/HashGuard.git
```

Navigate into the project:

```bash
cd HashGuard
```

Run HashGuard from the `src` directory:

```bash
cd src
python integrity_checker.py
```

The application displays:

```text
=== FILE INTEGRITY CHECKER ===
1. Create baseline
2. Check integrity
3. Exit
```

### Create a Baseline

Select:

```text
1
```

HashGuard scans the monitored directory and stores the SHA-256 hash of each file in `baseline.json`.

Example:

```text
Baseline created successfully.
Files recorded: 3
```

The generated `baseline.json` file represents the trusted state of the monitored files.

### Check File Integrity

Modify, create, or delete a file inside the monitored directory.

Run HashGuard again:

```bash
python integrity_checker.py
```

Select:

```text
2
```

HashGuard compares the current file hashes against the trusted baseline and reports any changes.

## Running Tests

HashGuard includes automated unit tests built with Python's `unittest` framework.

From the project root, run:

```bash
python -m unittest discover -s tests -v
```

Expected output:

```text
test_calculate_hash ... ok
test_integrity_detection ... ok
test_save_and_load_baseline ... ok
test_scan_directory ... ok

----------------------------------------------------------------------
Ran 4 tests

OK
```

The test suite verifies:

* SHA-256 hash generation
* Directory scanning
* Baseline saving and loading
* Modified file detection
* New file detection
* Deleted file detection
* Unchanged file detection

## Continuous Integration

HashGuard uses GitHub Actions for automated continuous integration.

The CI workflow runs automatically when:

* Code is pushed to `main`
* A pull request targets `main`

Tests are executed on:

* Python 3.11
* Python 3.12
* Python 3.13

This ensures changes are automatically validated across multiple Python versions before being integrated into the project.

## Security Concepts Demonstrated

HashGuard demonstrates several foundational cybersecurity concepts:

* File integrity monitoring
* Cryptographic hashing
* SHA-256
* Trusted baselines
* Change detection
* Security monitoring
* Automated security testing
* Continuous integration

File integrity monitoring can help identify unauthorized configuration changes, malware activity, file tampering, and unexpected modifications to critical system files.

## Technologies

* Python
* SHA-256
* `hashlib`
* JSON
* Python `os`
* Python `unittest`
* Git
* GitHub
* GitHub Actions

## Author

Daniyal Tauseef
