# Pending: switch ddclient spec to upstream build process

Resume notes saved 2026-12-14. No part of this switch has been implemented yet.
Read together with `AGENTS.md` and the audit file
`ddclient 4.0.0 spec audit — SME11 (ddclient-4.0.0-2.el8.sme).md` (repo root).

## Current state (all pushed to origin/master)

- `ddclient` repo: `0543ee5` = **4.0.0-4** (pid placeholder fixed, `/run` path,
  `%post`/tmpfiles repair, flat base-unit `-file`); `ad97646` added `AGENTS.md`.
  No koji tag exists yet for 4.0.0-3/-4 (latest tags: `4_0_0-2_el8_sme`).
- `../smeserver-ddclient` repo: `25c3134` = **11.1.0-3** (requires
  `ddclient >= 4.0.0-4`; canonical `pid=/run/ddclient/ddclient.pid` + `cache=`
  in `10Headers`, no `-pid`/touch in drop-in, cache ownership removed from its
  genfilelist). Prior: `b059c9c` (11.1.0-1), `95ed552` (11.1.0-2). Untagged.
- Still pending independently: `make tag` + koji builds, ddclient first, then
  smeserver-ddclient (its `Requires` needs the new ddclient in the buildroot).
- Canonical paths now: pid `/run/ddclient/ddclient.pid` (never `/var/run/...`);
  generic config `/etc/ddclient.conf`, SME nested `/etc/ddclient/ddclient.conf`
  via drop-in `-file` override.

## Goal

Replace the spec's bypass of upstream's build (`%build` empty, raw copies of
`ddclient.in`/`ddclient.conf.in`, hand seds in `%prep`) with upstream's own
autotools build, so `@confdir@`/`@localstatedir@`/`@runstatedir@`/`@CURL@`
substitution is done by the build instead of fragile seds (audit §1/§6.6).

## Trial already done (host build, NOT mock — scratch in /tmp, may not persist)

Tarball ships pre-generated `configure`/`Makefile.in`/`aclocal.m4`; `configure.ac`
has no C-compiler checks. Working invocation:

```
./configure --prefix=/usr --bindir=/usr/sbin --sysconfdir=/etc \
  --localstatedir=/var --runstatedir=/run/ddclient --with-confdir=/etc
make && make install DESTDIR=<scratch>
```

Result payload (exactly these files): `/usr/sbin/ddclient` (0755),
`/etc/ddclient.conf` (0644 — spec `%files` `%attr(600,…)` must still apply),
`/var/cache/ddclient/` dir (from `install-data-local`). Generated
`ddclient.conf:31` = `pid=/run/ddclient/ddclient.pid`; generated script has
`subst_var('/etc',…)`, `subst_var('/var',…)`, `subst_var('/usr/bin/curl',…)`,
shebang `#!/usr/bin/perl`.

`make check` trial: TOTAL 620, PASS 602, SKIP 2, FAIL 0, **ERROR 16 — all**
`Can't locate HTTP/Daemon.pm` (Fake::HTTPD protocol tests);
`Test::MockModule` missing only caused a graceful SKIP of `t/write_recap.pl`.

## Required spec changes (ddclient.spec only, unless noted)

1. **BuildRequires**: add `make`, `curl` (configure hard-fails without it —
   and it is NOT in the mock base chroot list), `findutils`, `perl-interpreter`
   (or `perl`). No compiler/autoconf/automake unless a patch ever touches
   `configure.ac`/`Makefile.am` (then autoreconf; `AX_*` macros are in
   `build-aux/m4`).
2. **`%build`**: `%configure` plus overrides — `--bindir=%{_sbindir}`
   (else `/usr/bin`, breaking service/drop-in `ExecStart`),
   `--runstatedir=%{_rundir}/%{name}` (else `${localstatedir}/run` = `/var/run`),
   `--with-confdir=%{_sysconfdir}` (else nested `/etc/ddclient/ddclient.conf`,
   which file-conflicts with smeserver-ddclient's genfilelist ownership).
   `%configure` already supplies prefix/sysconfdir/localstatedir. Then `make`.
   Move the `mail=` comment-out sed here, applied to the *generated*
   `ddclient.conf`, with a grep assertion.
3. **`%install`**: replace the two manual `.in` installs with `%make_install`;
   keep `Source1–5` installs and cache/run dir mkdir+touch. `%files` unchanged
   (bindir/confdir overrides keep `/usr/sbin/ddclient` + `/etc/ddclient.conf`).
4. **`%prep`**: drop pid/cache seds, their assertions, and the third
   `ddclient.in` sed (superseded by confdir substitution). Keep assertions in
   `%build`, but note: naive `! grep '@[a-z_]+@'` on the generated *script*
   false-positives on the `subst_var` comment/regex — assert on the generated
   conf (no `@runstatedir@`) and on specific substituted values in the script.
5. **Runtime**: add `Requires: curl` (generated script embeds `/usr/bin/curl`;
   previously PATH fallback). Existing hand-listed Perl `Requires` stay
   (`AutoReq: no`); configure only checks core modules at build time.
6. **Release**: since 4.0.0-4 is pushed but untagged/unbuilt, either fold the
   switch into 4.0.0-4 (add a changelog bullet) or bump to 4.0.0-5 — decide at
   implementation time. `smeserver-ddclient` should need **no** change
   (`Requires: ddclient >= 4.0.0-4` already satisfied; drop-in `-file` explicit).

## Optional: `%check`

Upstream suite is local fake-HTTPD tests, no external network. To pass in mock:
minimum `perl-HTTP-Daemon` (fixes all 16 trial ERRORs); for full coverage add
`perl-Test-MockModule`, `perl-HTTP-Daemon-SSL` (confirm EPEL8/sme11-buildroot
availability first — if absent its tests SKIP, don't gate on it),
`perl-HTTP-Message`, `perl-Test-TCP`, `perl-Test-Warnings`, `perl-URI`,
`perl-JSON-PP` — all as **BuildRequires only**. Configure warns (not fails) if
`HTTP::Daemon < 6.12`. The mock base (`/etc/mock/smeserver-11-x86_64-base.cfg`)
already installs `make`, `findutils`, `perl-interpreter`, `perl-devel` in the
chroot and enables an EPEL8 repo, but NOT `curl`.

## Agreed verification plan (baseline → switch → compare)

1. `make mockbuild` at current HEAD (4.0.0-4) **before** changes; save the
   `.noarch.rpm` outside the tree (e.g. `/tmp/opencode/ddclient-baseline/`).
   (In-tree `4_0_0-2_el8_sme/` and root `.src.rpm` are stale 4.0.0-2 artifacts.)
2. Implement the switch, mockbuild again.
3. Compare: `rpm -qlp`, `rpm -qp --requires`, payload `diff -r` — expect only
   intended substitution deltas (script confdir/curl values, conf `pid=`/`mail=`,
   shebang), identical paths/modes/ownership after `%attr`.
4. Co-install test with smeserver-ddclient (no file conflicts); on a target box
   `systemctl cat ddclient` still shows nested `-file`, pid file appears at
   `/run/ddclient/ddclient.pid` owned by `ddclient`.
