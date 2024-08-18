The `du` command in Linux is used to estimate file and directory space usage. You can use it in various ways to get information about the disk usage of specific files, folders, or even an entire system. Below are some common examples:

### 1. **Check Disk Usage of a Specific File**
To check the disk usage of a specific file:

```bash
du -sh /path/to/your/file
```
- `-s` gives a summary for the file.
- `-h` makes the output human-readable (e.g., in KB, MB, GB).

### 2. **Check Disk Usage of a Specific Folder**
To check the disk usage of a specific folder:

```bash
du -sh /path/to/your/folder
```
- `-s` gives a summary for the folder.
- `-h` makes the output human-readable.

### 3. **Check Disk Usage for All Files and Subdirectories in a Folder**
To see the disk usage for each file and subdirectory within a folder:

```bash
du -h /path/to/your/folder
```
- `-h` makes the output human-readable.

If you want a summary of the disk usage of all items within the folder:

```bash
du -sh /path/to/your/folder/*
```
### 4. **Summary of Total System Space**
If you want to get a summary of the space usage for the entire file system, you can combine `du` with the root directory (`/`):

```bash
sudo du -sh /*
```

This command will give you the disk usage for each of the directories at the root level.

### 5. **Exclude Certain Files or Folders**
If you want to exclude certain files or folders from the disk usage calculation, use the `--exclude` option:

```bash
du -sh /path/to/your/folder --exclude="/path/to/your/folder/exclude_this"
```

### 6. **Display Disk Usage for All Files Recursively**
To display the disk usage for all files in the directory tree, recursively:

```bash
du -ah /path/to/your/folder
```
- `-a` includes all files.
- `-h` makes the output human-readable.

### 7. **Show Disk Usage in Kilobytes, Megabytes, or Gigabytes**
You can use the `-k`, `-m`, or `-g` options to display the disk usage in kilobytes, megabytes, or gigabytes, respectively:

```bash
du -sk /path/to/your/folder  # Kilobytes
du -sm /path/to/your/folder  # Megabytes
du -sg /path/to/your/folder  # Gigabytes
```

### 8. **Sort Output by Size**
To sort the output by size in descending order:

```bash
du -ah /path/to/your/folder | sort -rh
```

This will help you identify which files or directories are taking up the most space.

### 9. **Get a Grand Total**
To get a grand total of the disk usage for a directory:

```bash
du -ch /path/to/your/folder | grep total
```

- `-c` adds a total line at the end.
- `-h` makes the output human-readable.
- `grep total` filters out everything except the grand total.

### Example Usage:

```bash
du -sh /var/log
du -ah /var/log | sort -rh | head -n 10
```

This would display the total size of the `/var/log` directory, list all files and subdirectories by size, and then show the top 10 largest items.

These commands should cover most needs for checking disk usage with the `du` command!  

---------------------------------------------

To find out how much space is occupied on your SD card, you can use the `du` and `df` commands in Linux.

### Using `df` Command to Check Space Usage on SD Card
The `df` command is the most straightforward way to check how much space is used and available on your SD card.

1. **Identify the Mount Point of Your SD Card**
   - First, you need to identify where your SD card is mounted. You can usually see this with:

   ```bash
   df -h
   ```

   - This will list all mounted filesystems with their usage. Look for an entry that corresponds to your SD card, such as `/dev/sdX1`, where `X` could be `a`, `b`, `c`, etc., depending on how many drives are connected.

2. **Check Space Usage**
   - Once you've identified the mount point, you can check how much space is occupied with:

   ```bash
   df -h /mount/point/of/your/sdcard
   ```

   Replace `/mount/point/of/your/sdcard` with the actual path, such as `/media/user/SDCARD` or `/mnt/sdX1`.

   Example:

   ```bash
   df -h /media/user/SDCARD
   ```

   This will show you the used and available space on your SD card.

### Using `du` Command to Analyze Space Usage
The `du` command can give you detailed information about how much space specific files and directories on your SD card are using.

1. **Check the Usage of the Entire SD Card**
   - To get a summary of the space used on the SD card:

   ```bash
   du -sh /mount/point/of/your/sdcard
   ```

   Example:

   ```bash
   du -sh /media/user/SDCARD
   ```

   This will give you a single line showing the total space used on your SD card.

2. **Check the Usage by Folders**
   - If you want to see how much space each folder is taking up on the SD card:

   ```bash
   du -sh /mount/point/of/your/sdcard/*
   ```

   This will show the space usage for each directory and file on the SD card.

### Example Commands:
Assuming your SD card is mounted at `/media/user/SDCARD`, here are the commands:

- **Check overall space usage:**
  ```bash
  df -h /media/user/SDCARD
  ```

- **Check the space used on the SD card:**
  ```bash
  du -sh /media/user/SDCARD
  ```

- **Check the space used by each directory on the SD card:**
  ```bash
  du -sh /media/user/SDCARD/*
  ```

These commands will help you determine how much space is occupied on your SD card.  

--------------------------------------------------

