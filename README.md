# claude-nixos

A `shell.nix` that makes Claude Code's official installer work on NixOS.

The official installer (`curl -fsSL claude.ai/install.sh | bash`) drops a
prebuilt Linux binary into `~/.local/bin/claude`. NixOS doesn't follow the
[Filesystem Hierarchy Standard](https://nixos.wiki/wiki/Packaging/Binaries)
so the binary's hardcoded dynamic linker path (`/lib64/ld-linux-x86-64.so.2`)
doesn't exist, and the binary refuses to run with some variant of:

```
Could not start dynamically linked executable
NixOS cannot run dynamically linked executables intended for generic
linux environments out of the box.
```

This repo provides a `nix-shell` environment that runs the official installer
and adds a version-selecting wrapper. The upstream binary remains unmodified;
system-wide `nix-ld` supplies its expected dynamic linker.

## Prerequisites

This shell relies on [nix-ld](https://github.com/nix-community/nix-ld) to resolve
Claude Code's hardcoded `/lib64/ld-linux-x86-64.so.2` interpreter. No `patchelf`
happens here. The binary runs unmodified, so `nix-ld` has to be enabled
system-wide before this shell will work.

Add to `/etc/nixos/configuration.nix`:

```nix
programs.nix-ld.enable = true;
```

Then rebuild:

```bash
sudo nixos-rebuild switch
```

Verify it's active:

```bash
echo $NIX_LD
# should print a /nix/store/...-ld-linux-x86-64.so.2 path
```

If Claude Code fails later with a missing shared library (rather than the
"could not start dynamically linked executable" error), you'll also need to
extend the libraries nix-ld exposes, e.g.:

```nix
programs.nix-ld.libraries = with pkgs; [
  stdenv.cc.cc
  zlib
  openssl
  curl
  sqlite
  xz
];
```

then `sudo nixos-rebuild switch` again.

This is a one-time, system-level step. It isn't something `shell.nix` can set up
on its own, since providing `/lib64/ld-linux-x86-64.so.2` requires a system
rebuild, not just an unprivileged `nix-shell`.

## Usage

```bash
git clone https://github.com/ducks/claude-nixos
cd claude-nixos
nix-shell
```

Five helpers become available in the shell:

| Command | What it does |
|---|---|
| `install_claude_fixed` | Install the latest release and create the wrapper |
| `install_claude_fixed 2.1.217` | Install a specific version and create the wrapper |
| `install_claude_fixed stable` | Install the stable channel and create the wrapper |
| `update_claude_fixed` | Install the latest release and refresh the wrapper |
| `fix_installed_claude` | Restore pristine version binaries and create the wrapper |
| `install_claude_wrapper` | Create only the version-selecting wrapper |
| `redownload_pristine` | Replace installed version binaries with upstream copies |

After `install_claude_fixed`, `claude --version` should work from any shell.

## How it works

The shell runs Anthropic's official installer without modifying it. Installed
versions remain under `~/.local/share/claude/versions` as upstream binaries.
`nix-ld` handles the hardcoded interpreter path when one of those binaries
starts.

`install_claude_wrapper` writes `~/.local/bin/claude`. The wrapper selects the
highest semantic version in the versions directory and replaces itself with
that binary. Set `CLAUDE_BIN_OVERRIDE` to an executable path when you need to
run a particular binary directly. The wrapper also preserves a caller-supplied
`argv[0]`, which Claude Code's bundled shell tools use for multicall dispatch.

Older releases of this repository patched downloaded binaries in place.
`fix_installed_claude` replaces those binaries with pristine upstream copies
before installing the wrapper.

## Caveats

- Enabling `nix-ld` is a system-wide NixOS configuration change.
- If Claude Code adds a shared-library dependency, add it to
  `programs.nix-ld.libraries` and rebuild NixOS.
- `redownload_pristine` currently downloads the `linux-x64` release and expects
  versioned files under `~/.local/share/claude/versions`.
- The wrapper intentionally follows Anthropic's version-directory layout. An
  upstream installation-layout change may require a corresponding update here.

## Related

- [NixOS Wiki: Packaging/Binaries](https://nixos.wiki/wiki/Packaging/Binaries)
- [nix-ld](https://github.com/nix-community/nix-ld) - provides the dynamic linker used here
- [Claude Code](https://docs.claude.com/en/docs/claude-code/setup) - the tool this is for
