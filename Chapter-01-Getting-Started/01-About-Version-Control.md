# Chapter 1 — Getting Started

## 1.1 About Version Control

### What is Version Control?

Version control is a system that tracks and records changes made to a file or a collection of files over time. It allows users to retrieve specific previous versions of their files whenever necessary.

### What is the Purpose of a Version Control System (VCS)?

A Version Control System allows users to:

- Restore individual files to a previous state.

- Restore an entire project to a previous state.

- Compare changes made to files over time.

- Identify who last modified a file.

- Identify modifications that may be causing a problem.

- Determine who introduced an issue and when it occurred.

### Key Takeaway

Version control maintains a history of file modifications, allowing users to track changes, recover previous versions, and investigate problems within a project.

## Local Version Control Systems (LVCS)

### What is a Local Version Control System?

A Local Version Control System is a system that records and manages different versions of files using a local database or revision archive stored on a computer.

The version history is maintained locally rather than on a centralized remote server.

### Why Was Local Version Control Introduced?

Before version control systems, users often managed different file versions by manually copying files into separate directories.

This approach introduced several problems:

- Accidental deletion of files.
- Overwriting previous versions.
- Difficulty tracking modifications.
- Confusion between different file versions.
- Difficulty recovering previous versions.

Local version control was introduced to manage file revisions systematically.

## Revision Control System (RCS)

### What is RCS?

RCS stands for Revision Control System.

It is an early version control tool that manages and records changes to individual files.

RCS maintains revision history in an archive stored on the computer's local disk.

### What is a Patch?

A patch represents changes that can be applied to transform one version of a file into another.

A delta represents the differences between two versions of a file.

RCS uses revision differences to reconstruct previous versions of a file.

### How Does RCS Work?

1. The user creates a file.
2. The user modifies the file.
3. The modified file is checked into RCS.
4. RCS identifies the differences between revisions.
5. RCS updates the local revision archive.
6. Previous versions can be reconstructed when required.

### RCS Workflow

```text
Create a file
      ↓
Modify the file
      ↓
Check the file into RCS
      ↓
Identify revision differences
      ↓
Update the revision archive
      ↓
Store revision history on the local disk
      ↓
Recover previous versions when required
```

### Practical Example

Version 1:

```python
# Original value
age = 20
```

Version 2:

```python
# Modified value
age = 21
```

The difference between these two versions can be represented as:

```diff
- age = 20
+ age = 21
```

The minus symbol represents the removed line. The plus symbol represents the added line.

### How RCS Stores Revision History

In a simple linear revision history, RCS stores the latest revision in full and uses reverse deltas to reconstruct earlier revisions.

```text
Local Computer Disk
│
├── Working File
│
└── RCS Revision Archive
    │
    ├── Version 3 (Latest full revision)
    │
    ├── Reverse Delta (Version 3 → Version 2)
    │
    └── Reverse Delta (Version 2 → Version 1)
```

### How Previous Versions Are Recovered

```text
Version 3
    ↓
Apply reverse delta
    ↓
Version 2
    ↓
Apply reverse delta
    ↓
Version 1
```

### Responsibilities of Each Component

| Component | Responsibility |
|---|---|
| RCS | Manages and records file revisions |
| Delta | Represents differences between revisions |
| Patch | Describes changes used to transform revisions |
| Revision Archive | Maintains revision history |
| Local Disk | Stores files and revision archives |

### Advantages of Local Version Control

- Maintains a structured revision history.
- Allows recovery of previous file versions.
- Reduces unnecessary file duplication.
- Does not require an internet connection.
- Simplifies tracking file modifications.

### Limitations of Local Version Control

- Limited collaboration between developers.
- Revision history is maintained locally.
- Disk failure can destroy revision history if no backup exists.
- Sharing and synchronizing changes can be difficult.

### Important Note

Simply modifying and saving a file does not automatically create a new RCS revision. The modified file must normally be checked into RCS.

### Key Takeaway

RCS is the system that manages revisions.

Patches describe changes between file versions.

The revision archive maintains the history.

The local disk stores the information.

### Local Version Control System — Architecture

<img width="1008" height="861" alt="image" src="https://github.com/user-attachments/assets/79ecbd26-49ec-4321-95a4-c4fcba7f24be" />




