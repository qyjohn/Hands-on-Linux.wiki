## OS

### Linux boot sequence

- **Firmware (BIOS/UEFI):** When the computer powers on, firmware performs a Power-On Self-Test (POST), initializes hardware, and locates a bootable device.

- **Bootloader (GRUB):** The firmware loads a bootloader, which allows users to select an operating system. A boot loader config includes the (a) Linux kernel, (b) the initial RAM filesystem (initramfs), and (c) the location of the root filesystem.

- **Kernel Initialization:** The Linux kernel decompresses, initializes memory management, detects hardware, loads essential drivers, and prepares the system environment.

- **Initramfs:** A temporary filesystem provides tools and drivers needed to locate and mount the actual root filesystem.

- **Init System (systemd):** The kernel starts PID 1, usually systemd, which mounts filesystems, configures networking, and starts system services according to dependencies and targets.

- **User Login:** Finally, systemd launches a text login prompt or graphical display manager, allowing users to authenticate and start their sessions.

### Load the root filesystem

- GRUB loads the Linux kernel and an initial RAM filesystem (initramfs) into memory.It also passes kernel parameters identifying the root filesystem, for example:

~~~~
root=UUID=1234-5678 ro quiet splash
~~~~

- The kernel unpacks `initramfs` into a temporary root filesystem in RAM and executes its /init program. The initramfs scripts then:
1. Load necessary storage drivers (NVMe, SATA, etc.).
2. Discover the root device using its UUID.
3. Unlock encrypted volumes or activate LVM if necessary.
4. Check the filesystem when required.
5. Mount the actual root filesystem, typically at /root inside Ubuntu's initramfs environment.

- Once the root filesystem is mounted, `initramfs` transfers control using a mechanism such as `switch_root` or `run-init`. At this point, the root filesystem is mounted at /, and the real system's `systemd` starts as PID 1.

- If the root filesystem was initially mounted read-only, `systemd` normally remounts it read-write according to system configuration, including `/etc/fstab`.

### block, inode

Filesystem stores data in blocks. On EXT4, the default block size is 4 KB meaning the minimum space a small file takes is 4 KB. For each file or directory, the filesystem uses an inode (index node) to store its metadata. Such metadata typically include:

- File type: Regular file, directory, symbolic link, etc.
- Permissions: Read, write, and execute permissions.
- Ownership: User ID (UID) and group ID (GID).
- File size: Size in bytes.
- Timestamps: Access, modification, and metadata change times.
- Link count: Number of hard links pointing to the inode.
- Data locations: References to the blocks containing the file's contents.

EXT4 pre-allocates inodes, by default every 16 KB. That means you have only 1/4 of inodes as compared to blocks. If you have many small files, you might run out of inodes before running out of blocks. 

### Find the biggest/smallest file

~~~~
find /path/to/directory -type f -printf '%s %p\n' | sort -nr | head -20
~~~~

- `find /path/to/directory` — searches from the specified directory.
- `-type f` — includes only regular files.
- `-printf '%s %p\n'` - prints out file size and file path.
- `sort -nr` — sorts by size, largest first.
- `head -20` — displays the 20 largest files.

~~~~
ls -lSr | head -20
~~~~

- `ls -l` - list in long format, including permissions, owner, size, modification time, and filename
- `S` - sort by file size, largest first.
- `r` - reverse the sorting order, smallest first.

## Networking