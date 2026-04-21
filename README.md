<div align="center">

```
██████╗ ███████╗███████╗       ██╗   ██╗ ██████╗███████╗
██╔══██╗██╔════╝██╔════╝       ██║   ██║██╔════╝██╔════╝
██████╔╝█████╗  ███████╗ █████╗██║   ██║██║     ███████╗
██╔═══╝ ██╔══╝  ╚════██║ ╚════╝╚██╗ ██╔╝██║     ╚════██║
██║     ███████╗███████║        ╚████╔╝ ╚██████╗███████║
╚═╝     ╚══════╝╚══════╝         ╚═══╝   ╚═════╝╚══════╝
```

### A Content-Addressable Version Control System — Built from First Principles in C

<br>

![Language](https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c)
![Platform](https://img.shields.io/badge/Platform-Linux-informational?style=for-the-badge&logo=linux)
![Crypto](https://img.shields.io/badge/Hashing-SHA--256-orange?style=for-the-badge&logo=openssl)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

<br>

> *"Understand Git from the inside out — not by reading docs, but by writing the internals yourself."*

<br>

**Author:** Chidvilas Adi &nbsp;|&nbsp; **SRN:** PES1UG25AM802  
**Course:** Operating Systems — Unit 4 &nbsp;|&nbsp; **PES University (2025–2026)**

</div>

---

## 📖 What Is This?

Most developers use Git every day without knowing what happens beneath `git add` or `git commit`. **PES-VCS** tears away that abstraction layer entirely.

This is a ground-up implementation of a Git-like version control *core* written in pure C — no shortcuts, no libraries, no magic. Every mechanism — from how a file gets hashed and stored, to how a commit gets chained to its parent, to how the staging index tracks changes — is built explicitly using raw filesystem operations and POSIX APIs.

The result is a system that **does less than Git, but explains more than any Git tutorial ever could.**

---

## ✨ Feature Highlights

| Capability | Mechanism |
|---|---|
| 🗄️ **Object Storage** | SHA-256 content-addressed blobs with atomic writes |
| 🌲 **Tree Snapshots** | Deterministic directory encoding via sorted entries |
| 📋 **Staging Index** | Metadata-aware change detection (mtime + size) |
| 🔗 **Commit Graph** | Hash-linked DAG with author, timestamp, parent chain |
| 🔖 **Reference System** | HEAD → refs/heads/main pointer management |
| 🧹 **Garbage Collection** | Mark-and-sweep reachability traversal |

---

## 🏗️ Architecture

The system is built as a clean pipeline. Data flows in one direction — from your working directory into immutable, hash-addressed storage:

```
┌─────────────────────────────────────────────────────────┐
│                   Working Directory                      │
│              (Your files, actively edited)               │
└───────────────────────┬─────────────────────────────────┘
                        │  pes add
                        ▼
┌─────────────────────────────────────────────────────────┐
│                   Index  (Staging Area)                  │
│         mode | hash | mtime | size | path               │
└───────────────────────┬─────────────────────────────────┘
                        │  pes commit
                        ▼
┌─────────────────────────────────────────────────────────┐
│                   Tree Object                            │
│         Deterministic snapshot of staged state          │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                   Commit Object                          │
│         tree | parent | author | timestamp | message    │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│              HEAD → refs/heads/main                      │
│         (Symbolic reference to latest commit)           │
└─────────────────────────────────────────────────────────┘
```

Each layer is **independently verifiable**, **immutable once written**, and **fully inspectable** inside `.pes/`.

---

## 📁 Repository Layout

```
.pes/
├── HEAD                        ← Points to current branch ref
├── index                       ← Binary staging area
├── objects/
│   ├── 3f/                     ← First 2 hex chars of hash (sharding)
│   │   └── a9c81d...           ← Remaining 38 chars = full object
│   └── ...
└── refs/
    └── heads/
        └── main                ← Stores hash of latest commit
```

> **Why shard by prefix?** Most filesystems degrade severely with thousands of files in one directory. Splitting by the first two hex characters caps each subdirectory at ~1/256th of all objects — exactly how Git does it.

---

## 🔬 Internal Design — Phase by Phase

### Phase 1 — Object Storage

Every piece of data in PES-VCS — files, directory snapshots, commits — is stored as an **object**: a self-describing, content-addressed blob.

**Object format:**
```
<type> <size>\0<raw-data>
```

Before writing, the system prepends this header to the content, hashes the entire thing with SHA-256, and uses the hash as the filename. The core invariant this gives us:

- **Identical content → identical hash → stored exactly once** (automatic deduplication)
- **Any corruption → hash mismatch on read** (built-in integrity checking)
- **Objects never change** — they're written once and never touched again

**Write pipeline (atomic):**
```
serialize → hash → check if exists → write to temp → fsync → rename into place
```

The temp-then-rename pattern ensures no partial writes are ever visible to other processes — even if the system crashes mid-write.

<br>

#### 📸 Screenshots — Phase 1

> **[1A]** `./test_objects` — all object storage unit tests passing: blob storage, deduplication, and integrity check all pass, confirming the SHA-256 write pipeline works correctly.

![Phase 1 - Object Tests Passing](ss_phase1_tests.png)

> **[1B]** `./test_tree` — Phase 2 tree tests also triggered here, showing the full test sequence including the `make` build chain and all Phase 1 tests confirmed before tree testing begins.

![Phase 1 - Build and Test Chain](ss_phase2_tests.png)

---

### Phase 2 — Tree Objects

A **tree** is a snapshot of a directory at a specific moment. It encodes all filenames, their modes, and the hash of each file's content.

**Entry encoding:**
```
<mode> <name>\0<binary-sha256>
```

**The critical design choice:** entries are sorted lexicographically by name before serialization. This means the same directory contents always produce the same tree hash, regardless of the order files were added. This is what makes tree hashing **deterministic**.

Trees can reference other trees (subdirectories), forming a recursive structure that captures an entire filesystem hierarchy in a single root hash.

<br>

#### 📸 Screenshots — Phase 2

> **[2A]** `./test_tree` — tree serialization, parse roundtrip, and deterministic hashing all pass. Output confirms serialized tree size (139 bytes) and that identical input always produces identical output.

![Phase 2 - Tree Tests Passing](ss_phase2_tests.png)

> **[2B]** The `pes.c` CLI source is visible in context, showing how the command dispatcher wires `init`, `add`, `status`, `commit`, and `log` to their respective internal functions — demonstrating the full system is integrated at this stage.

![Phase 2 - CLI Integration](ss_phase3_status_staged.png)

---

### Phase 3 — Index (Staging Area)

The index is the **bridge between your working directory and the object store**. It remembers which version of each file you've staged.

**Index entry format:**
```
<mode>  <sha256-hash>  <mtime>  <size>  <filepath>
```

The `mtime` (modification time) and `size` fields are the secret to fast status checking. Instead of re-hashing every file on every `pes status` call, the system first compares these cheap filesystem metadata values. Only if they differ does it re-hash — a technique borrowed directly from Git's index design.

**What the index enables:**
- Stage changes incrementally (file by file)
- Detect unstaged modifications instantly
- Build tree objects from a known, consistent state

<br>

#### 📸 Screenshots — Phase 3

> **[3A]** `./pes status` after staging `file1.txt` and `file2.txt` — the index correctly reflects both files as staged. The CLI output matches exactly what you'd expect from a well-formed staging layer.

![Phase 3 - Status Staged Files](ss_phase3_status_staged.png)

> **[3B]** `./pes status` after modifying a previously staged file — the system detects the mtime/size mismatch without re-hashing and correctly separates output into **Staged changes**, **Unstaged changes**, and **Untracked files** — three distinct categories, just like Git.

![Phase 3 - Status Full Output](ss_phase3_status_unstaged.png)

> **[3C]** Full untracked file listing — demonstrates that the index accurately knows which files exist on disk but have never been staged, even in a directory with many source files.

![Phase 3 - Status Untracked Files](ss_phase3_status_full.png)

---

### Phase 4 — Commits

A **commit** freezes a moment in time. It points to a tree (the state of all files), its parent commit (forming the chain), and metadata about who made the change and when.

**Commit object format:**
```
tree      <tree-hash>
parent    <parent-commit-hash>
author    <name> <unix-timestamp>
committer <name> <unix-timestamp>

<commit message>
```

Commits form a **Directed Acyclic Graph (DAG)**: each commit knows its parent, but parents don't know their children. Traversal is always backward in time.

**Commit sequence:**
```
1. Build tree object from current index
2. Read HEAD to find parent commit hash
3. Serialize commit object with all fields
4. Hash and store the commit object
5. Update HEAD (or branch ref) to new hash
```

<br>

#### 📸 Screenshots — Phase 4

> **[4A]** `./pes log` — first commit recorded. Output shows the full 64-char SHA-256 hash, author (`CHIDVILAS ADI <PES1UG25AM802>`), Unix timestamp, and commit message. The object store, tree, and commit chain are all functioning correctly end-to-end.

![Phase 4 - First Commit Log](ss_phase4_log_first.png)

> **[4B]** `./pes log` — two commits chained. The second commit (`second`) appears at the top (newest-first), and its parent is the first commit (`first`). Each has a unique full hash, confirming the DAG structure is intact and parent pointers are correctly embedded.

![Phase 4 - Commit Chain Log](ss_phase4_log_chain.png)

---

### Phase 5 — Branching & Checkout *(Conceptual)*

Branching in PES-VCS is almost free: a branch is just a file containing a commit hash. Creating a branch costs one file write.

**Checkout algorithm:**
```
1. Resolve branch name → commit hash (via refs/heads/<name>)
2. Load commit → extract tree hash
3. Recursively reconstruct files from blob objects
4. Delete files in working directory not present in target tree
5. Rebuild index to match new tree
6. Update HEAD to point to new branch
```

**Dirty working directory check** — before any checkout, the system compares each tracked file's current `st_mtime` and `st_size` against the index. Any mismatch means unsaved changes exist, and the checkout is aborted to protect your work.

**Detached HEAD** occurs when HEAD points directly to a commit hash rather than a branch reference. Commits made in this state are reachable only via that hash until a new branch is created to capture them:
```bash
./pes branch <new-name>   # capture current position
./pes checkout <new-name> # reattach to a branch
```

---

### Phase 6 — Garbage Collection

As branches are deleted and history is rewritten, **unreachable objects** accumulate — blobs, trees, and commits that no reference chain leads to. GC reclaims this space.

**Mark phase:**
```
Start from every branch head in refs/heads/
  → follow each commit → its tree → all referenced blobs
  → follow parent commit chain recursively
  → add every visited hash to the "reachable" set
```

**Sweep phase:**
```
Walk every object in .pes/objects/
  → if hash NOT in reachable set → delete file
```

**Complexity:** `O(N)` where N = total objects (each visited at most once during mark).

**Race condition risk:** If a commit is in-flight while GC runs, newly written objects may not yet be reachable from any reference but are legitimately in use. Mitigations:

| Strategy | Mechanism |
|---|---|
| Grace period | Delay deletion of objects newer than N seconds |
| Write-order | Ensure objects are written before the commit referencing them |
| Lock file | Mutual exclusion between GC and active commit operations |

---

## 🚀 Getting Started

### Prerequisites

```bash
# Arch Linux
sudo pacman -S gcc make openssl

# Ubuntu / Debian
sudo apt install gcc make libssl-dev
```

### Build

```bash
git clone <repo-url>
cd pes-vcs
make
```

```bash
make clean   # remove build artifacts
```

### Environment

```bash
export PES_AUTHOR="Your Name <your@email.com>"
```

---

## 💻 Usage

```bash
# Initialize a new repository
./pes init

# Stage files
./pes add <file>
./pes add .            # stage all

# Check staging status
./pes status

# Create a commit
./pes commit -m "your message"

# View commit history
./pes log
```

### Full Example Workflow

```bash
./pes init

echo "version 1" > readme.txt
./pes add readme.txt
./pes commit -m "initial commit"

echo "version 2" >> readme.txt
./pes add readme.txt
./pes commit -m "update readme"

./pes log
# → shows both commits with hashes, authors, timestamps
```

---

## ⚡ Performance Properties

| Property | Mechanism | Complexity |
|---|---|---|
| Object lookup | Hash-addressed path | O(1) |
| Duplicate detection | Content identity via hash | O(1) per object |
| Change detection | mtime + size metadata check | O(1) per file |
| Write safety | Atomic temp → rename | Crash-proof |
| Integrity verification | SHA-256 on every read | O(size) |
| GC traversal | Mark-and-sweep from refs | O(N objects) |

---

## 🧠 OS Concepts Demonstrated

This project is a direct application of core operating systems concepts:

- **Content-Addressable Storage** — objects identified by their own hash, not location
- **Atomic File Operations** — `write → fsync → rename` prevents torn writes
- **Inode Metadata** — `st_mtime`, `st_size` used for fast dirty-checking without hashing
- **Directory Sharding** — prefix-based subdirectories prevent inode table overflow
- **DAG Traversal** — commit history as a directed acyclic graph
- **Persistent Immutable Data** — once written, objects are never mutated
- **Reference Indirection** — HEAD → branch → commit enables cheap branching
- **Mark-and-Sweep GC** — classic reachability-based garbage collection

---

## 🔭 Key Takeaways

> Version control, at its core, is just four ideas executed with discipline:

```
1. IDENTITY    →  Content defines identity  (hash = address)
2. IMMUTABILITY → Stored data never changes  (append-only object store)
3. SNAPSHOTS   →  Commits capture full state (tree = directory hash)
4. HISTORY     →  Graph links snapshots      (parent pointer chain)
```

Everything else — branches, merges, remotes — is built on top of these four primitives. PES-VCS implements all four cleanly, making the internal structure of Git-like systems visible and verifiable.

---

<div align="center">

**PES-VCS** — Written for PES University, Operating Systems Unit 4

*If you understand this codebase, you understand Git.*

</div>