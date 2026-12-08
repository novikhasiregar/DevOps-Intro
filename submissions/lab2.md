# Lab 2 Submission — Version Control Deep Dive

## 1. Git Object Model Exploration
- Inspected `commit`, `tree`, and `blob` objects using `git cat-file -t` and `git cat-file -p`.
- Verified how Git links commits to directory trees and file blobs via cryptographic hashes.

## 2. Reset Modes & Reflog Recovery
- Tested `--soft` (preserves staged changes) vs `--hard` (discards working directory and index changes).
- Recovered an intentionally dropped commit via `git reflog` and `git reset --hard <hash>`.

## 3. Interactive Rebase & Bisect
- Squashed multiple experimental commits into a single signed commit using `git rebase -i`.
- Practiced binary search commit isolation using `git bisect start/good/bad/reset`.

## 4. Signed Tag Verification
- Created and verified SSH-signed tag `v0.2.0-lab2` via `git tag -s` and `git tag -v`.
