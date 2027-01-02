# Security

## Report a vulnerability

Write to admin@topolograph.com. Please do not open a public issue before a fix is released.

Say which product and version it concerns (Topolograph, a watcher, the SDK or the MCP server), how the fault is reached and what it allows. Do not send passwords, tokens or the LSDB of a real network.

## Supported versions

A fix comes out as a new version. Older versions are not changed, so update to the newest one.

## Known vulnerabilities in the images

Each release from 3.4.0 on lists the known vulnerabilities of the components in its Docker image and says for each critical or high one whether it affects Topolograph. The list for a version is `security/<version>.md` in this repository, and the image carries the same list with a signature.
