# Contributing

Thank you for helping. Bug reports, test reports from other distributions and Wi-Fi cards, and pull requests
are all welcome.

## Reporting a problem

Open an issue with the bug report template. The most useful information is the output of
`wifi-hotspot check`, your distribution and your Wi-Fi card model. Remove your hotspot password and other
personal details before posting.

## Test reports

Whether this works depends on the Wi-Fi driver, so reports from hardware other than the configurations listed
under [Tested configurations](docs/technical.md#tested-configurations) are valuable even when everything works.
Please include `wifi-hotspot check`, whether a device could connect and reach the internet, and the band and
channel width shown by `wifi-hotspot status`.

## Pull requests

The project is four hand-written files with no build step; see [docs/technical.md](docs/technical.md) for how
they fit together. Before opening a pull request:

```sh
bash -n wifi-hotspot install.sh
shellcheck wifi-hotspot install.sh        # if available
python3 -c 'import ast,sys; ast.parse(open(sys.argv[1]).read())' wifi-hotspot-gui
./wifi-hotspot check
```

Changes to `start` and `stop` can only be verified on real hardware with root rights: install with
`./install.sh` and test the installed copy (the passwordless sudo rule only covers `/usr/local/bin`). In the
pull request, say what you tested and on which hardware, and what you could not test.

Keep `README.md`, `docs/technical.md` and `CHANGELOG.md` in step with behaviour changes. Settings values reach
root-run configuration files, so any new setting must be validated in both the unprivileged and the `_priv`
part of `wifi-hotspot`.

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE).
