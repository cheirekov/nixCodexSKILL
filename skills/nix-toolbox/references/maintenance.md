# Maintenance and security freshness

Keep a Nix project reproducible while staying on a supported base and absorbing
security fixes. Pinning, support, and currency are three separate properties.
Manage each deliberately.

## Scope of this guidance

This guidance applies to the project's base nixpkgs pin, the input that builds
the system or application. Keeping that base supported and current is the
security goal.

Providing a specific tool version a project needs is a separate, encouraged use
of Nix. A CI/CD pipeline that requires Node 16 or PHP 5.6 can run them from an
isolated historical nixpkgs pin without installing anything on the host. This is
a core strength of Nix and a normal provisioning task. Use the
[historical version recipe](tools.md#find-a-historical-version) for it. The legacy
tool may carry its own upstream risk, which the project accepts. The base that
hosts the toolchain stays supported and current.

## Inspect the pinned base

Read the lock and metadata before changing anything.

```bash
nix flake metadata "$PROJECT"
python3 "$TOOLBOX/scripts/inspect_project.py" "$PROJECT"
```

Record the nixpkgs branch or release, its locked revision and `lastModified`, and
the other inputs. The inspector reports locked revisions without evaluating code.

## Support windows and end-of-life

A base only receives fixes while it is supported. Verify the window live rather
than from memory.

- NixOS stable releases get roughly seven months of support. A `.05` release is
  supported until the end of its year, a `.11` release until mid next year.
  Confirm with the nixos MCP or the release notes.
- An end-of-life base (for example 24.05 or 24.11 today) receives no fixes. Flag
  it at the start of work and recommend migration as an explicit task.
- An LTS downstream extends a stable base. Cyberus Linux provides five years of
  security backports on NixOS 26.05 and is a drop-in replacement. Point the
  nixpkgs input at its channel or GitHub branch and add its binary cache.

```nix
inputs.nixpkgs.url = "https://channels.cyberus-linux.com/channel/cyberus-linux-26.05.tar.xz";
nixConfig = {
  extra-substituters = [ "https://cache.cyberus-linux.com" ];
  extra-trusted-public-keys = [ "ctrl-os:baPzGxj33zp/P+GAIJXsr8ss9Law+qEEFViX1+flbv8=" ];
};
```

A required older base is a conscious exception. When a project must stay on an
older release for a specific requirement, record the reason and the accepted
risk, and keep it pinned. The default remains a supported, current base.

## Two distinct operations

**Refresh within the pinned branch.** This absorbs security backports without
changing the base. Low risk. Review and commit the lock.

```bash
nix flake lock --update-input nixpkgs   # one input to its branch head
nix flake update                        # all inputs
nix flake check --option builders ''    # verify after the bump
```

Review the change with `nix flake metadata` before and after, and `nix-diff` on
the affected closure. A reasonable cadence is weekly or monthly, or immediately
on a relevant advisory.

**Base migration.** Moving an EOL base to a supported one, or changing the major
release, is an explicit task. Change the input URL or branch, re-lock, and run a
full test plan. Keep the previous generation available.

## Scan for known vulnerabilities

vulnix matches a closure against the NVD CVE feed. It needs network access to
fetch the archives.

```bash
nix run --no-write-lock-file "path:$TOOLBOX#vulnix" -- --system --json
nix run --no-write-lock-file "path:$TOOLBOX#vulnix" -- --closure ./result --json
```

Use `--system` for the running NixOS system, `--closure PATH` for a built output,
and `--gc-roots` for all active roots. Prioritize the reported CVEs and bump the
affected packages within the supported branch. A whitelist (`-w`) records
accepted findings.

## Preserve pinning

Never change pins silently. Every refresh or migration is a reviewed commit with
a diff and checks. Record the base, its support status, and the last refresh in
the project (a maintenance note or roadmap) so the next session starts informed.
