# sop-backup

`sop-backup` is a Linux command-line directory backup tool written in C. It
creates an initial copy of a source directory, watches it with `inotify`, and
continuously keeps each configured destination in sync.

## Requirements

- Linux
- GCC or another C17-compatible compiler
- GNU Make

## Build

```sh
make
```

The default build enables AddressSanitizer and UndefinedBehaviorSanitizer. For
the warning-as-error CI build:

```sh
make clean && make CI=1
```

Remove the compiled binary and object files with:

```sh
make clean
```

## Run

```sh
./sop-backup
```

The program shows an interactive `command:` prompt.

## Commands

### Start a backup

```text
add <source directory> <destination directory> [destination directory ...]
```

This performs the initial copy and starts a background worker for each
destination.

```text
add /home/user/Documents /mnt/backup/documents
```

### List active backups

```text
list
```

### Stop a backup

```text
end <source directory> <destination directory> [destination directory ...]
```

```text
end /home/user/Documents /mnt/backup/documents
```

### Restore files

```text
restore <restore directory> <backup directory>
```

```text
restore /home/user/Documents /mnt/backup/documents
```

The restore command merges the backup into the restore directory and removes
restore-directory entries that are absent from the backup.

### Exit

```text
exit
```

## Destination rules

- The source must be an existing directory.
- Each destination must be empty or must not exist yet.
- A destination cannot be the source or a subdirectory of the source.
- A source/destination pair can only have one active worker.

## How synchronization works

The backup process first recursively copies the source directory and then uses
Linux `inotify` to observe creates, writes, deletes, moves, and newly created
directories. Symbolic links are also preserved while links that point into the
source are rewritten to point into the corresponding destination.
