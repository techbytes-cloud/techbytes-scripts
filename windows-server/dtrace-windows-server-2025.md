# DTrace on Windows Server 2025: Enable It and 5 Scripts That Work

Commands and config from our guide: **[DTrace on Windows Server 2025: Enable It and 5 Scripts That Work](https://techbytes.cloud/dtrace-windows-server-2025/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## Step 1: Enable DTrace

```text
bcdedit /set dtrace ON
```

```text
dtrace -l -P syscall | findstr NtWriteFile
```

## 1. Which processes make the most system calls

```text
syscall:::entry { @calls[execname] = count(); }
tick-5s { trunc(@calls, 8); printa(@calls); exit(0); }
```

```text
  MsMpEng.exe        631
  WmiPrvSE.exe       653
  svchost.exe       1129
```

## 2. Who is writing files

```text
syscall::NtWriteFile:entry { @w[execname] = count(); }
tick-5s { trunc(@w, 8); printa(@w); exit(0); }
```

## 3. What is using the CPU

```text
profile-997hz { @cpu[execname] = count(); }
tick-10s { trunc(@cpu, 8); printa(@cpu); exit(0); }
```

```text
  svchost.exe        279
  powershell.exe    7924
  System           11665
```

## 4. Who is starting processes

```text
syscall::NtCreateUserProcess:entry { printf("%s (pid %d) is starting a process\n", execname, pid); }
tick-8s { exit(0); }
```

```text
powershell.exe (pid 6120) is starting a process
powershell.exe (pid 6120) is starting a process
```

## 5. How long file reads take

```text
syscall::NtReadFile:entry { self->ts = timestamp; }
syscall::NtReadFile:return /self->ts/ { @lat[execname] = quantize((timestamp - self->ts) / 1000); self->ts = 0; }
tick-5s { trunc(@lat, 3); printa(@lat); exit(0); }
```

```text
  svchost.exe
           value  ------------- Distribution ------------- count
               2 |                                         0
               4 |@@@@@@@@@@@@@@@@@@@@@@@                  4
               8 |@@@@@@@@@@@                              2
              16 |@@@@@@                                   1
              32 |                                         0
```

## One-liners

```text
dtrace -qn "syscall:::entry { @[execname] = count(); } tick-3s { trunc(@, 3); printa(@); exit(0); }"
```

## Turn DTrace off again

```text
bcdedit /deletevalue dtrace
```

---
Source: [https://techbytes.cloud/dtrace-windows-server-2025/](https://techbytes.cloud/dtrace-windows-server-2025/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
