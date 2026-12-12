# ReFS Deduplication and Compression in Windows Server 2025 (Tested)

Commands and config from our guide: **[ReFS Deduplication and Compression in Windows Server 2025 (Tested)](https://techbytes.cloud/refs-deduplication-compression/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## Step 1: Format a data disk as ReFS

```powershell
Get-Disk
```

```powershell
Get-Disk 1 | Initialize-Disk -PartitionStyle GPT -PassThru | New-Partition -DriveLetter E -UseMaximumSize | Format-Volume -FileSystem ReFS -NewFileSystemLabel Data
```

## Step 2: Turn on deduplication and compression

```powershell
Enable-ReFSDedup -Volume E: -Type DedupAndCompress
```

```powershell
Get-ReFSDedupStatus -Volume E:
```

## Step 3: Run a job

```text
Start-ReFSDedupJob -Volume E: -FullRun -CompressionFormat ZSTD -CompressionLevel 3
```

```text
while ((Get-ReFSDedupStatus -Volume E:).Running) { Start-Sleep 20 }
```

## Step 4: Check the savings

```powershell
Get-ReFSDedupStatus -Volume E:
```

```text
Volume Type             Used     Deduped  Compressed Format Level ChunkSize Status
------ ----             ----     -------  ---------- ------ ----- --------- ------
E:     DedupAndCompress 4.65 GiB 3.02 GiB 0 B        ZSTD   3     0 B       Succeeded
```

## Step 5: Schedule it

```powershell
Set-ReFSDedupSchedule -Volume E: -Start '10:00 PM' -Days EveryDay -Duration 4:00:00
Get-ReFSDedupSchedule -Volume E:
```

---
Source: [https://techbytes.cloud/refs-deduplication-compression/](https://techbytes.cloud/refs-deduplication-compression/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
