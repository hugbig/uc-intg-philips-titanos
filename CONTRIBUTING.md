# Contributing

Thanks for your interest. Bug reports, TV test results and pull requests are welcome.

## Reporting a bug

Open an [issue](../../issues/new/choose) with the TV model, the Titan OS version, the Remote
firmware version, the integration version and the integration logs. Results from TV models other
than the 65OLED851 are especially useful.

Questions belong on the [Unfolded Circle community forum](https://unfolded.community).

## Making a change

1. Open an issue first for anything larger than a small fix, so we can agree on the approach.
2. Create a branch from `main`.
3. Run the lint and the tests (see [Development](README.md#development) in the README):

   ```sh
   docker compose -f compose.dev.yaml run --rm lint    # ruff
   docker compose -f compose.dev.yaml run --rm tests   # pytest
   ```

   CI runs both on every push and pull request.
4. Add or update tests for any behaviour you change. The tests use the fake JointSpace server in
   [tests/fake_tv.py](tests/fake_tv.py).
5. If possible, check the change on a real Titan OS TV and say so in the pull request.
6. Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org) style
   (`feat:`, `fix:`, `docs:`, `ci:`…) and add a line to [CHANGELOG.md](CHANGELOG.md) for
   user-visible changes.

Integration code must follow the official Unfolded Circle
[core API](https://github.com/unfoldedcircle/core-api).

## License

By contributing, you agree that your contributions are released under the
[Mozilla Public License 2.0](LICENSE).
