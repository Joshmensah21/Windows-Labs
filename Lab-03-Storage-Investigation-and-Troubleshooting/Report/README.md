# Lab 03 – Storage Investigation & Troubleshooting

![Category](https://img.shields.io/badge/Category-Windows%20%2F%20Storage%20%26%20Troubleshooting-blue)
![Date](https://img.shields.io/badge/Date%20Completed-December%202026-brightgreen)
![Tool](https://img.shields.io/badge/Tools-Windows%20Settings%20%2F%20Disk%20Management-orange)

## 📌 1. Objective

The main purpose of this practical was to learn how to investigate a computer running low on storage, identify which files and applications are consuming the most space, and safely resolve storage issues. It also aimed to develop an understanding of physical disks, partitions, file systems and unallocated space.

## 🛠️ 2. Tools Used

* Windows Settings – Storage
* File Explorer
* Disk Management
* Windows temporary file cleanup

## ⚙️ 3. Procedure

1. Investigated the available storage on the Windows (C:) drive, including total capacity, used space and free space.
2. Examined Windows Storage categories to identify which areas were consuming the most disk space.
3. Investigated temporary files and recorded the storage used by each category.
4. Reviewed the Downloads folder and identified the three largest files to assess whether they could safely be removed.
5. Selected appropriate temporary file categories for cleanup while excluding Downloads and the Recycle Bin.
6. Performed the cleanup and checked the available storage afterwards.
7. Investigated installed applications and identified the five largest applications by storage size.
8. Recorded application sizes and compared their combined storage usage against the overall Installed Apps category.
9. Opened Disk Management to investigate Disk 0, its partitions and the NTFS file system.
10. Identified the EFI System Partition, Recovery Partition and unallocated space, and compared the partition capacities against the physical disk capacity.

## 📊 4. Findings

### Storage Overview

| Setting / Parameter | Detail |
| :--- | :--- |
| **Drive** | Windows (C:) |
| **Total Capacity** | 235 GB |
| **Used Storage** | 207 GB |
| **Free Storage** | 28.4 GB (rounded) |
| **Approx. Used** | 88% |
| **Approx. Free** | 12% |

### Storage Category Breakdown

The three largest storage categories identified were:

| Category | Storage Used |
| :--- | :--- |
| **Installed Apps** | 96.3 GB |
| **System & Reserved** | 49.5 GB |
| **Temporary Files** | 33.4 GB |

### Temporary Files Investigation

| Temporary File Category | Storage Used |
| :--- | :--- |
| **Downloads** | 30.0 GB |
| Delivery Optimisation Files | 265 MB |
| Thumbnails | 137 MB |
| Recycle Bin | 114 MB |
| Temporary Internet Files | 11.8 MB |
| Temporary Files | 10.9 MB |
| Windows Error Reports and Feedback Diagnostics | 6.25 MB |
| DirectX Shader Cache | 4.38 MB |

### Downloads Folder Investigation

The three largest files identified were operating system ISO images intended for future VirtualBox home labs.

| File | Size |
| :--- | :--- |
| **Ubuntu 26.04 Desktop ISO** | 6.07 GB |
| **Windows Server ISO** | 5.66 GB |
| **Windows LTSC Evaluation ISO** | 4.76 GB |
| **Total** | **16.49 GB** |

I decided not to remove these files because they will be useful for future virtual machine and IT home lab exercises.

### Storage Cleanup

The following temporary file categories were selected for cleanup:

* Delivery Optimisation Files
* Thumbnails
* Temporary Internet Files
* Temporary Files
* Windows Error Reports and Feedback Diagnostics
* DirectX Shader Cache

The Downloads folder and Recycle Bin were excluded to avoid removing potentially useful or unwanted-to-delete files.

| Storage Measurement | Available Space |
| :--- | :--- |
| **Before Cleanup** | 28.4 GB (rounded) |
| **After Cleanup** | 28.6 GB (rounded) |

### Installed Applications Investigation

The five largest applications identified were:

| Application | Storage Used |
| :--- | :--- |
| **Ableton** | 8.34 GB |
| Microsoft Copilot | 2.87 GB |
| Microsoft Edge | 2.87 GB |
| Windows Software Development Kit | 2.01 GB |
| Logos Bible Study | 1.33 GB |
| **Combined Total** | **17.42 GB** |

An interesting finding was that these five applications accounted for only 17.42 GB of the 96.3 GB reported under Installed Apps. This indicated that considerable storage was being used by other applications and components not included in the five largest entries.

### Disk Management & Partition Investigation

| Setting / Parameter | Detail |
| :--- | :--- |
| **Physical Disk** | Disk 0 |
| **Total Disk Capacity** | 238.46 GB |
| **Number of Partitions** | 4 |
| **Windows Partition** | C: |
| **File System** | NTFS |
| **Unallocated Space** | 1.05 GB |

### Disk 0 Partition Breakdown

| Partition | Capacity | Status / Description |
| :--- | :--- | :--- |
| **Disk 0 Partition 1** | 260 MB | Healthy – EFI System Partition |
| **Disk 0 Partition 4** | 1.12 GB | Healthy – Recovery Partition |
| **Windows (C:)** | 235.54 GB | Healthy – Boot, Page File, Crash Dump, Basic Data Partition |
| **Data (E:)** | 500 MB | Healthy – Basic Data Partition |
| **Unallocated Space** | 1.05 GB | Not assigned to a partition |

The EFI System Partition stores boot files used by UEFI firmware to locate and launch Windows Boot Manager. It is separate from the main Windows partition, allowing the system to access its startup files independently of the Windows file system.

## 🔍 5. Troubleshooting / Analysis

During this practical, I investigated which areas of the computer were consuming the most storage and identified potential opportunities for safe cleanup.

The Downloads folder contained 30 GB of data, including 16.49 GB of operating system ISO files. Rather than deleting these files, I decided to retain them because they will be required for future VirtualBox home labs.

I also identified temporary file categories that could be safely selected for cleanup while excluding Downloads and the Recycle Bin.

Following the cleanup, Windows reported an increase in available storage from 28.4 GB to 28.6 GB (rounded).

Disk Management provided further insight into how the physical disk was organised. I identified the EFI System Partition, Recovery Partition, Windows partition and a small amount of unallocated space.

This helped me understand that physical disk capacity is not necessarily the same as the capacity of the main Windows partition, as other partitions and unallocated space also contribute to the overall disk layout.

## 💡 6. Skills and Key Learning

* Investigating Windows storage capacity and disk utilisation.
* Identifying storage-heavy categories using Windows Settings.
* Reviewing temporary files and assessing safe cleanup opportunities.
* Performing Windows storage cleanup and verifying the outcome.
* Investigating installed applications and their storage requirements.
* Distinguishing physical disks from partitions.
* Identifying EFI System and Windows Recovery partitions.
* Recognising NTFS as a Windows file system.
* Understanding the relationship between boot files and Windows startup.
* Identifying unallocated disk space.
* Comparing partition capacities against total physical disk capacity.

## 📸 7. Screenshots

### Figure 1 – Windows storage overview
![Windows storage overview](../screenshots/01_storage_overview.png)

### Figure 2 – Windows storage category breakdown
![Windows storage category breakdown](../screenshots/02_storage_breakdown.png)

### Figure 3 – Storage category details
![Storage category details](../screenshots/03_storage_category_details.png)

### Figure 4 – Temporary files breakdown
![Temporary files breakdown](../screenshots/04_temporary_files_breakdown.png)

### Figure 5 – Downloads folder storage review
![Downloads folder storage review](../screenshots/05_downloads_storage_review.png)

### Figure 6 – Temporary files cleanup selection
![Temporary files cleanup selection](../screenshots/06_temporary_files_cleanup_selection.png)

### Figure 7 – Temporary files cleanup completed
![Temporary files cleanup completed](../screenshots/07_temporary_files_cleanup_complete.png)

### Figure 8 – Installed applications storage review
![Installed applications storage review](../screenshots/08_installed_apps_storage_review.png)

### Figure 9 – Installed application size details
![Installed application size details](../screenshots/09_installed_apps_size_details.png)

### Figure 10 – Disk Management and partition overview
![Disk Management and partition overview](../screenshots/10_disk_management_overview.png)
