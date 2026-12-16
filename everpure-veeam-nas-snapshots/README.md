# Everpure NAS backup from snapshot for Veeam Backup & Replication 13.1 and 13.2

One PowerShell 7 code base that lets a Veeam file backup job or file-to-tape job read
FlashArray File and FlashBlade shares (SMB and NFS) from storage snapshots instead of the live
share. It runs unchanged on a Windows backup server and on the Veeam Software Appliance, needs no
array SDK module, and needs very little configuration: the arrays are listed once, and a job's
configuration names only the job. Its shares, the array behind each share and the managed
directory or file system to snapshot are worked out at run time.

> **Disclaimer.** These are community example scripts. They are provided as is and are not
> supported by Everpure or by the author. Read them, test them in a lab, and adapt them to your
> environment before relying on them. See the [LICENSE](../LICENSE) and [NOTICE](../NOTICE).

### Why this much code for a pre and post script?

Yes, it is a lot. A first version of such a script takes a snapshot and sets a path in about
twenty lines, and works on the day it is written. Most of the rest exists because the simple
version backs up the wrong data without anyone noticing. Veeam only warns when a pre-job script
fails and then runs the job anyway. A pre phase that half fails can therefore leave a share on
last week's snapshot or on the live data while the job reports success. A cloned job can destroy
the original's snapshots, and a share added to the job later is backed up live until someone edits
the script. Each of those cases happened in the lab or follows from documented Veeam behaviour,
and each one became a check, a fail-safe or a test. If you only need the twenty-line version for
one share on one array, write that and keep it; this is the version for jobs that should keep
working unattended.

## How it works

A Veeam file backup or file-to-tape job runs the **pre** phase before it starts and the
**post** phase after it finishes.

```
pre   0. job guard: a session of the bound job (Veeam.JobId) must be running, else stop
      1. open Veeam, read the job's shares, resolve each in the inventory (a miss stops here)
      2. map each share to the array that owns its address, then to its managed directory /
         file system
      3. create ONE snapshot per source, tagged and timestamped
      4. point every share at <share>/.snapshot/<name>, failover off, mode StorageSnapshot
      5. sweep snapshots with the tag older than Snapshot.KeepFor (all earlier ones by default),
         also on sources of shares that have left the job; save the state of the run
      a share that fails in steps 1 to 4 (not in the inventory, no array, no snapshot, no
      repoint) gets Behaviour.OnFailure alone; the other shares go on (FailSafeScope Share)
post  job guard, point every share at a non-existent path (disarm), then destroy the
      snapshots with the tag older than Snapshot.KeepFor (optional, highly recommended)
verify check secrets, Veeam, the bound job and its shares, the mapping to arrays and sources;
      change nothing
```

**Shares, arrays and the state file.** With `Veeam.JobId` set, the job's objects are the share
list. A sub-folder or single-file object belongs to its share, and an object that is no SMB share
or NFS export (an S3 bucket, a Windows server path) is reported and backed up as Veeam reads it.
Each share's host (an IP address, or a name resolved through DNS) is matched against the file
interfaces of the arrays in `arrays.jsonc`: on FlashArray the enabled interfaces with the `file`
service, on FlashBlade those with the `data` service. The array that owns the address serves the
share. `Shares` entries in the job configuration are only needed to override that for one share
(`Array`, `Source`). After each run the scripts save `<profile>.state.json`, so the next run asks
the arrays that served the shares last time first. If a share leaves the job, they keep cleaning
up the tagged snapshots on its source until none is left. An array that cannot be reached is a
warning while every share still maps to another array, and an error when a share has no array
left. Without `Veeam.JobId`, or with the REST backend, which cannot list job objects, `Shares` is
the share list as in 1.0.0.

**Fleets.** An API token logs in only on the array it was created on. Arrays in an Everpure
fleet can instead be reached through one member: an `arrays.jsonc` entry with `"Type": "Fleet"`
names that member's endpoint and token, and every member of the same product is then used like
an array of its own, under the name Purity gives it (`FA02`). Every call to a member carries
`context_names`, and every answer must name that member. An answer for another array or none is
refused, so a call can never act on the wrong array. A fleet cannot reach the other product
(FlashBlades in a fleet of FlashArrays need their own entry), and a member with its own entry
uses that entry. Give FlashBlades a plain entry each for now: Purity//FB 4.8 does not take
`context_names` on `network-interfaces`, which discovery reads, so a fleet entry through a
FlashBlade finds no interfaces and its shares get the fail-safe path.

**ActiveCluster for File.** A realm VIP of a synchronously replicated pod is listed on both
arrays of the pair. The array that reports itself `online` for the VIP serves the share; the
`available` standby is not used, not even when the last run used it. After a failover the next
run follows the VIP to the other array.

**Why the fail-safe.** Veeam only warns when a pre-job script fails and runs the job anyway.
Without the sentinel a failed run would leave the shares pointing at the previous snapshot or
at the live share, and the job would report success on stale data. A path that cannot be read
turns that into a visible failure. Veeam reports `Cannot find a storage snapshot at the specified
path, and failover to direct backup from the file share is disabled`.

**Only what failed, fails.** A failure is contained to the smallest part it concerns. A share
whose array is unreachable or that cannot be mapped, all shares of a source whose snapshot
failed, or a share that could not be repointed get the fail-safe path on their own. Every other
share still backs up from its snapshot, and the run exits 11 with warnings naming the failed
shares. Only what concerns every share stops the whole run: Veeam, the job guard, reading the
job. `Behaviour.FailSafeScope: "Job"` restores the 1.0.0 behaviour, where any failure puts every
share on the fail-safe path, for jobs whose shares must come from one point in time or not at all.

**Snapshot or fail, or a live fallback.** `Behaviour.OnFailure` decides what a share that cannot
be backed up from a fresh snapshot gets. `"FailSafe"` (default) is the unreadable path with
failover off: the backup of that share fails. `"LiveFallback"` is opt-in: the same path with
Veeam's failover to direct backup on, so Veeam backs up the live share. Any backup beats none,
but a live backup is not crash-consistent, and Veeam itself does not say so: on 13.1.1.18 the
share's task ends with Success and no warning of its own. Only the pre-job script's exit code
11 (the job ends with a Warning) and its log ("LIVE FALLBACK for N share(s)", the share list at
the end of the pre phase) show which shares were read live. `"None"` leaves the share as it is
(`FailSafePath: false` in 1.0.0). The post phase disarms the shares the same way.

A file-to-tape job on 13.2 first compares the live share with its last tape run. A share that
has not changed since then is skipped and reported as Success with 0 files, even on the
fail-safe path, because there is nothing new to write. A share that has changed fails as
described above, and nothing is read from the live share in either case.

**Why the post phase disarms the shares.** The fail-safe needs a working Veeam connection, so a
pre phase that fails before it gets that far (Veeam unreachable, credentials expired, script
killed by Veeam's timeout) cannot apply it. The post phase therefore points every share at a
non-existent path as soon as the job has finished. A next run whose pre phase fails early then
fails visibly too, instead of reading the last snapshot again and reporting success on stale
data. That matters most with a `Snapshot.KeepFor` duration, which keeps the last snapshot on
purpose.

**Why `EnsureProcessingMode` is on by default.** The snapshot path only matters when the share
is in the mode the console calls "Backup from a storage snapshot at the following path". The
scripts set that mode on every repoint so the setup is correct even when a share was added in
Direct mode.

**Retention (`Snapshot.KeepFor`) and the optional post phase.** One setting decides how long
snapshots stay. With the default `none` the post phase destroys the run's snapshots when the job
ends, and the pre phase sweeps whatever an earlier run left behind. With a duration such as `7d`
both phases destroy only snapshots older than that, so a week of backups stays browsable under
`.snapshot` on the share, at the cost of the space those snapshots hold on the array. FlashArray
snapshots additionally carry an expiry of `KeepFor` plus seven days as a backstop for the day the
scripts never run again; FlashBlade has no per-snapshot expiry, so only the two phases clean up
there. `KeepFor` is at most `358d`, so that backstop fits the FlashArray's 365-day limit. The post
phase is optional but highly recommended. Without it a snapshot stays until the next pre phase,
which costs one run's worth of changes in array space, and the shares stay pointed at a snapshot
that exists between runs, so the disarm described above never happens.

**Job guard (`Veeam.JobId`).** Veeam gives a job script no hint which job started it. A cloned
job inherits the script command lines and would repoint this job's shares and destroy its
snapshots. With `Veeam.JobId` set, which the generator fills in, the pre and post phases first
check that a session of exactly that job is active. That is always the case when Veeam itself
runs the script, and never when a clone or another job does, so the phase stops before
changing anything. File backup jobs and file-to-tape jobs are both recognised. A `-WhatIf` dry
run only warns. For a manual run outside a job session add `-NoJobGuard`; the job is still read
for its shares. The guard cannot tell a clone apart from the original while both run at the
same time.

### Retries and cancelled jobs

Veeam runs the pre-job script once per job run, not again for an automatic retry, and runs the
post-job script only after the last retry. A share that failed in the first attempt is therefore
retried against the snapshot the first attempt created, and the post phase cleans up once at the
end (verified on 13.1.1.18).

A job that an operator stops is different. Veeam does not run the post-job script for a stopped
session (its log says "Error running post-job. File not found: pwsh.exe", which is misleading). <!-- style-check: ignore -->
The snapshots of that run stay on the arrays and the shares stay pointed at them until the next
pre phase, which creates fresh snapshots and sweeps anything older than `Snapshot.KeepFor`. To
clean up and disarm the shares immediately, run the post phase by hand under the same account
the job uses.

```powershell
pwsh -File .\Invoke-EverpureVeeamNasSnapshot.ps1 -Phase post -ConfigFile .\jobs\<job>.jsonc -NoJobGuard
```

## Platforms and backends

| | Windows backup server | Veeam Software Appliance |
| --- | --- | --- |
| Veeam access | `Veeam.Backup.PowerShell` cmdlets (`Backend: auto` picks it) | REST API on port 9419 |
| Status | **Working.** Tested as LOCAL SYSTEM on 13.1.1.18 and 13.2.0.193 | **Working from 13.2.** Tested on 13.2.0.193, where `Veeam.ApiVersion` `auto` uses REST revision 1.3-rev3 and the processing mode `ExternalSnapshot`. Builds before 13.2 map the REST processing mode to the wrong internal mode, so the job silently reads the live share (Veeam case #08288368, fixed in 13.2, [forum thread](https://forums.veeam.com/viewtopic.php?f=30&t=104809)). The REST backend refuses those builds; set `Veeam.AcknowledgeRestDefect` only to test. |
| Veeam identity | Implicit (job runs as the Veeam service, LOCAL SYSTEM). Optional `Veeam.User` + `Veeam.PasswordFile` if the implicit connection is refused | Local Veeam user flagged as service account, MFA off, `Veeam.User` + `Veeam.PasswordFile` required |
| Veeam address | `localhost` | FQDN or LAN address (loopback is firewalled for job scripts) |
| Secrets | DPAPI LocalMachine + ACL restricted to SYSTEM and Administrators | Plain file, mode 0640, group `veeam-grp-data` |
| Job script setting | Command line with arguments, or a generated wrapper | Generated wrapper only (no arguments, no environment) |
| Logs | `<install>\log\<job>-<timestamp>-<phase>.log` | `/var/lib/veeam/scripts/sandbox/everpure-veeam-nas/log/`, writable for the job and for manual runs over SSH |

Arrays are always reached through Purity REST 2.x with an API token. FlashArray and FlashBlade
are detected automatically.

## Files

| File | Purpose |
| --- | --- |
| `Invoke-EverpureVeeamNasSnapshot.ps1` | Entry point: `-Phase pre\|post\|verify -ConfigFile <file> [-WhatIf] [-NoJobGuard]` |
| `EverpureVeeamNas.psd1`, `EverpureVeeamNas.psm1` + `lib/` | Module: manifest with the version, then configuration, secrets, logging, HTTP, Veeam adapter (PowerShell and REST backends), Purity client (FlashArray and FlashBlade), discovery (shares, mapping, state), orchestration |
| `arrays.sample.jsonc` | Annotated arrays file; the generator copies it to `jobs/arrays.jsonc` once, for all jobs |
| `config.sample.jsonc` | Annotated job configuration; the generator writes one per job |
| `New-EverpureVeeamJobScripts.ps1` | Writes `jobs/<job>.jsonc`, the `<job>-pre.ps1` / `<job>-post.ps1` wrappers and, the first time, `jobs/arrays.jsonc` |
| `state/` (created at run time) | `<job>.state.json` per job: the shares, arrays and sources of the last run. No secrets; deleting it is harmless |
| `Protect-EverpureVeeamSecret.ps1` | Stores an API token or the Veeam password in a protected file and verifies it |
| `tests/` | Test suite, runs anywhere: `pwsh -NoProfile -File tests/Invoke-Tests.ps1` |
| `CHANGELOG.md` | What changed in each release |

## Installation (Windows backup server)

1. Install PowerShell 7 if needed. Copy this folder to the backup server, for example
   `C:\01_SCRIPTS\everpure-veeam-nas`.
2. Create the job files with `.\New-EverpureVeeamJobScripts.ps1 -Job <job>`. On the backup
   server it looks the file backup or file-to-tape job up and writes its ID to `Veeam.JobId`.
   If no job or more than one has that name, it stops and writes nothing; pass `-JobId`, which
   is checked against the server too (elsewhere, `-JobId` is taken as is and the verify phase
   checks it). The job configuration needs no editing.
3. Add each FlashArray and FlashBlade once, with its API token, from an **elevated** PowerShell
   (Run as administrator):
   `.\Protect-EverpureVeeamSecret.ps1 -Array <name> -Endpoint <management address>`. It adds the
   array to `jobs\arrays.jsonc` (token file `jobs\secrets\<name>.token`), prompts for the token,
   stores it and logs in to the array to prove it works (`-NoVerify` skips that). That file
   serves every job in the folder, and nothing in it names a share; editing it by hand works
   too. Later, `-Array <name>` alone replaces a token, and `-Array * -VerifyOnly` tests them
   all. The helper creates the token file with an ACL for SYSTEM and Administrators only. In a non-elevated
   session UAC filters your Administrators membership, so you could write the file but not read
   it back; the helper therefore refuses such a session before it asks for the secret and writes
   nothing. The token needs the `storage_admin` role (create and destroy snapshots, read
   exports and network interfaces).
4. Run `pwsh -NoProfile -File .\Invoke-EverpureVeeamNasSnapshot.ps1 -Phase verify -ConfigFile .\jobs\<job>.jsonc`
   and fix whatever it reports. It lists every share of the job with the array and source it
   maps to. Repeat under the Veeam service account to prove it can read the
   secrets with `psexec -s pwsh -NoProfile -File ... -Phase verify ...`.
5. Dry run with `-Phase pre -ConfigFile ... -WhatIf`, which prints every snapshot it would create
   and every share it would repoint.
6. In the job's Advanced > Scripts settings, set the pre-job script to
   `pwsh.exe -NoProfile -ExecutionPolicy Bypass -File "C:\01_SCRIPTS\everpure-veeam-nas\Invoke-EverpureVeeamNasSnapshot.ps1" -Phase pre -ConfigFile "C:\01_SCRIPTS\everpure-veeam-nas\jobs\<job>.jsonc"`
   and the same with `-Phase post` as the post-job script. Run the job and check the share
   task log; a failing sentinel test (point a share at a wrong path by hand) proves the mode.

## Installation (Veeam Software Appliance)

Needs Veeam 13.2 or later. Generate the job files on a workstation, upload the
folder to `/var/lib/veeam/scripts` through the console's Files node, store the tokens with
`Protect-EverpureVeeamSecret.ps1` over SSH (mode 0640, group `veeam-grp-data`), set
`Veeam.Server` to the appliance FQDN and `Veeam.User`/`Veeam.PasswordFile`, list the shares in
`Shares` (the REST backend cannot read them from the job), and select
`jobs/<job>-pre.ps1` and `jobs/<job>-post.ps1` in the job dialog. Root is not needed for the
verification there. The account that writes the file owns it and mode 0640 lets the owner read
it back. Only the `chgrp veeam-grp-data` step needs root or membership in that group; the helper
warns when it could not set the group, and without it the sandbox account cannot read the file.

Leave `Veeam.ApiVersion` at `auto`. The appliance accepts the storage snapshot mode through REST
only from revision 1.3-rev3, and a configuration that pins an older revision is refused on 13.2,
because the old value `StorageSnapshot` still makes the job read the live share.

The job scripts run as `veeam-usr-scriptexecutor` in a sandbox, a verify over SSH runs as your
own account. Whichever runs first creates the log and state folders under
`/var/lib/veeam/scripts/sandbox/everpure-veeam-nas` so that the other can write them too. Folders
left by version 1.1.0 or earlier belong to one account only; the next job run repairs them, and a
manual run that cannot write them stops with a message that names the folder and the fix.

## Snapshot naming

| | FlashArray File | FlashBlade |
| --- | --- | --- |
| API call | `client_name=<Tag>`, `suffix=<timestamp>` | `suffix=<Tag>-<timestamp>` |
| Array object | `<dir>.veeam-files.20261020T081500Z` | `<fs>.veeam-files-20261020T081500Z` |
| Share path | `.snapshot/veeam-files.20261020T081500Z` | `.snapshot/<fs>.veeam-files-20261020T081500Z` |

The examples are for a configuration file `jobs/files.jsonc`. The timestamp is UTC. FlashBlade
rejects dots in a suffix, hence the hyphen. The post phase and the sweep recognise snapshots by
the tag and timestamp pattern only, so every job needs its own tag. The default, `veeam-` plus
the configuration file name reduced to letters, digits and `-`, gives each job one; set
`Snapshot.Tag` only to keep the names of an existing setup, never to the tag of another job on
the same source. FlashBlade has no per-snapshot expiry; its leftovers are
removed by the sweep. There is no migration from the legacy `Veeam.Backup<timestamp>` names of
the earlier FlashArray-only scripts; clean those up manually.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | success |
| 1 | configuration or usage error, nothing touched |
| 2 | Veeam authentication or connectivity |
| 3 | share resolution or update |
| 4 | array authentication or connectivity |
| 5 | snapshot create or destroy |
| 6 | partial success: pre set the backup up but the sweep had failures, or post cleaned up but could not disarm every share |
| 10 | failure, `Behaviour.OnFailure` applied to every share |
| 11 | partial: some shares back up from snapshots; the others failed and got `Behaviour.OnFailure` (see the warnings) |

Veeam treats every non-zero code as a warning and runs the job; the codes are for operators and
for the job log, the sentinel path is what protects the backup.

## Security notes

* Tokens and passwords never appear in the configuration, in a command line or in a log. They
  are unwrapped only at the call site.
* DPAPI at LocalMachine scope means any account that can read the file can decrypt it. The ACL
  is the boundary; the helper restricts it to SYSTEM and Administrators. That is also why
  `Protect-EverpureVeeamSecret.ps1` must run elevated on Windows. A non-elevated session carries
  a UAC-filtered token in which the Administrators group is deny-only, so it could write the
  file but not read it back. The helper refuses it before writing anything.
* On the appliance nothing host-unique is visible inside the script sandbox, so a key file
  beside the secret would protect nothing. File permissions are the boundary there too.
* **TLS.** `skip` accepts any certificate (the default, both products ship self-signed ones),
  `system` uses the trust store, `thumbprint:<SHA-1 or SHA-256>` pins one certificate. With
  `skip` anyone on the management network who can intercept the connection gets the array API
  token, which can destroy snapshots. Pin it: `Protect-EverpureVeeamSecret.ps1 -Array <name>` (or
  with `-VerifyOnly`) prints the array's SHA-256 certificate hash to put into that array's `Tls`
  in `arrays.jsonc`, and the verify phase warns for every endpoint still on `skip`.

## Versioning

The scripts follow [Semantic Versioning](https://semver.org) (MAJOR.MINOR.PATCH). MAJOR
changes need action on the backup server, such as a configuration key that was renamed or a
different command line in the Veeam job. MINOR adds behaviour while existing configurations
keep working. PATCH fixes bugs. The version is declared once, as `ModuleVersion` in
`EverpureVeeamNas.psd1`; every run prints it as the first line of the plan ("Script version")
so a transcript always shows which release produced it, and `Get-EvpVersion` returns it to a
session that imported the module. [CHANGELOG.md](CHANGELOG.md) lists every release.

## Tests

`pwsh -NoProfile -File tests/Invoke-Tests.ps1` runs a syntax check, the unit suite, the
integration suite (HTTP replaced by a scripted responder shaped like the lab arrays and the
Veeam REST API, Veeam cmdlets replaced by a stub module) and PSScriptAnalyzer when installed.
No array and no Veeam server are needed. The DPAPI round trip only runs on Windows.
