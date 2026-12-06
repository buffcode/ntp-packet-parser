# Contributing to ntp-packet-parser

Thank you for considering a contribution. This document explains how to report problems and how to propose changes.

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Reporting bugs and requesting features

- Search the [existing issues](https://github.com/buffcode/ntp-packet-parser/issues) first.
- Use the issue templates for [bug reports](https://github.com/buffcode/ntp-packet-parser/issues/new?template=bug_report.yml) and [feature requests](https://github.com/buffcode/ntp-packet-parser/issues/new?template=feature_request.yml).
- Report security vulnerabilities privately as described in the [Security Policy](SECURITY.md), never in a public issue.

## Development setup

Development requires npm 12+ (Node.js 22.22.2+, 24.15+ or 26+).

```bash
git clone https://github.com/buffcode/ntp-packet-parser.git
cd ntp-packet-parser
npm ci
```

Useful scripts:

| Command                    | Purpose                                                                             |
| :------------------------- | :---------------------------------------------------------------------------------- |
| `npm test`                 | Type-check and run the unit tests                                                   |
| `npm run build`            | Build the ESM and CommonJS bundles into `dist/`                                     |
| `npm run test:integration` | Check the built bundles from ESM and CommonJS consumers (run `npm run build` first) |
| `npm run coverage`         | Run the unit tests with coverage                                                    |
| `npm run prettier`         | Format the source and test files                                                    |
| `npm run prettier:lint`    | Check formatting without changing files                                             |

## Making changes

1. Fork the repository and create a branch from `master`.
2. Write a failing test in `test/` that describes the bug or the new behaviour, then make it pass.
3. Keep the change focused. Unrelated refactorings belong in a separate pull request.
4. Run `npm run prettier:lint`, `npm run build`, `npm test` and `npm run test:integration` before you push. CI runs the same checks on Node.js 22, 24 and 26.
5. Update `README.md` if you change the public API or the parsed structure.

## Commit messages

Commits follow [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): subject
```

Use one of `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build` or `perf`. Write the subject in the imperative mood, without a trailing period, for example `fix(parser): handle truncated packets`.

## Pull requests

- Open the pull request against `master` and fill in the template.
- Link the related issue, for example `Closes #123`.
- A maintainer reviews the pull request once CI is green.

## License

By contributing, you agree that your contributions are licensed under the [GNU General Public License v3.0](LICENSE).
