# GPT Partition Management and Recovery

**Academic lab documentation — Variant 6**

## Project Overview

This documentation project presents evidence from a completed university laboratory exercise about creating, backing up, simulating damage to, and recovering a GPT partition table on an isolated virtual disk image. It is an evidence showcase based on the original report and its embedded terminal screenshots. The environment was not recreated for this portfolio project.

## Objectives

- Understand the differences between MBR and GPT partition tables.
- Create a GPT partition table on a virtual disk.
- Create four primary partitions.
- Format partitions with the ext4 filesystem.
- Mount the partitions and create test files.
- Back up GPT metadata.
- Simulate damage and recover the partition table.
- Verify the partition layout and test-file contents after recovery.

## Environment Documented in the Report

- Fedora Linux
- A 10 GB virtual disk image
- 512-byte logical and physical sectors
- Loop device `/dev/loop0`
- GPT partition table
- Four partitions of approximately 2.5 GiB each
- ext4 filesystem

These details describe the environment recorded by the report. They do not imply that this project contains the disk image or can currently reproduce the lab.

## Workflow and Evidence

The images below are the report’s ten technical figures, extracted and sanitized for privacy. They preserve the captured technical evidence; identifying account and host text is covered with opaque masks.

### 1. Lab workspace context

The report’s first technical screenshot shows the lab directory context and a home-directory storage check. It does not independently show creation or attachment of the virtual disk image.

![Figure 1: Lab workspace context](docs/images/01-virtual-disk-setup.png)

### 2. Initial GPT partitioning attempt

The screenshot records a failed attempt to place the fourth partition endpoint beyond the virtual device’s reported capacity. Its `parted print` output therefore shows only three partitions. This is an intermediate state, not the final four-partition layout.

![Figure 2: Initial GPT partition table with three partitions](docs/images/02-gpt-partition-table.png)

### 3. ext4 formatting evidence

This screenshot shows ext4 formatting for partition 2. The report states that all four partitions were formatted, but this figure does not independently show formatting operations for the other three partitions.

![Figure 3: ext4 formatting of partition 2](docs/images/03-ext4-formatting.png)

### 4. Mounting the partitions

The captured output shows the four loop-device partitions mounted at `/mnt/gpt1` through `/mnt/gpt4`, with the mounted devices listed afterward.

![Figure 4: Four mounted GPT partitions](docs/images/04-partition-mounting.png)

### 5. GPT metadata backup

The report records a backup of the first 34 sectors. At 512 bytes per sector, the backup contains 17,408 bytes (17 KiB), matching the captured transfer output.

![Figure 5: GPT metadata backup evidence](docs/images/05-gpt-backup.png)

### 6. Simulated corruption

The screenshot records a comparison of the backup and disk metadata, followed by the report’s simulated damage step on the virtual loop device. The result belongs to the isolated lab simulation described in the report.

![Figure 6: Backup check and simulated GPT damage](docs/images/06-gpt-corruption-simulation.png)

### 7. Backup restoration

The captured output records restoration from the saved metadata backup and a transfer size of 17,408 bytes.

![Figure 7: GPT backup restoration evidence](docs/images/07-gpt-backup-restoration.png)

### 8. Test-file verification

The screenshot shows test-file contents read from each of the four mounted partitions after the recovery sequence.

![Figure 8: Test-file contents on all four partitions](docs/images/08-data-integrity-verification.png)

### 9. Recovered four-partition layout

A later `gdisk` screenshot shows four partitions, each approximately 2.5 GiB. This later evidence confirms the four-partition state after the earlier failed endpoint attempt shown in Figure 2.

![Figure 9: Four-partition layout in the later recovery evidence](docs/images/09-gdisk-recovery.png)

### 10. Final verification

The final screenshot again shows all four partitions. The captured verification reports no problems before the recovered GPT is written to the virtual loop device.

![Figure 10: Final GPT verification and recovery evidence](docs/images/10-final-gpt-verification.png)

## Evidence Notes

- **Figure 2:** The initial partition-table screenshot shows three partitions because the first fourth-partition endpoint exceeded the device size. Figures 9 and 10 show the later four-partition state after correction and recovery.
- **Figure 3:** Only partition 2’s ext4 formatting is visible in this screenshot. The report’s statement that all four partitions were formatted is not independently demonstrated by this particular figure.
- The screenshots are evidence from the report; they are not a fresh execution or independent reproduction of the results.

## Safety and Scope

> **Safety:** The report describes an isolated virtual disk image attached as `/dev/loop0`, not the Fedora system disk. The screenshots document a completed simulation; they are not instructions for modifying real disks. Do not copy disk-writing or filesystem commands from screenshots to a physical device. No runnable disk commands are provided in this README.

## Limitations

- The original Fedora execution environment is no longer available.
- The disk image `gpt-disk.img` and metadata backup `gpt-backup.bin` were not found as standalone files.
- This project relies on the technical screenshots embedded in the original report.
- The experiment was not recreated or rerun during portfolio preparation.
- This is a documentation and evidence showcase, not a currently reproducible runnable repository.

## Privacy

The source screenshots contained account and host identifiers. The public copies cover those identifying fields while retaining visible technical evidence. The university report and its cover are not included.
