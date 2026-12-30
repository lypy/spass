# spass

`spass` is a `pass`-style command-line password manager backed by Mozilla SOPS and `age`-encrypted YAML entries with Git tracking.

## Overview

The repository contains:

- `spass`: command-line interface for creating, reading, editing, generating, searching, renaming, copying, and removing SOPS-encrypted YAML entries.
- `spass.bash-completion`: Bash completion for subcommands, entry paths, and field names.
- `lypy-spass-sops`: optional SSH agent wrapper around `sops` that derives an ephemeral `age` key in RAM from an external seed helper module.
- `lypy-spass-serve`: socket-activated SSH server launcher for hosting a remote `spass` store with idle exit.
- `spass-import-recv`: bulk importer that reads plain-text entries on standard input, encrypts them to YAML with `sops`, and commits them to Git.

## Installation

Install the required runtime dependencies:

- `bash`
- `sops`
- `jq`
- `tree`
- `git`
- `python3` (for `lypy-spass-sops` and `lypy-spass-serve`)

Copy the executables into place (for example `/usr/local/bin` and `/usr/local/libexec`) and install `spass.bash-completion` into `/usr/share/bash-completion/completions/spass`.

Initialise a new store with one or more `age` public key recipients:

```sh
spass init <age-recipient...>
spass git init
```

The default store directory is `/var/lib/spass/store` and can be overridden with `SOPS_STORE_DIR`. Set `SPASS_SOPS_BIN` to use `sops` directly or a custom wrapper binary.

## Configuration

Optional environment variables and configuration files:

- `SPASS_DEFAULT_AGE_RECIPIENT` or `/etc/spass/expected-age-pubkey` (override path with `SPASS_AGE_RECIPIENT_FILE`): default `age` recipient for `spass init`, `lypy-spass-serve`, and `spass-import-recv`.
- `SPASS_GIT_NAME` and `SPASS_GIT_EMAIL`: default Git commit identity when unset in the store repository (defaults to `spass` and `spass@localhost`).
- `SPASS_EXPECTED_AGE_PUBKEY` and `SPASS_EXPECTED_AGE_PUBKEY_FILE` (default `/etc/spass/expected-age-pubkey`): expected derived `age` public key for `lypy-spass-sops`.
- `SPASS_SEED_DOMAIN` and `SPASS_SEED_DOMAIN_FILE` (default `/etc/spass/seed-domain`): domain label passed by `lypy-spass-sops` to the seed helper module (defaults to `spass`).
- `SPASS_SEED_FP` and `SPASS_SEED_FP_FILE` (default `/etc/spass/seed-key-fp`): expected SSH seed key fingerprint for `lypy-spass-sops` (file takes precedence when present).
- `SPASS_SEED_MODULE_DIR`: directory containing the seed helper module imported by `lypy-spass-sops` (defaults to `/usr/local/libexec`).
- `SPASS_REAL_SOPS`: path to the underlying `sops` binary invoked by `lypy-spass-sops` (defaults to `/usr/bin/sops`).
- `SPASS_STORE_UID` and `SPASS_STORE_GID`: numeric owner applied to the store directory by `lypy-spass-serve` (defaults to `1000`).

## Usage

Everyday commands mirror `pass`:

```sh
spass ls [subfolder]
spass show <entry>
spass show -f <field> <entry>
spass insert [-e] [-m] [-f] <entry>
spass edit <entry>
spass generate [-n] [-i | -f] <entry> [length]
spass grep [-k] [grep-options] <pattern>
spass mv [-f] <old-path> <new-path>
spass cp [-f] <old-path> <new-path>
spass rm [-r] [-f] <entry>
spass git <git-args...>
```

Use `spass grep -k` to search entry paths and unencrypted YAML key names without decrypting secret values.

## Licence

This project is released under the MIT licence. See `LICENSE` for details.
