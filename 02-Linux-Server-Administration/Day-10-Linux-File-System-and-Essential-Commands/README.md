# Day 10 — Linux File System and Essential Commands

## Objective
Navigate the Linux filesystem and practise creating directories and files, copying files, renaming files, and verifying directory contents from the Bash command line.

## Environment
- Host operating system: Windows workstation
- Linux environment: Ubuntu 26.04.1 LTS on WSL 2
- Linux user: `shrav`
- Working area: `/home/shrav/linux-labs/day10`

## Concepts covered
- Linux uses a hierarchical filesystem rooted at `/`.
- `/home` contains regular users' home directories.
- `/etc` contains system-wide configuration.
- `/var` commonly contains logs and variable application data.
- `/tmp` is used for temporary files.
- In this WSL environment, Windows drives are accessible under `/mnt`, for example `/mnt/c`.

## Practical command register

The following commands were executed in sequence:

```bash
cd ~
pwd
mkdir -p ~/linux-labs/day10
cd ~/linux-labs/day10
touch server-notes.txt network-notes.txt
ls -l
mkdir configuration
cp server-notes.txt configuration/
mv network-notes.txt network-reference.txt
ls -R
```

## Observed result
The recursive listing showed this final structure:

```text
.
├── configuration
│   └── server-notes.txt
├── network-reference.txt
└── server-notes.txt
```

The expected directory and files were present. The screenshot also shows incidental shell errors after the successful `ls -R` output, caused by tree-style output being entered at the shell prompt as commands. Those later errors did not change the verified file structure.

## Validation
- Lab directory created under the user's home directory.
- Two empty text files created.
- `configuration` subdirectory created.
- `server-notes.txt` copied into the subdirectory.
- `network-notes.txt` renamed to `network-reference.txt`.
- Final hierarchy verified with `ls -R`.

## Scope and limitations
This exercise validated basic local file and directory operations. It did not test file contents, permissions changes, ownership changes, or access by another user. The created text files were empty.

## Evidence
The combined Day 10 and Day 11 evidence PDF will be uploaded to the [Linux Administration Evidence folder](../Evidence/README.md).

## Outcome
Day 10 practical objectives completed. Basic Linux directory navigation and file-management operations were performed and verified.
