# solvr

`solvr` is the command-line tool for the local setup of a project made by Solvrtech. In the
project's folder it starts the container stack, trusts the development certificate, runs the
database migrations and runs the backend and the frontend together, using the project's own
scripts.

This repository holds the released binaries only; the source code is not published.

## Install

```bash
curl -fsSL https://github.com/solvrtech/solvr/releases/latest/download/install.sh | sh
```

or, without curl:

```bash
wget -qO- https://github.com/solvrtech/solvr/releases/latest/download/install.sh | sh
```

The installer picks the build for your system (Linux or macOS, amd64 or arm64), checks it against
the release's `checksums.txt` and puts `solvr` into `~/.local/bin`. It never uses sudo. If that
folder is not on your `PATH`, it prints the line to add to your shell's profile. Run it again to
update to the latest release.

It needs `curl` or `wget`, `tar`, and `sha256sum` or `shasum`, all present on a usual Linux or
macOS machine.

Two settings, passed to `sh`:

| Variable | Meaning | Default |
|---|---|---|
| `SOLVR_VERSION` | the release to install, e.g. `v1.2.3` | the latest release |
| `SOLVR_INSTALL_DIR` | the folder `solvr` goes into | `~/.local/bin` |

```bash
curl -fsSL https://github.com/solvrtech/solvr/releases/latest/download/install.sh | SOLVR_VERSION=v1.2.3 sh
curl -fsSL https://github.com/solvrtech/solvr/releases/latest/download/install.sh | SOLVR_INSTALL_DIR=/opt/bin sh
```

Check the install with `solvr version`.

### By hand

Every release has one archive per system, `solvr_<version>_<os>_<arch>.tar.gz`, and
`checksums.txt`. Download both from the
[releases page](https://github.com/solvrtech/solvr/releases), check the archive
(`sha256sum -c --ignore-missing checksums.txt`, or `shasum -a 256 -c --ignore-missing checksums.txt`
on macOS), unpack it and put `solvr` in a folder on your `PATH`.

On macOS an archive downloaded with a browser is quarantined, and the system refuses to run the
binary until you allow it in System Settings, Privacy & Security. The install line above does not
have this problem.

## Use

Run the commands in the project's folder (or any folder below it):

| Command | What it does |
|---|---|
| `solvr up` | start the project's container stack |
| `solvr cert` | trust the project's development certificate and add its local host name |
| `solvr migrate` | run the database migrations |
| `solvr dev` | the stack, then the backend and the frontend together in one terminal |
| `solvr e2e` | the browser checks against the running stack |
| `solvr down` | stop the stack; the data stays |

The project's own README says which of these to run first and what each needs.
`solvr <command> -h` prints a command's usage and flags. The messages `solvr` prints are in
Indonesian.

`solvr new`, `solvr list` and `solvr add` work with Solvrtech's internal project templates and need
access to them; without it they stop with a short explanation. The commands above do not need it.

## Uninstall

```bash
rm ~/.local/bin/solvr
```

(or the `solvr` in the folder you chose with `SOLVR_INSTALL_DIR`).

## License

`solvr` is free of charge to use and to redistribute unmodified; see [`LICENSE`](LICENSE). The
third-party software built into it is listed, with its licenses, in `THIRD_PARTY_NOTICES` in every
release archive.
