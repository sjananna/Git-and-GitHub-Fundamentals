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



## Centralized Version Control Systems (CVCS)

### What is a Centralized Version Control System?

A Centralized Version Control System is a version control system that maintains versioned files and their revision history on a single central server.

Multiple developers can connect to this server to access, modify, and submit changes to project files.

### Why Was CVCS Developed?

Local Version Control Systems maintain revision history on individual computers.

This makes collaboration between developers working on different computers difficult.

CVCS was developed to solve this collaboration problem by introducing a shared central server.

### Examples of Centralized Version Control Systems

- CVS (Concurrent Versions System)
- SVN (Subversion)
- Perforce

### Architecture of CVCS

```text
           Central Server
        ┌───────────────────┐
        │ Version Database  │
        │                   │
        │ Version 3         │
        │ Version 2         │
        │ Version 1         │
        └─────────┬─────────┘
                  │
        ┌─────────┼─────────┐
        ↕         ↕         ↕
   Developer A  Developer B  Developer C
   Computer A   Computer B   Computer C
```

The central server maintains the project's revision history.

Developers access and submit changes through their individual computers.

### What is a Server?

A server is a computer or software system that provides resources or services to other computers.

In CVCS, the central server provides access to versioned files and their revision history.

### What is a Client?

A client is a computer or application that communicates with a server to access its resources or services.

In CVCS, developers use clients to retrieve and submit project files.

### What is Checking Out?

Checking out refers to retrieving files from the central repository into a local working area.

Developers can then work on those files on their individual computers.

### What is Checking In?

Checking in refers to submitting changes to the central repository so that they become part of the recorded revision history.

### How Does CVCS Work?

```text
Developer connects to the central server
                 ↓
Checks out project files
                 ↓
Modifies files on the local computer
                 ↓
Checks in the modified files
                 ↓
Central repository records the changes
                 ↓
Other developers can retrieve the changes
```

### Practical Example

Imagine three developers working on a Python application.

Developer A works on the login system.

Developer B works on the payment system.

Developer C works on the reporting system.

All three developers use the same central repository
to retrieve and submit their work.

This allows them to collaborate on the same project
while working on different computers.

### Advantages of Centralized Version Control

- Supports collaboration between multiple developers.
- Maintains a shared project revision history.
- Improves visibility into other developers' changes.
- Provides centralized administrative control.
- Allows administrators to manage user permissions.
- Simplifies repository administration.
- Reduces the need to manage separate revision databases
  on every developer's computer.

### Disadvantages of Centralized Version Control

- Introduces a single point of failure.
- Depends on the availability of the central server.
- Developers cannot submit versioned changes to the
  central repository when the server is unavailable.
- Collaboration through the repository is interrupted
  during server outages.
- Disk corruption can destroy the project's revision
  history if proper backups are unavailable.

### What is a Single Point of Failure (SPOF)?

A Single Point of Failure is a component whose failure
can prevent an entire system or an essential part of
that system from functioning.

In CVCS, the central server represents a single point
of failure for shared version control operations.

### What Happens When the Central Server Fails?

```text
Central Server Failure
          ↓
Central repository becomes unavailable
          ↓
Developers cannot check in changes
          ↓
Developers cannot retrieve new revisions
          ↓
Version control collaboration is interrupted
```

Developers may still edit files already available on
their local computers, but they cannot record changes
in the unavailable central repository.

### What Happens When the Central Disk Becomes Corrupted?

```text
Central Disk Corruption
          ↓
Revision database becomes damaged
          ↓
No proper backup available
          ↓
Project revision history may be lost
          ↓
Only locally available file versions may remain
```

### LVCS vs CVCS

| Feature | LVCS | CVCS |
|---|---|---|
| Full name | Local Version Control System | Centralized Version Control System |
| Storage | Local computer | Central server |
| Collaboration | Limited | Supported |
| Administration | Individual computers | Centralized |
| Revision history | Local archive | Central repository |
| Network dependency | Not required | Required for remote repository access |
| Failure risk | Local disk failure | Central server or disk failure |
| Examples | RCS | CVS, SVN, Perforce |

### Key Takeaway

Centralized Version Control Systems solve the
collaboration limitations of Local Version Control
Systems by introducing a shared central repository.

However, storing the complete revision history in
one central location introduces a single point
of failure.

This limitation helps explain why Distributed Version
Control Systems were later developed.

### Centralized version control diagram

<img width="1182" height="822" alt="image" src="https://github.com/user-attachments/assets/b51f2bde-4b5f-42d5-aaf5-49081e7e95a2" />


## Distributed Version Control Systems (DVCS)

### What is a Distributed Version Control System?

A Distributed Version Control System is a version control system in which developers can maintain their own complete copy of a repository, including its revision history.

Unlike Centralized Version Control Systems, DVCS does not depend entirely on a single central server to perform version control operations.

### Why Was DVCS Developed?

Centralized Version Control Systems introduced several limitations:

- Dependency on a central server.
- Single point of failure.
- Limited version control operations during server outages.
- Risk of losing the entire revision history.
- Network dependency for committing changes.

Distributed Version Control Systems address these limitations by distributing repository history across multiple computers.

### Examples of Distributed Version Control Systems

- Git
- Mercurial
- Bazaar
- Darcs

### Architecture of DVCS

```text
              Remote Repository
           ┌─────────────────────┐
           │ Complete Repository │
           │ Revision History    │
           └──────────┬──────────┘
                      │
          ┌───────────┴───────────┐
          ↕                       ↕
┌───────────────────┐   ┌───────────────────┐
│ Developer A       │   │ Developer B       │
│                   │   │                   │
│ Local Repository  │   │ Local Repository  │
│ Revision History  │   │ Revision History  │
│ Working Files     │   │ Working Files     │
└───────────────────┘   └───────────────────┘
```

Each developer normally maintains a complete local repository rather than simply downloading the latest version of the project files.

A remote repository can be used to share changes and coordinate collaboration.

### What is a Repository?

A repository is a storage structure that maintains project information, recorded file versions, revision history, and associated metadata.

In Git, repositories can exist locally on a computer or remotely on a server.

### What is Cloning?

Cloning is the process of creating a local copy of an existing repository.

A standard full clone normally includes:

- Project files.
- Commit history.
- Repository metadata.
- Branch history.

Unlike simply downloading project files, cloning provides access to the repository's recorded history.

### How Does DVCS Work?

```text
Clone the remote repository
             ↓
Create a local repository
             ↓
Modify files on the local computer
             ↓
Record changes through local commits
             ↓
Maintain revision history locally
             ↓
Connect to the remote repository
             ↓
Share changes with other developers
             ↓
Synchronize repository changes
```

### Practical Example

Imagine three developers working on a Python
application.

Developer A works on the login system.

Developer B works on the payment system.

Developer C works on the reporting system.

Each developer maintains a local repository with its own revision history.

They can modify files, create commits, examine previous revisions, and create branches without requiring continuous access to the remote server.

When a network connection becomes available, they can share and synchronize their changes.

### What Happens When the Remote Server Fails?

```text
Remote Server Failure
          ↓
Remote repository becomes unavailable
          ↓
Local repositories remain available
          ↓
Developers continue working locally
          ↓
Developers create local commits
          ↓
Remote server becomes available again
          ↓
Developers synchronize their changes
```

Unlike CVCS, developers can continue performing many version control operations locally.

However, remote collaboration and synchronization may remain unavailable until connectivity is restored.

### What Happens When the Remote Disk Becomes Corrupted?

```text
Remote Disk Corruption
          ↓
Remote repository becomes damaged
          ↓
Local repositories remain available
          ↓
Repository history can be recovered
from a suitable local repository
          ↓
Remote repository can be reconstructed
```

Because repository history is distributed across multiple computers, the risk of losing the entire recorded history is reduced.

However, changes that exist only in the damaged repository may still be lost.

Distributed version control does not eliminate the need for proper backups.

### What is Distributed Collaboration?

Distributed collaboration allows developers to maintain independent repositories while exchanging and integrating changes with one another.

A project may use one shared remote repository or multiple remote repositories.

This provides greater flexibility in organizing software development workflows.

### Advantages of Distributed Version Control

- Supports offline version control operations.
- Maintains repository history locally.
- Reduces dependency on a central server.
- Supports independent development.
- Enables flexible collaboration workflows.
- Allows developers to create local commits.
- Provides faster access to local revision history.
- Reduces the risk of complete revision history loss.
- Supports branching and merging.

### Disadvantages of Distributed Version Control

- Can require more local storage.
- Initial repository cloning may take longer.
- Synchronization can introduce merge conflicts.
- Requires an understanding of local and remote repositories.
- Collaboration workflows can become complex.
- Remote services may still be required for shared work.

### Local Repository vs Remote Repository

| Feature | Local Repository | Remote Repository |
|---|---|---|
| Location | Developer's computer | Remote computer or server |
| Internet required | No | Usually required for remote access |
| Commit history | Available locally | Available remotely |
| Creating commits | Supported locally | Local commits can be pushed remotely |
| Purpose | Independent development | Sharing and collaboration |
| Example | Git repository on a Mac | Repository hosted on GitHub |

### CVCS vs DVCS

| Feature | CVCS | DVCS |
|---|---|---|
| Full name | Centralized Version Control System | Distributed Version Control System |
| Repository history | Central server | Distributed repositories |
| Local commits | Generally unavailable | Supported |
| Offline operations | Limited | Extensive |
| Server dependency | High | Reduced |
| Collaboration | Centralized | Flexible and distributed |
| Failure recovery | Depends heavily on backups | History may be recovered from other repositories |
| Examples | CVS, SVN, Perforce | Git, Mercurial |

### How Git and GitHub Relate to DVCS

Git is a Distributed Version Control System.

GitHub is a platform that hosts Git repositories and provides collaboration services.

Git allows developers to maintain repositories and create commits locally.

GitHub allows developers to share repositories, review changes, and collaborate remotely.

```text
Developer's Computer
          │
          ▼
    Local Git Repository
          │
          │ git push
          ▼
    GitHub Repository
          │
          │ git pull
          ▼
    Other Developers
```

Git does not require GitHub to function.

GitHub provides remote hosting and collaboration features for Git repositories.

### Key Takeaway

Distributed Version Control Systems address the limitations of centralized version control by distributing repository history across multiple
computers.

Developers can work independently, record changes locally, and synchronize their work when required.

Git is an example of a Distributed Version Control System.

### Distributed version control diagram

<img width="1413" height="1692" alt="image" src="https://github.com/user-attachments/assets/c2e785bb-1fb0-4318-8a64-95dde397b873" />


# Chapter 1.2 — What is Git?

## What is Git?

Git is a Distributed Version Control System that tracks and manages changes to project files over time.

Git differs from many traditional version control systems in how it conceptually represents and manages data.

Understanding Git's underlying data model is important for using Git effectively.

## Snapshots, Not Differences

### What is Delta-Based Version Control?

Delta-based version control is an approach that represents file history through the differences between file revisions.

A delta represents the changes between two versions of a file.

Traditional version control systems such as CVS, Subversion, and Perforce are conceptually described in Pro Git using this file-based change model.

### Delta-Based Data Model

```text
Original File
      ↓
Revision Difference
      ↓
Updated File
      ↓
Revision Difference
      ↓
Another File Version
```

### What is Snapshot-Based Version Control?

Git conceptually represents its recorded history as a collection of project snapshots.

A snapshot represents the recorded state of a project at a particular point in its history.

When a commit is created, Git records a snapshot based on the staged contents.

### Snapshot-Based Data Model

```text
Project State 1
      ↓
Snapshot 1
      ↓
Project State 2
      ↓
Snapshot 2
      ↓
Project State 3
      ↓
Snapshot 3
```

### How Git Handles Unchanged Files

Git does not need to store another identical copy of a file every time a commit is created.

When file content remains unchanged, Git can reuse the previously stored content.

This reduces unnecessary data duplication.

### Delta-Based vs Snapshot-Based Version Control

| Feature | Delta-Based Model | Snapshot-Based Model |
|---|---|---|
| Primary concept | Revision differences | Project snapshots |
| Historical representation | File-based changes | Recorded project states |
| Data organization | Files and their changes | Snapshots and content references |
| Example | RCS | Git |

### Important Technical Note

Git conceptually uses snapshots to represent project history.

However, Git may use delta compression internally to improve storage efficiency.

The conceptual data model and the physical storage mechanism are not necessarily the same.

### Key Takeaway

Traditional delta-based version control focuses on the changes made to individual files over time.

Git conceptually focuses on snapshots of the recorded project state over time.


## Snapshots, Not Differences

### Delta-Based Version Control

Delta-based version control conceptually represents file history through the differences between file revisions.

A delta (Δ) represents a change between two versions of a file.

Traditional version control systems conceptually organize information as files and their individual changes over time.

### Delta-Based Workflow

```text
Original File
      ↓
Delta 1
      ↓
Delta 2
      ↓
Delta 3
      ↓
Reconstructed File Version
```

### Snapshot-Based Version Control

Git conceptually represents project history as a stream of snapshots.

A snapshot represents the recorded state of a project at a particular point in time.

Whenever a commit is created, Git records a snapshot based on the staged project contents.

### How Git Handles Modified Files

When file content changes, Git can store the new content and reference it in the new snapshot.

### How Git Handles Unchanged Files

When a file remains unchanged, Git does not need to store another identical copy.

Instead, Git references the previously stored identical content.

This reduces unnecessary data duplication and improves storage efficiency.

### Understanding Figure 4 — Delta-Based Model

| Version | File A | File B | File C |
|---|---|---|---|
| Version 1 | Original | Original | Original |
| Version 2 | Delta 1 | Unchanged | Delta 1 |
| Version 3 | Unchanged | Unchanged | Delta 2 |
| Version 4 | Delta 2 | Delta 1 | Unchanged |
| Version 5 | Unchanged | Delta 2 | Delta 3 |

The diagram represents file history as a sequence of individual file modifications.

<img width="640" height="274" alt="image" src="https://github.com/user-attachments/assets/12ff0f5e-638e-4f52-820a-aabb5aa1aa8c" />


### Understanding Figure 5 — Snapshot-Based Model

| Version | File A | File B | File C |
|---|---|---|---|
| Version 1 | A | B | C |
| Version 2 | A1 | B (Reused) | C1 |
| Version 3 | A1 (Reused) | B (Reused) | C2 |
| Version 4 | A2 | B1 | C2 (Reused) |
| Version 5 | A2 (Reused) | B2 | C3 |

Solid boxes represent newly recorded file content.

Dotted boxes represent references to previously stored identical file content.

<img width="640" height="260" alt="image" src="https://github.com/user-attachments/assets/92bc6042-3d9d-48bb-a1f8-8454cd28ae99" />


### Git Snapshot Workflow

```text
Modify project files
          ↓
Stage selected changes
          ↓
Create a commit
          ↓
Record a project snapshot
          ↓
Store new file content where necessary
          ↓
Reuse existing identical content
          ↓
Maintain project history
```

### Delta-Based vs Snapshot-Based Version Control

| Feature | Delta-Based Model | Snapshot-Based Model |
|---|---|---|
| Primary concept | File differences | Project states |
| Historical representation | Individual file changes | Stream of snapshots |
| Modified files | Revision differences | New content references |
| Unchanged files | No new delta required | Existing content reused |
| Example | RCS | Git |

### Git as a Miniature Filesystem

Git maintains an internal representation of files, directories, content, and recorded project states.

This architecture provides a foundation for powerful version control operations, including branching, merging, and historical recovery.

### Important Technical Note

Git's conceptual data model is snapshot-based.

However, Git can use delta compression internally to improve physical storage efficiency.

The conceptual data model and the physical storage mechanism are different concepts.

### Key Takeaway

Delta-based version control focuses on the changes made to individual files over time.

Git focuses on snapshots of the recorded project state over time.

Git avoids unnecessary duplication by referencing previously stored identical file content.










