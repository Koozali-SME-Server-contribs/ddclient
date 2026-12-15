# ddclient 4.0.0 spec audit — SME11

**Package:** `ddclient-4.0.0-2.el8.sme.noarch` (spec `Version: 4.0.0`, `Release: 2%{?dist}`)  
**System examined:** `sme11final1` (SME Server 11, EL8-based)  
**Files audited:** `ddclient.spec` [1], `ddclient.conf.in` (upstream 4.0.0) [2], `ddclient.service` (Source2) [3], `ddclient-tmpfiles.conf` (Source5) [4], plus live system evidence (`grep`, `rpm -qf`, `ls -ldZ`, `systemctl cat`) from the target box.  
**SME overlay in play:** `/usr/lib/systemd/system/ddclient.service.d/50koozali.conf` (from `smeserver-ddclient-11.1.0-1.el8.sme.noarch`), `/etc/ddclient/ddclient.conf` (also `smeserver-ddclient`).

* * *

## Executive verdict

**The spec is not fit for purpose as written for ddclient 4.0.0.**

1.  The headline `sed` in `%prep` is a **silent no-op** in 4.0.0: upstream replaced the literal pid path with a build-system placeholder `@runstatedir@`, the spec bypasses the build system entirely, and nothing substitutes the placeholder. It ships verbatim in `/etc/ddclient.conf`.
    
2.  There are now **four different pid paths** depending on which layer you ask, and the one that actually wins on SME (`-pid /var/run/ddclient.pid` from the Koozali drop-in) points at a file directly in `/run` that the unprivileged `ddclient` user cannot create.
    
3.  The RPM ships `/etc/ddclient.conf`, but its own service (and the SME drop-in) run with `-file /etc/ddclient/ddclient.conf` — a nested path this RPM does not ship. On SME this works only because a different package (`smeserver-ddclient`) provides that file.
    
4.  Permissions on the cache and on the RPM config are **correct on the live system today** (cache dir `0700`, cache file and config `0600`, all `ddclient:ddclient`), but the mechanisms guaranteeing them are indirect/fragile. Permissions on the _live_ SME config `/etc/ddclient/ddclient.conf` could not be verified from the evidence supplied — see checklist.
    

The service can appear to work despite all of this because it is `Type=forking` with no `PIDFile=`, so systemd tracks the main PID via cgroups, masking the broken pid file.

* * *

## Evidence from the live system (`sme11final1`)

```text
$ grep -nE 'pid|cache' /etc/ddclient.conf
31:pid=@runstatedir@/ddclient.pid  # record PID in file.

$ rpm -qf /etc/ddclient.conf /etc/ddclient/ddclient.conf /var/cache/ddclient/ddclient.cache
ddclient-4.0.0-2.el8.sme.noarch
smeserver-ddclient-11.1.0-1.el8.sme.noarch
ddclient-4.0.0-2.el8.sme.noarch

$ ls -ldZ /var/cache/ddclient /run/ddclient /etc/ddclient.conf
-rw------- 1 ddclient ddclient ? 12032 Sep 26  2025 /etc/ddclient.conf
drwxr-xr-x 2 ddclient ddclient ?    40 Dec 14 06:29 /run/ddclient
drwx------ 2 ddclient ddclient ?    28 Dec 14 06:29 /var/cache/ddclient

$ ls -l /var/cache/ddclient/ddclient.cache /run/ddclient/ddclient.pid
ls: cannot access '/run/ddclient/ddclient.pid': No such file or directory
-rw------- 1 ddclient ddclient 133 Dec 14 08:24 /var/cache/ddclient/ddclient.cache
```

Effective unit (`systemctl cat ddclient`) = base unit [3] overridden by `50koozali.conf`, ending with:

```ini
ExecStartPre=
ExecStartPre=/bin/touch /var/cache/ddclient/ddclient.cache
ExecStart=
ExecStart=/usr/sbin/ddclient -file /etc/ddclient/ddclient.conf -nodebug -noverbose -quiet -syslog -pid /var/run/ddclient.pid
```

* * *

## 1. The `%prep` sed is dead in 4.0.0

Spec `%prep` [1]:

```spec
# Move pid file location for running as non-root.
sed -e 's|/var/run/ddclient.pid|%{rundir}/%{name}.pid|' -i ddclient.conf.in
# Send less mail by default, eg. not on every shutdown.
sed -e 's|^mail=|#mail=|' -i ddclient.conf.in
# Backwards compatibility from pre-3.6.6-1
sed -e 's|/etc/ddclient/|%{_sysconfdir}/|' -i %{name}.in
```

With `%{rundir} = %{_localstatedir}/run/ddclient` [1], the first sed was intended to produce `pid=/var/run/ddclient/ddclient.pid` (i.e. `/run/ddclient/ddclient.pid` via the `/var/run -> /run` symlink) — a pid file inside a `ddclient`-owned subdirectory, writable by the unprivileged daemon user, instead of directly in root-owned `/run`.
**Why it no longer fires:** upstream 4.0.0's `ddclient.conf.in` contains, at line 31 [2]:

```text
pid=@runstatedir@/ddclient.pid  # record PID in file.
```

`@runstatedir@` is a Meson/configure substitution variable. This spec's `%build` is `#nothing to do` and `%install` copies the `.in` templates essentially raw [1], so nothing ever substitutes it. The installed `/etc/ddclient.conf:31` is byte-identical to upstream — proof the sed matched nothing. Corroboration: upstream `ddclient.conf.in` is 12031 bytes; the installed config is 12032 bytes — exactly +1 for the `#` added by the _second_ sed.
Other sed observations:

*   `sed -i` exits 0 when nothing matches; there is no `grep` assertion and no `%check`, so this failure was completely silent at build time.
    
*   The anchored replacement (below) is also safer than the original substring replacement: a commented `#pid=...` line would have been rewritten but left commented.
    
*   The `mail=` sed **does** still work: upstream ships `mail=root` uncommented at column 0 [2], so it becomes `#mail=root`. (`mail-failure=root` is intentionally untouched.)
    
*   The third sed (`/etc/ddclient/` → `%{_sysconfdir}/` in `ddclient.in`) targets a literal string that may likewise have been replaced by a placeholder (e.g. `@sysconfdir@/...`) in 4.0.0's templating. **Check the installed script:**
    
    ```bash
    grep -nE '@[a-z_]+@' /usr/sbin/ddclient
    ```
    
    Any `@runstatedir@` / `@localstatedir@` / `@sysconfdir@` defaults in the script are currently literal too — masked on SME only because the service/drop-in pass explicit `-file`/`-pid` options. Manual CLI runs without those options are broken.
    
*   There is **no** `cache=` **line anywhere in** `ddclient.conf.in` (the grep above found only the pid line). Cache location therefore comes from the script's built-in default, which the spec never seds — it merely happens to match `/var/cache/ddclient/ddclient.cache` today.
    
*   Root cause: upstream 4.0.0 changed its build/templating. A spec that bypasses the build system and hand-seds two known strings cannot survive that. The long-term fix is to run upstream's build in `%build` (see §6).
    

* * *

## 2. Four pid paths, none consistent

| Layer | pid path | Source |
| --- | --- | --- |
| Spec intent (sed target, `%post` mkdir, `%files` ghost dir) | `/var/run/ddclient/ddclient.pid` → `/run/ddclient/ddclient.pid` | [1] |
| Upstream 4.0.0 template | `@runstatedir@/ddclient.pid` — shipped literal, unusable | [2] |
| Base RPM service | no `-pid` option — falls back to config file | [3] |
| SME drop-in `50koozali.conf` (effective unit) | `-pid /var/run/ddclient.pid` → `/run/ddclient.pid` | live `systemctl cat` |

Consequences:

*   **The drop-in wins.** Effective pid file: `/run/ddclient.pid`, directly in `/run`. `/run` is root-owned `0755`; the service runs as `User=ddclient` / `Group=ddclient` [3], so creating that file fails with EACCES. (If a manual root run ever creates `/run/ddclient.pid` root-owned `0644`, the daemon user then cannot overwrite it either.)
    
*   **The tmpfiles directory is unused:** `d /var/run/ddclient 0755 ddclient ddclient -` [4] correctly creates `/run/ddclient` `ddclient`-owned (confirmed by `ls -ld`), but nothing writes into it — the directory is empty on the live system.
    
*   Neither placeholder path works if the RPM config is used without `-pid`: `@runstatedir@/ddclient.pid` is relative to the process cwd (`/` under systemd), and the daemon user cannot create an `@runstatedir@` directory in `/` either.
    
*   Impact is masked by `Type=forking` + no `PIDFile=` [3]: systemd finds the main PID from the cgroup, so the service can show `active` with no pid file at all. But anything relying on the pid file — NetworkManager dispatcher, admin scripts, duplicate-instance protection — is broken. Verify with:
    
    ```bash
    ls -l /run/ddclient.pid
    journalctl -u ddclient --no-pager | grep -i pid
    systemctl status ddclient
    ```
    

* * *

## 3. Config-file mismatch: shipped ≠ read

*   This RPM installs `/etc/ddclient.conf` (`-m 600` in `%install`, `%attr(600,ddclient,ddclient) %config(noreplace)` in `%files`) [1]. On the live system it is currently an essentially untouched upstream template (12032 bytes, placeholder pid, no real credentials).
    
*   The service — base unit [3] and SME drop-in alike — runs with `-file /etc/ddclient/ddclient.conf`. That nested file is **not shipped by this RPM**; `rpm -qf` shows it belongs to `smeserver-ddclient`.
    
*   Therefore:
    *   On SME it works by inter-package accident. The ddclient RPM's own service + config are internally inconsistent: on a non-SME system, `-file /etc/ddclient/ddclient.conf` fails immediately because only `/etc/ddclient.conf` exists.
        
    *   The spec declares no dependency that guarantees the SME file's existence, ownership, or permissions.
        
    *   An admin (or panel) editing `/etc/ddclient.conf` — the file this RPM manages and preserves with `%config(noreplace)` — changes nothing the service actually reads. Two "the config file" locations is an operational trap.
        
    *   The third `%prep` sed [1] was precisely meant to align the script's built-in config path with the flat `/etc/ddclient.conf`; whether it still matches anything in 4.0.0's `ddclient.in` is unverified (see §1 checklist).
        

**Decision required:** pick one canonical config path. Either the generic RPM service uses `/etc/ddclient.conf` and the SME drop-in alone overrides `-file` to the nested SME path, or this RPM ships the nested path. Not both, silently.

* * *

## 4. Permissions assessment

| Path | Required | Observed / specified | Assessment |
| --- | --- | --- | --- |
| `/etc/ddclient.conf` (RPM, currently unused by service) | `0600 ddclient:ddclient` (contains passwords) | `-rw------- ddclient ddclient` [1] | ✅ Correct — but it's the wrong/unused file on SME (see §3). |
| `/etc/ddclient/ddclient.conf` (SME live config) | Readable by `ddclient` user; **not** world-readable: `ddclient:ddclient 0600` or `root:ddclient 0640` | **Unknown** — not in the evidence supplied; owned by `smeserver-ddclient` | ⚠️ Must check. `root:root 0644` (template default) would expose credentials world-readable; `root:root 0600` would make the daemon unable to read its own config. Run `ls -l /etc/ddclient/ddclient.conf`. |
| `/var/cache/ddclient` | `0700 ddclient:ddclient` | `drwx------ ddclient ddclient` [1] | ✅ Correct. |
| `/var/cache/ddclient/ddclient.cache` | `0600 ddclient:ddclient` | `-rw------- ddclient ddclient`, owned by RPM (`%ghost` + `%attr(0600,...)`) [1] | ✅ Correct today, ⚠️ fragile mechanism (see §5). |
| `/run/ddclient` | `0755 ddclient:ddclient` (pid file inside; pid itself not secret) | `drwxr-xr-x ddclient ddclient`, created by tmpfiles [4] and `%post` mkdir/chown [1] | ✅ Correct — but currently unused/empty (see §2). `0755` (rather than `0700`) keeps the pid readable by monitoring/NM tooling; acceptable. |
| `/etc/sysconfig/ddclient`, rwtab, NM dispatcher | — | `0644 root:root` per `%install`/`%files` [1] | Normal for these; contents are not in this spec (separate Sources) — not audited here. |

Notes:

*   In `%install` the cache file is `touch`ed with no `chmod`/`chown` [1]; the `0600 ddclient:ddclient` in `%files` is `%ghost`, i.e. not in the payload — rpm creates it with the `%attr` values at install. That worked here, but it is indirect.
    
*   `%post` only does `mkdir -p %{rundir}` + `chown` on **first install** (`$1 == 1`), with no `chmod`, and does nothing at all for the cache dir/file [1]. A pre-existing wrongly-owned cache is never repaired by an upgrade.
    
*   The `?` in `ls -ldZ` output indicates no SELinux labels are being reported on this box; no conclusion about contexts can be drawn from this evidence.
    

* * *

## 5. Cache-file mechanism is fragile despite correct current perms

Guarantee chain today: rpm ghost creation (`0600`) + `ExecStartPre=/bin/touch /var/cache/ddclient/ddclient.cache` [3] (reset and re-added by the SME drop-in).
Failure modes:

1.  **Cache deleted → recreated** `0644`**.** `touch` by user `ddclient` under umask `022` creates `ddclient`-owned `0644`. The `0700` parent directory still blocks other users, but the intended `0600` is lost.
    
2.  **Cache root-owned → service won't start.** If a manual root run creates `/var/cache/ddclient/ddclient.cache` root-owned, the `ExecStartPre` `touch` as `ddclient` fails, and a failing `ExecStartPre` prevents the unit from starting at all.
    
3.  **No repair path.** Neither `%post` [1] nor tmpfiles [4] (which only creates the run dir) fixes ownership/mode of an existing cache file. tmpfiles `f` lines likewise only create-if-missing; an explicit `z` line is needed to adjust existing files.
    

Also note there is no `cache=` in the shipped config (§1), so the cache path itself relies on the script default matching the path all this machinery touches.

* * *

## 6. Recommended fix — one canonical pid path everywhere

Canonical choice (least change, matches spec intent and tmpfiles): **pid =** `/run/ddclient/ddclient.pid` (written in configs as `/var/run/ddclient/ddclient.pid` or `/run/ddclient/ddclient.pid` — equivalent via symlink; use `/run/...` in new material).

### 6.1 `ddclient.spec` `%prep` — replace any pid line, then assert

```spec
%prep
%setup -q
sed -E -i \
  -e "s|^#?[[:space:]]*pid=.*|pid=%{rundir}/%{name}.pid|" \
  -e "s|^#?[[:space:]]*cache=.*|cache=%{cachedir}/%{name}.cache|" \
  -e 's|^mail=|#mail=|' \
  ddclient.conf.in
grep -Fqx 'pid=%{rundir}/%{name}.pid' ddclient.conf.in
! grep -qE '@[a-z_]+@' ddclient.conf.in
```

(The `cache=` replacement is a no-op on the current template, which has no cache line — add the line to the shipped config if the script default is not to be trusted, and assert similarly. Fail-the-build is the point: never again ship a placeholder silently.)

### 6.2 `ddclient.service` [3] and SME drop-in `50koozali.conf`

*   Remove `-pid /var/run/ddclient.pid` from the drop-in (or change to `-pid /run/ddclient/ddclient.pid`). Prefer specifying pid in **exactly one** place — the config — not config + command line disagreeing.
    
*   Align `-file` with the config this package ships (generic unit: `-file /etc/ddclient.conf`; SME-specific nested path only in the SME drop-in), per the decision in §3.
    
*   Remove `ExecStartPre=/bin/touch ...cache` [3]; let tmpfiles (below) own cache creation. If `touch` is retained during transition, prefix with `-` (`ExecStartPre=-/bin/touch ...`) so a foreign-owned cache cannot block startup — but fix ownership properly instead.
    
*   Optional modern alternative to tmpfiles for the run dir: `RuntimeDirectory=ddclient` + `RuntimeDirectoryMode=0755` in the unit. Tmpfiles (below) alone is sufficient and simpler.
    

### 6.3 `ddclient-tmpfiles.conf` [4]

Current file contains only the run-dir line. Recommended:

```text
d /var/run/ddclient 0755 ddclient ddclient -
d /var/cache/ddclient 0700 ddclient ddclient -
f /var/cache/ddclient/ddclient.cache 0600 ddclient ddclient -
z /var/cache/ddclient/ddclient.cache 0600 ddclient ddclient -
```

`d` lines also adjust an existing directory's mode/owner at boot; `z` adjusts the cache file if it already exists with wrong perms.

### 6.4 SME config template (`/etc/ddclient/ddclient.conf`, `smeserver-ddclient`)

Emit explicit settings regardless of template defaults, and generate the file with correct perms:

```text
pid=/run/ddclient/ddclient.pid
cache=/var/cache/ddclient/ddclient.cache
```

Mode `0600` owner `ddclient:ddclient` (or `0640 root:ddclient`) — never world-readable, always daemon-readable.

### 6.5 `ddclient.spec` `%post` — repair on every install/upgrade

```spec
%post
%systemd_post %{name}.service
mkdir -p %{cachedir} %{rundir}
chown %{name}:%{name} %{cachedir} %{rundir}
chmod 0700 %{cachedir}
chmod 0755 %{rundir}
touch %{cachedir}/%{name}.cache
chown %{name}:%{name} %{cachedir}/%{name}.cache
chmod 0600 %{cachedir}/%{name}.cache
```

(`touch` on an existing cache updates mtime only; it does not truncate content. Safe on upgrades.)

### 6.6 Longer term

Run upstream 4.0.0's actual build system in `%build`/`%install` (Meson `configure_file` substitution of `@runstatedir@` etc., with runstatedir pointed at the writable `ddclient` subdirectory), instead of bypassing it and hand-sedding strings that upstream can rename at will. Keep the placeholder `grep` assertion in `%prep` as a safety net either way.

* * *

## 7. Verification checklist (run on `sme11final1`)

```bash
# Live config perms (the one real unknown):
ls -l /etc/ddclient/ddclient.conf
grep -nE '^(pid|cache)=' /etc/ddclient/ddclient.conf

# Unsubstituted placeholders in the installed script:
grep -nE '@[a-z_]+@' /usr/sbin/ddclient

# Effective pid path and whether it can be written:
ls -l /run/ddclient.pid /run/ddclient/ 2>&1
journalctl -u ddclient --no-pager | grep -i pid
systemctl status ddclient

# Who owns the overlay that overrides the unit:
rpm -qf /usr/lib/systemd/system/ddclient.service.d/50koozali.conf

# After rebuild/reinstall with the fix:
grep -nE '^(pid|cache)=' /etc/ddclient.conf
rpm -V ddclient
ls -ld /var/cache/ddclient /run/ddclient
ls -l /var/cache/ddclient/ddclient.cache /run/ddclient/ddclient.pid
```

Expected after fix: `pid=/var/run/ddclient/ddclient.pid` (or `/run/...`) in the effective config, no `@...@` anywhere in `/usr/sbin/ddclient` or the shipped config, `/run/ddclient/ddclient.pid` present and `ddclient`-owned while the service runs, cache `0600` and config `0600` (daemon-readable, not world-readable) at _both_ candidate config paths — with only one of them actually referenced by the service.

* * *

## Sources

*   [1] `ddclient.spec` — `ddclient-4.0.0-2.el8.sme` (globals, `%prep` seds, `%install`, `%post`, `%files` incl. `%attr`/`%ghost` entries, changelog incl. SME `-file` service change).
    
*   [2] `ddclient.conf.in` — upstream 4.0.0 template; line 31 `pid=@runstatedir@/ddclient.pid`; `mail=root` uncommented; no `cache=` line; `@runstatedir@` is the only `@...@` placeholder in the file.
    
*   [3] `ddclient.service` — Source2: `User=ddclient`, `Type=forking`, `ExecStartPre=touch` cache, `ExecStart=... -file /etc/ddclient/ddclient.conf -debug -verbose -noquiet -syslog` (no `-pid`).
    
*   [4] `ddclient-tmpfiles.conf` — Source5: single line `d /var/run/ddclient 0755 ddclient ddclient -`.
    
*   Live-system evidence quoted in §“Evidence” (`grep`/`rpm -qf`/`ls`/`systemctl cat` output from `sme11final1`), including SME drop-in `/usr/lib/systemd/system/ddclient.service.d/50koozali.conf` effecting `-pid /var/run/ddclient.pid` and `-file /etc/ddclient/ddclient.conf`.
    

_Not audited (not supplied):_ `ddclient.in` _script body,_ `ddclient.sysconfig`_,_ `ddclient.rwtab`_,_ `ddclient.NetworkManager` _dispatcher, SME template fragments generating_ `/etc/ddclient/ddclient.conf` _and_ `50koozali.conf`_. Items depending on those are flagged as checks above rather than asserted._