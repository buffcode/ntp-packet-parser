# Security Policy

## Supported versions

Only the latest released version of `ntp-packet-parser` receives security fixes.

| Version | Supported |
| :------ | :-------- |
| 0.7.x   | Yes       |
| < 0.7   | No        |

## Reporting a vulnerability

Please do **not** report security vulnerabilities through public GitHub issues, discussions or pull requests.

Report them privately through GitHub instead:

1. Open the [Security tab](https://github.com/buffcode/ntp-packet-parser/security) of this repository.
2. Click **Report a vulnerability**.
3. Describe the issue, the affected version and, if possible, a minimal packet or code sample that reproduces it.

You can expect a first response within 7 days. Once the issue is confirmed, a fix is released as soon as possible and the advisory is published together with the fixed version.

## Scope

This library parses untrusted NTP packets. Relevant reports include, for example, crashes, hangs or excessive resource use triggered by crafted packets, and incorrect parsing that could mislead consumers. Vulnerabilities in development-only dependencies that do not affect the published package are out of scope.
