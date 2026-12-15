# ddclient — Koozali RPM packaging

This is **not** the upstream ddclient source repo. It is the `smecontribs` packaging repo for SME11/contribs11 (EL8, `noarch`). Upstream code exists only inside `ddclient-4.0.0.tar.gz` (Git LFS, see `.gitattributes`) — extract it to inspect, but make packaging changes in the spec/side files here, not by editing inside the tarball. `README.md` is a stub that says it cannot be relied on; trust `ddclient.spec` + the audit below instead.

## Build system

- The root `Makefile` is a shim: it locates `Makefile.common` in `../common` (sibling checkout of `smecontribs/common`), else tries a legacy CVS checkout. If `make` fails there, fix the sibling checkout — don't rewrite the root `Makefile`. Dist/target defines (`.el8.sme`, `sme 11`, …) come from `../common/branches` + `../common/current`.
- Always `make showinfo` first: on `master` the default `TARGET` is derived (currently `contribs11`), not guessed. Override explicitly, e.g. `make build TARGET=sme11` or `make build sme11`.
- Focused verification, cheapest first:
  - `make prep` — `rpmbuild -bp` only (runs `%prep` seds; creates an extracted `ddclient-4.0.0/` tree in the repo root, untracked — clean up after).
  - `make check` — builds an srpm and preps for all arches. **It does not run upstream tests**: the spec has no `%check` and `%build` is empty, so upstream's `t/*.pl` suite is never exercised here.
  - `make srpm`, then `make local` (`rpmbuild -ba`) or `make mockbuild` (mock `smeserver-11-x86_64-base`; `--resultdir` is `./<version>-<release>.el8.sme/` — the underscored `4_0_0-2_el8_sme/` in the tree is sanitized external-builder output, also disposable).
  - `make lint` — `rpmlint` on srpm+binary; needs `make srpm` + a local binary build first.
- Release order matters: bump `Version`/`Release` + add a top `%changelog` entry in `ddclient.spec`, replace the tarball, `make tag` (creates/pushes the annotated git tag koji needs), verify with `make mockbuild`, then `make scratch-build` (koji scratch) before `make build` (real koji). `build`/`scratch-build` fail via `build-check` if the tag for the current `Version-Release` is missing. `make commit` uses the first changelog entry as the commit message.
- `contriborbase` (contents: `contribs10`) is not referenced by `Makefile.common` or the spec — don't infer the current target from it; use `make showinfo`.

## Layout

- `ddclient.spec` — `Source0` is the upstream tarball; `Source1–5` are the side files in the repo root, installed in `%install` and listed in `%files`: `ddclient.rwtab` → `/etc/rwtab.d/`, `ddclient.service` → `%{_unitdir}`, `ddclient.sysconfig` → `/etc/sysconfig/`, `ddclient.NetworkManager` → `%{_prefix}/lib/NetworkManager/dispatcher.d/50-ddclient`, `ddclient-tmpfiles.conf` → `%{_tmpfilesdir}`. Adding a `Source` means touching all three places.
- `%build` does nothing and `%install` copies the raw upstream templates: `ddclient.in` → `/usr/sbin/ddclient`, `ddclient.conf.in` → `/etc/ddclient.conf` (`0600`, `%config(noreplace)`). Upstream's autotools `configure` substitution is bypassed entirely — this is the root cause of the placeholder bug below.
- `AutoReq: no` — Perl dependencies are hand-listed `Requires:` in the spec (`Data::Validate::IP`, `Digest::SHA1`, `IO::Socket::INET6/SSL`, `JSON::PP`). Re-check them on every upstream bump.
- Preserve the `%files` permission invariants when editing: config `0600 ddclient:ddclient`, `%{cachedir}` `0700`, cache file `0600` (`%ghost`), `%{rundir}` ghost dir. The daemon runs as the `ddclient` system user created in `%pre`; config holds credentials, cache/pid paths must be writable by that user.

## Known unfixed issues — read the audit first

`ddclient 4.0.0 spec audit — SME11 (ddclient-4.0.0-2.el8.sme).md` in the repo root (currently untracked) documents these defects — **fixed in ddclient 4.0.0-3 / smeserver-ddclient 11.1.0-2**; the audit is retained as rationale, and the items below describe the fixed state:

1. **Dead `%prep` pid sed (fixed in 4.0.0-3).** Upstream 4.0.0 `ddclient.conf.in:31` is `pid=@runstatedir@/ddclient.pid`; the old spec sed for the literal `/var/run/ddclient.pid` matched nothing and `sed -i` exited 0, shipping the placeholder. `%prep` now uses anchored `pid=`/`cache=` replacements plus `grep -Fqx`/`! grep '@[a-z_]+@'` assertions (audit §6.1) — verify with `make prep`. (The `mail=` sed still works; the `/etc/ddclient/` sed on `ddclient.in` no-ops but harmlessly — the script's `subst_var()` falls back to `/etc/ddclient`, `/var/cache/ddclient`, `curl`. Long-term per audit §6.6: run upstream's build system.)
2. **Shipped config ≠ read config (resolved).** This RPM ships `/etc/ddclient.conf` and its base unit now reads that flat path; on SME the `smeserver-ddclient` drop-in overrides `-file` to the nested `/etc/ddclient/ddclient.conf` it generates — that nested path is SME-canonical, don't flip SME to flat. On a live SME box, `systemctl cat ddclient` — not this repo's `.service` — is the effective unit.
3. **Pid path (canonicalised in 4.0.0-3 / SME 11.1.0-2, `/run` form in 4.0.0-4).** Single canonical pid `/run/ddclient/ddclient.pid`, set only in the (generated/shipped) config — no `-pid` on any command line. Use `/run/...` (`%{_rundir}`), never `/var/run/...`: the alias is not available everywhere. Previously four inconsistent paths existed, and `/run/ddclient.pid` (directly in root-owned `/run`) was unwritable by the `ddclient` user; the unit is `Type=forking` with no `PIDFile=`, which masked the failure.
4. **Cache perms (fixed in 4.0.0-3).** `%post` now repairs cache/rundir ownership+modes on every install/upgrade, tmpfiles owns cache creation (`d`/`f`/`z` lines), and neither unit keeps the `ExecStartPre=touch` cache line (fatal on a root-owned cache, `0644` under a normal umask). `smeserver-ddclient` no longer re-declares cache ownership in its genfilelist.
5. **`ddclient.sysconfig` is inert:** `DDCLIENT_OPTIONS="-daemon 300"` is loaded via `EnvironmentFile` but `ExecStart` never references it. Daemonising on SME comes from `daemon=300` in the effective config, not from sysconfig.

## Cross-package: `smeserver-ddclient` (`../smeserver-ddclient`)

The SME-side counterparts of the fixes above live there; the two specs must land together:

- **Canonical path decision:** nested `/etc/ddclient/ddclient.conf` is SME-canonical (its templates, `templates.metadata`, `createlinks`, and genfilelist all assume it) — so this RPM's base unit should use flat `/etc/ddclient.conf` for generic installs and let the SME drop-in override `-file` to the nested path. Don't flip SME to the flat path.
- **Canonical pid:** `/run/ddclient/ddclient.pid` everywhere (ddclient-owned dir from this package's tmpfiles; matches the NetworkManager dispatcher). SME 11.1.0-2 aligned its `10Headers` + `20Service` template + static drop-in to this, with pid only in the config (superseding 11.1.0-1's alignment to `/run/ddclient.pid` in root-owned `/run`).
- **SME drops the redundant bits:** remove `-pid` from the drop-in `ExecStart` (pid only in `10Headers`, plus add explicit `cache=/var/cache/ddclient/ddclient.cache` there), drop the `ExecStartPre=touch` cache line (this package's tmpfiles/`%post` should own cache creation), and remove the cache dir/file from its spec `%install` genfilelist (currently `0700/0640 root:ddclient`, conflicting with this package's `0700/0600 ddclient:ddclient`). The generated config is `0640 ddclient:ddclient` in both `templates.metadata` and the genfilelist (changed from `root:ddclient` in smeserver-ddclient 11.1.0-4, matching this package's flat config ownership).
- **Coordination:** `smeserver-ddclient.spec` requires `ddclient >= 4.0.0-4` (11.1.0-3), so build/tag that ddclient release on koji before/with it. No panel/controller/DB changes needed — `createlinks` already wires both generated files to the update/domain events.

## Pending work

- **Switch to upstream's build process** (replace empty `%build`/raw `.in` copies/hand seds with `%configure` + `%make_install`): full resume details, trial results, required spec changes, `%check` BuildRequires, and the agreed baseline-vs-switched mockbuild comparison plan are in **`UPSTREAM-BUILD-SWITCH.md`** (repo root). Not yet implemented; koji tagging of 4.0.0-4 / smeserver-ddclient 11.1.0-3 is also still pending.

## Upstream bump checklist

1. Replace `ddclient-<ver>.tar.gz` (keep the `Source0` basename; it's the Git-LFS-tracked file — verify with `tar tzf`, not a pointer stub), bump `Version`, reset `Release`, add a `%changelog` entry with a weekday-consistent date.
2. Extract the new tarball somewhere scratch and re-verify every `%prep` sed still matches, check for new `@placeholder@`s in `ddclient.in`/`ddclient.conf.in`, new Perl `Requires`, and new/renamed `sample-*`/`README*` files referenced in `%doc`/`%files`.
3. `make mockbuild`, then inspect the built RPM payload (e.g. unpack/`rpm2cpio`) and `grep -nE '@[a-z_]+@'` on the installed `/usr/sbin/ddclient` and config — a clean build does not prove the placeholders are gone.

## Verifying on a target SME box

```bash
systemctl cat ddclient
grep -nE '^(pid|cache)=' /etc/ddclient/ddclient.conf
grep -nE '@[a-z_]+@' /usr/sbin/ddclient
ls -ld /var/cache/ddclient /run/ddclient; ls -l /var/cache/ddclient/ddclient.cache
rpm -qf /etc/ddclient.conf /etc/ddclient/ddclient.conf   # which package really owns the live config
```

## Housekeeping

- `*.rpm` and `*.log` are gitignored; srpms/mock output dirs in the tree are build artifacts — never commit them.
- There is no CI, lint, or test config in this repo beyond the `Makefile.common` targets above.
