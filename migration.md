# .github migration

## What was copied

The snapshot contains 3 project files before this guide including `profile/`. The source revision was `bf875843ca2a`. Selected local edits are included. The source checkout was retained. Nested repositories have their own guides.

## How it was copied

A filtered file snapshot was packaged in a tar archive for removable storage and transferred over SSH to an isolated Linux x86-64 directory. SHA-256 checks cover the extracted files. The transfer excludes Git internals, installed dependencies, virtual environments, local credentials, caches and build products. Preserve the relative paths and executable bits when extracting.

## Restore on Linux

1. Review profile/README.md in a Markdown preview. This community profile has no runtime.
