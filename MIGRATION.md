# Switch from go-motd to rust-motd

[rust-motd](https://github.com/calmcacil/rust-motd) replaces the Go CLI on
**Linux amd64 and arm64**. It uses the same `motd` command and JSON settings.
Go's `motd self-update` and `apt upgrade` cannot switch projects. Rust has its
own version numbers, signing keys and packages.

**macOS and Windows:** there is no Rust build for these platforms. The
[last Go release](https://github.com/thewildhive/go-motd/releases/tag/v3.3.0)
is unsupported. If you retire the CLI, remove its invocation from your login
profile before removing the executable.

## Before switching

Run `type -a motd` and `motd -v` in Bash. Record the executable and any
absolute path used in your login hook. Back up your settings privately:
`~/.config/motd/config.json`, `/opt/motd/config.json` or your custom
`-config` file may contain credentials. Keep a verified copy of the current
binary or Debian package for rollback.

If possible, [verify a standalone Rust release](https://github.com/calmcacil/rust-motd/blob/main/docs/INSTALL.md#verify-a-release)
in a separate directory first. Use its full path to run `check-config` and
`-no-color` as your usual user. Compare the report with the Go version.

## Debian and Ubuntu

1. Check `dpkg-query -W go-motd` and `dpkg-query -S /usr/bin/motd`.
   Both packages install `/usr/bin/motd` and cannot coexist. Stop if another
   package or an unmanaged file owns that path. If you only installed a
   standalone binary, see the next section.
2. Disable the old APT source **even if you postpone migration**. The signed
   index expires 30 days after its last refresh. Find the matching entries:

   ```sh
   grep -nF 'thewildhive.github.io/go-motd' /etc/apt/sources.list /etc/apt/sources.list.d/*.list /etc/apt/sources.list.d/*.sources 2>/dev/null
   ```

   If the original setup created a dedicated `go-motd.sources` file, disable it:

   ```sh
   sudo mv -n /etc/apt/sources.list.d/go-motd.sources /etc/apt/sources.list.d/go-motd.sources.disabled
   ```

   For a shared file, disable only the Go entry. Run `sudo apt-get update`
   and confirm the old source is gone. Never bypass signature or expiry checks.
3. Follow the [Rust APT setup](https://github.com/calmcacil/rust-motd/blob/main/docs/INSTALL.md#apt-repository)
   through the key fingerprint and `apt-cache policy` checks. Confirm a
   `rust-motd` candidate from `https://calmcacil.github.io/rust-motd/` **before**
   removing Go. Do not reuse the Go signing key.
4. With your rollback package saved, review the proposed removals. Remove Go
   without purging, then install Rust:

   ```sh
   sudo apt-get remove go-motd
   sudo apt-get --no-remove install rust-motd
   ```

   If Go was already absent, skip the removal. The CLI works without the
   optional agent and drive-health packages. Use APT for future updates.
   Retire `/etc/apt/keyrings/go-motd.gpg` once no source references it.

## Standalone Linux binary

Follow the [local executable migration steps](https://github.com/calmcacil/rust-motd/blob/main/docs/INSTALL.md#migrate-a-local-executable)
from a trusted Rust checkout. Verify the old file and its backup before running
the installer with `--migrate`. Never overwrite a package-owned binary.
For a separate user install, point your login hook at the verified Rust binary.

## Verify or roll back

Run these as your normal user. Pass the same `-config` path as your login
hook if you use a custom file.

```sh
hash -r
type -a motd
motd -v
motd check-config
motd -no-color
```

Confirm the next login runs Rust. An old `/usr/local/bin/motd` can shadow
`/usr/bin/motd`. Check the resolved path before changing any files.

If the switch fails, [roll back](https://github.com/calmcacil/rust-motd/blob/main/docs/INSTALL.md#roll-back)
using the saved standalone executable, or remove `rust-motd` and reinstall
your verified Go package from disk. Restore the original login hook and any
changed settings. Leave the retired Go APT source disabled.
