# Customised Virtual File System (CVFS)

🚀 **Overview**

Customised Virtual File System (CVFS) is a system-level automation project that simulates the core architecture and internal functionalities of the Linux File System. Built entirely in C, it provides a platform-independent environment that mimics how an Operating System manages files, handles memory structures, and processes system calls via a dedicated, custom command-line shell interface.

✨ **Key Features**

* **Custom Shell Interface:** Features an interactive command-line interpreter supporting Linux-like operations such as file creation (`creat`), writing (`write`), reading (`read`), structural detailing (`ls`), and file deletion (`unlink`).
* **System Call Simulation:** Replicates the internal logic of essential OS system calls including data streams, file creation boundaries, and hardware-independent block operations.
* **OS Data Structure Modeling:** Implements low-level sub-systems from scratch using highly optimized structural layouts:
  * **SuperBlock:** Manages global tracking metrics, including total and free inode availability.
  * **Incore Inode Table:** Maintains individual file metadata (permissions, file sizes, offsets, and buffer block pinpoints) using linked lists.
  * **File Table:** Monitors global read/write offsets, structural mode configurations, and active inode linkages.
  * **UAREA & UFDT:** Simulates process-level file tracking tables (User File Descriptor Table) to isolate active file pointers.
* **Memory Management & Diagnostics:** Utilizes dynamic memory allocation for file data storage (`malloc`/`free`), paired with dedicated manual entry pages (`man`) and diagnostic error logging blocks for precise runtime tracking.

🛠 **Tech Stack**

* **Language:** C Programming
* **System Libraries:** `stdio.h`, `stdlib.h`, `unistd.h`, `stdbool.h`, `string.h`
* **Core Concepts:** Operating System Internals, System Programming, Custom Data Structures, Linked Lists, Memory Management

---
