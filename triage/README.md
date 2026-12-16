# collect-triage.sh

Triage collection script for ScoutFS/ScoutAM systems. Captures the ScoutFS Triage Cookbook per-node data set (sysfs/debugfs trees, counters, fencing config, sysrq stack traces, scoutfs trace, sosreport, crashdump inventory) plus memory, I/O, CPU, kernel, and ScoutAM performance metrics over a configurable duration.

## Quick Start

```bash
# Basic 60-second collection
sudo ./collect-triage.sh

# 5-minute collection, skip SOS report for speed
sudo ./collect-triage.sh --duration 300 --no-sos

# Without the scoutfs trace (e.g. trace-cmd unavailable)
sudo ./collect-triage.sh --no-trace --duration 120

# Install any missing utilities, then collect
sudo ./collect-triage.sh --install
```

## Requirements

- **OS:** RHEL/Rocky Linux (tested on RHEL 9)
- **Root:** Recommended. Some collectors (debugfs tree, iotop, turbostat, sysrq, trace-cmd) require root.
- **Most important:** `trace-cmd` — captures the ScoutFS trace, the single most important triage artifact. Install `trace-cmd` before collecting if at all possible.
- **Disk space:** At least 4 GB free on local disk for the output directory (`/var/tmp` by default). The script refuses to start with less. See [Disk space](#disk-space) for how it keeps the capture from filling the disk.
- **Optional utilities:** `vmstat` (`procps-ng`), `iostat`/`sar` (`sysstat`), `iotop`, `turbostat` (`kernel-tools`), `perf`, `lsscsi`, `ethtool`, `sos`, `curl`. None are required — if missing, that collector is skipped and the rest of the triage data is still collected.

### Installing the utilities

`--install` installs any missing utilities the run needs with `dnf` (or `yum`), then collects. It needs root and access to the BaseOS and AppStream repositories. On a node that is already in trouble, `dnf` can stall on unreachable repositories or hung storage, so `--install` gives up on it after 10 minutes and collects without the missing tools (see `steps.log`).

Installing the utilities ahead of time, for example when the system is deployed, avoids this. It is also the way to go on a node without repository access:

```bash
dnf install -y trace-cmd perf kernel-tools sysstat iotop procps-ng lsscsi ethtool sos curl
```

## Options

| Option | Description |
|---|---|
| `--duration SECONDS` | Collection duration (default: 60). Tape ops may need 300-600s. |
| `--trace` | Enable trace-cmd for ScoutFS kernel events (**default on**). |
| `--trace-max-mb N` | Cap the ScoutFS trace at N MB (default: 1/4 of free space, at most 4096). Once reached, the most recent events are kept. |
| `--trace-all` | Trace every ScoutFS event. By default the btree walk, extent and per-block lookup events are left out: on a busy node they are about 70% of the trace, so leaving them out lets the same cap cover about three times as long. Disk use is the same either way. |
| `--no-trace` | Disable the ScoutFS trace (one of the most important triage artifacts; only skip if trace-cmd is unavailable). |
| `--output DIR` | Output directory; use local disk, not a ScoutFS mount (default: `/var/tmp/triage-HOSTNAME-YYYYMMDD-HHMMSS`) |
| `--scoutfs-mount PATH` | ScoutFS mount point (default: auto-detect from `/proc/mounts`) |
| `--install` | Install missing utilities via `dnf` before collecting (requires root; abandoned after 10 minutes) |
| `--no-pprof` | Skip ScoutAM Go profiling |
| `--no-sos` | Skip SOS report collection (saves several minutes) |
| `--no-perf-top` | Skip perf CPU sampling (`perf-top.log.gz`) |
| `--profile-scheduler N` | Collect an N-second CPU profile from the ScoutAM scheduler pprof endpoint (only on the scheduler node) |

## What It Collects

### One-shot snapshots (start of run)

Kernel state is collected first, then fencing config, crashdumps, and the ScoutFS debugfs lock state, so the most important data is captured even if a later step hangs.

| File | Source |
|---|---|
| `meminfo-start.txt` / `meminfo-end.txt` | `/proc/meminfo` |
| `cpuinfo.txt` | `/proc/cpuinfo` |
| `vmstat-start.txt` / `vmstat-end.txt` | `/proc/vmstat` counters |
| `scoutfs-counters-start.txt` / `scoutfs-counters-end.txt` | ScoutFS counters for every mounted filesystem, as `f.FSID.r.RID/counter value` (sysfs counters dirs, or debugfs counters files on older builds); `scoutfs-statfs.txt` maps fsids to mount points |
| `sysfs/` | Full ScoutFS sysfs tree (`/sys/fs/scoutfs`), read file-by-file |
| `debugfs/` | Full ScoutFS debugfs tree (`/sys/kernel/debug/scoutfs`), read file-by-file; lock state (`server_locks`, `client_locks`, `messages`, `connections`, `server_lock_stats`) first |
| `etc/scoutfs/` | Fencing configuration (incl. the `SCOUTFS_FENCED_RUN` file) |
| `versions.txt` | `uname -a`, `/etc/os-release`, `/proc/cmdline`, uptime, scoutfs module version (`/sys/module/scoutfs`, `modinfo`), `lsmod`, scout/kernel/trace-cmd packages |
| `journal/` | systemd journals (`-o short-precise`): each `scout*` unit for the last 24h, `scout*` units from the previous boot, kernel log for this and the previous boot, `systemctl status`, boot list. Previous-boot logs require a persistent journal. |
| `network-start.txt` / `network-end.txt` | `ss -tnpie` (TCP queues, retransmits), `ip -s -s link`, `ethtool -S` per NIC; `ip addr`, `ip route`, `ethtool` at start |
| `net-counters-start.txt` / `net-counters-end.txt` | TCP/IP counters from `/proc/net/snmp` and `/proc/net/netstat` |
| `time-sync.txt` | UTC time, `timedatectl`, `chronyc tracking` / `sources -v` (or `ntpq -p`) |
| `pressure-start.txt` / `pressure-end.txt` | PSI stall time for cpu, memory, io (`/proc/pressure/*`; RHEL kernels need `psi=1` on the kernel cmdline) |
| `buddyinfo-start.txt` / `buddyinfo-end.txt` | Free-page fragmentation (`/proc/buddyinfo`) |
| `slabinfo-start.txt` / `slabinfo-end.txt` | Kernel slab usage (`/proc/slabinfo`, root) |
| `sysctl.txt` | `sysctl -a` (incl. `vm.dirty_*`, `kernel.hung_task_*`) |
| `scsi-devices.txt` | `lsscsi -g` / `lsscsi -t` (or `/proc/scsi/scsi`) |
| `scsi-stats-start.txt` / `scsi-stats-end.txt` | Tape drive I/O stats (`/sys/class/scsi_tape/stN/stats`) and per-SCSI-device request/done/error/timeout counts |
| `crash_ls.txt` | Inventory of `/var/crash` crashdumps (`find /var/crash -ls`) |
| `samcli.txt` | `samcli scheduler`, `samcli scheduler -d`, `samcli catalog`, `samcli catalog pool` |
| `fc-stats-start.txt` / `fc-stats-end.txt` | FC host statistics from `/sys/class/fc_host/` (raw, hex) |
| `nfsd-stats-start.txt` / `nfsd-stats-end.txt` | `/proc/net/rpc/nfsd` NFS server op counts, nfsd thread count and `pool_stats`, with a timestamp |
| `nfsd-clients.txt` | Connected NFSv4 clients (`/proc/fs/nfsd/clients/*/info`), `exportfs -v` |
| `sys_block_settings.csv` | Block device queue settings (max_sectors_kb, nr_requests, scheduler, etc.) |
| `device-hierarchy.txt` | lsblk, mdadm, dmsetup, multipath topology |
| `ps-auxf.txt` / `top.txt` | Running processes |
| `process-info.txt` | scoutamd threads, I/O counters, status, file descriptors |
| `scoutfs-statfs.txt` | `scoutfs statfs -p` for every scoutfs mount |
| `dmesg.log` | Kernel message buffer |
| `dstate-stacks.txt` | Kernel stacks of every task in D state, read from `/proc` (root) |
| `task-stacks.txt` | Kernel stack, state and wait channel of every task, read from `/proc` (root; a few MB) |
| `sysrq-w.log` | Kernel stack traces of blocked (D state) tasks |
| `sysrq-t.log` / `sysrq-l.log` | Kernel stack traces (all tasks, and running tasks per CPU). sysrq-t goes through the kernel log buffer and keeps only part of a large node's tasks; `task-stacks.txt` has them all. Each dump is cut from the kernel log at a marker, so the log is no longer cleared and the sosreport's copy keeps its history. |
| `scoutamd-threads/` | Kernel stacks, syscalls, memory maps, FDs for scoutamd threads |

### Continuous collectors (run for duration)

| File | Interval |
|---|---|
| `vmstat.log` | 1s |
| `iostat.log` | 1s (extended stats) |
| `sar-paging.log` | 1s |
| `iotop.log` | 1s (if available) |
| `turbostat.log` | 1s (if available) |
| `hang-samples/tNNNN/` | Every 10s: debugfs `server_locks`, `client_locks`, `messages`, `connections`, `server_lock_stats` per filesystem, `dstate-stacks.txt`, `ss.txt` (`ss -tnpie`). `NNNN` is seconds into the run. |
| `perf-top.log.gz` | 5s `perf record` samples, top 50 symbols per sample (if enabled) |
| `scoutfs-trace.gz` | Continuous from start to end of the capture, capped by `--trace-max-mb` (unless `--no-trace`); trace-cmd output in `trace-cmd.log` |

### ScoutAM pprof (if responding on ports 6060-6062)

| File | When |
|---|---|
| `pprof/heap-PORT.txt` | Once at start |
| `pprof/block-PORT.txt` | Once at start |
| `pprof/mutex-PORT.txt` | Once at start |
| `pprof/goroutine-PORT-NNN.txt` | Every 10s |
| `pprof/scheduler.prof` | If `--profile-scheduler` (scheduler node only) |

### Computed deltas (end of run)

| File | Description |
|---|---|
| `vmstat-delta.txt` | Key page cache metrics (refaults, reclaim, faults, dirty, writeback) |
| `scoutfs-counters-delta.txt` | Non-zero ScoutFS counter changes, per filesystem |
| `fc-stats-delta.txt` | Non-zero FC host statistic changes, decoded from hex; unsupported stats (`0xffffffffffffffff`) skipped, 32-bit counter wraps corrected and marked |
| `nfsd-stats-delta.txt` | Per-op NFS server deltas and rates (v3 and v4), sorted by count, plus the COMMIT:WRITE ratio |
| `net-counters-delta.txt` | Non-zero TCP/IP counter changes (retransmits, drops, resets) |
| `scsi-stats-delta.txt` | Non-zero tape and SCSI device counter changes |

### Optional

| File | Description |
|---|---|
| `sosreport-*.tar.xz` | Full SOS system report (skip with `--no-sos`) |
| `sos-output.txt` | Output of the `sos report` run |

### Collection log

| File | Description |
|---|---|
| `steps.log` | Start/end time, exit status, and duration of each collection step, plus free disk space. `rc=124` means the step was abandoned. |
| `hung-commands.txt` | Commands abandoned after their time limit (usually stuck in D state on a hung node). Only present if something hung. |

## Hung nodes

Every collection step runs with a time limit. A command stuck in uninterruptible (D) sleep can't be killed, so instead of waiting on it the script abandons it, logs it to `hung-commands.txt`, and moves on. The capture always finishes and produces a tarball; check `steps.log` to see which steps completed.

## Disk space

On a busy node the ScoutFS trace alone can write hundreds of MB per second (31 GB in about two minutes on one 96-CPU node), so the capture limits its own disk use:

- The trace is capped with trace-cmd's per-CPU `-m` limit at `--trace-max-mb` (default 1/4 of free space, at most 4 GB). Past the cap the oldest events are dropped, so the trace keeps the end of the capture. Each CPU has its own share, so on a busy many-CPU node the CPUs' traces start at different times; leaving out the highest-volume events (the default; `--trace-all` keeps them) makes the same cap cover more of the capture without using more disk.
- A background watchdog checks free space every 2s from the start of the run. If free space, less what trace-cmd needs to merge its per-CPU files, drops below 1 GB, it stops the trace early so the merge still fits.
- Once space is low, perf sampling, the continuous collectors, hang samples and the sosreport are stopped or skipped. `steps.log` records when and why.

## Output

The script creates a timestamped directory and a corresponding `.tar.gz` tarball:

```
/var/tmp/triage-HOSTNAME-20260123-143022/
/var/tmp/triage-HOSTNAME-20260123-143022.tar.gz
```

If any utilities were missing, the script warns at the start and again after the tarball is created, with the `dnf install` command to fix it. The list is also saved in `missing-utils.txt` in the capture.

Press `Ctrl+C` to stop collection early -- end snapshots and the tarball are still generated via the cleanup trap.

## Analysis Tips

- **Cache thrashing:** Check `vmstat-delta.txt` for high `workingset_refault_file` values.
- **Reclaim pressure:** Look at `pgscan_kswapd` / `pgsteal_kswapd` in the vmstat delta.
- **I/O bottlenecks:** Review `iostat.log` for high await/util on tape or backing devices.
- **Fencing / quorum:** `journal/scoutfs-fenced*.log.gz` and the other `scout*` unit logs; `journal/*prev-boot*` if the node was fenced and rebooted.
- **Network:** `net-counters-delta.txt` for TCP retransmits; `ethtool -S` in `network-*.txt` for NIC drops and errors.
- **Cross-node timing:** check `time-sync.txt` on each node before lining up logs.
- **Tape errors:** `scsi-stats-delta.txt` for `ioerr_cnt` / `iotmo_cnt` changes.
- **FC issues:** `fc-stats-delta.txt` shows link failures, CRC errors, and credit stalls.
- **NFS-driven commits:** `nfsd-stats-delta.txt` ends with the COMMIT:WRITE ratio. Each NFS COMMIT is an fsync that can force a ScoutFS transaction commit; compare with `trans_commit_fsync` in `scoutfs-counters-delta.txt`. A ratio well above 1 means clients are sending far more COMMITs than writes, and every writer then waits on commits. Stable (FILE_SYNC) WRITEs are fsynced by nfsd too but count only as WRITEs (a client flushing a file that fits in one WRITE sends it stable instead of following it with a COMMIT), so a high `trans_commit_fsync` with few COMMITs points at stable writes: `sync` mounts, `O_SYNC`/`O_DIRECT` writers, or small fsynced files.
- **ScoutFS hangs:** Start with `dstate-stacks.txt` / `sysrq-w.log` for blocked tasks and the debugfs `server_locks` / `client_locks` files for lock state. Compare across `hang-samples/`: the same tasks waiting on the same locks in every sample is a deadlock; changing state is slow progress. A `Send-Q` in `hang-samples/*/ss.txt` that never drains points at the network. `steps.log` and `hung-commands.txt` show which collection steps blocked.
- **ScoutAM hangs:** Goroutine dumps in `pprof/` show where Go threads are blocked. Kernel stacks in `scoutamd-threads/stacks.txt` show where kernel threads are stuck.
- **Scheduler state:** `samcli.txt` shows current scheduler and catalog state at time of capture.
