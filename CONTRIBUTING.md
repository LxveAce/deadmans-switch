# Contributing to Dead Man's Switch

This anti-forensic firmware can permanently destroy data. Review every change for safety and correctness.

## Before you start

1. Read [the safety rules](docs/SAFETY.md) and [the threat model](docs/THREAT-MODEL.md).
2. Check [the spec](docs/SPEC.md) for names, NVS keys, offsets, build flags and the state machine.
   Every change must follow it.
3. **Build and test in SAFE MODE.** Never test on hardware without `SUICIDE_SAFE_MODE=1`. See the
   build scripts in `scripts/`.

## How to contribute

1. Fork the repository and create a feature branch from `master`.
2. Keep each commit focused and describe the change.
3. Check that the code builds with `.github/workflows/build.yml`.
4. Open a pull request against `master`. Explain what changed and why.

## What I check

- Changes to the wipe path, gate logic or provisioning must preserve every safety rule in
  [docs/SAFETY.md](docs/SAFETY.md).
- If the interface changes, update `docs/SPEC.md` first.
- **Board support.** New board/chip support is welcome. Include the ROM SPI entry points, partition
  layout, and a hardware test log.
- Update the docs if users will notice the change.

## Security issues

Do **not** open public issues for security vulnerabilities. See [`SECURITY.md`](SECURITY.md) for
the responsible disclosure process.

## License

By contributing, you agree that your contributions will be licensed under the
[MIT License](LICENSE).
