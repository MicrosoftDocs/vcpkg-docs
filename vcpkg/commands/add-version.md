---
title: vcpkg x-add-version
description: Reference for the vcpkg x-add-version command. Update version database of vcpkg ports.
author: BillyONeal
ms.author: bion
ms.date: 12/01/2026
ai-usage: ai-assisted
---

# vcpkg x-add-version

[!INCLUDE [experimental](../../includes/experimental.md)]

## Synopsis

```console
vcpkg x-add-version [port-name] [options] [--all] [--overwrite-version] [--skip-formatting-check] [--skip-version-format-check] [--verbose]
```

## Description

The `x-add-version` command updates the [version database](../users/versioning.concepts.md#acquiring-port-versions) for
vcpkg ports. By default, it operates on a specified port and checks the port's manifest formatting and version format.
Use `--all` to process all ports. For a port whose current git-tree SHA is already in the versions database, vcpkg can
skip loading its manifest, so these checks aren't guaranteed to run for every port. Other options let you change check
and version-update behavior.

To use the command:

1. After making changes to a port, navigate to the vcpkg directory.
1. Run `vcpkg x-add-version <port-name>`, replacing `<port-name>` with the name of the port you've edited.

This will add or update the version entry for your port in the version database.

If the database already contains an entry with the same version text and port-version but a different version scheme (for example, switching from `version` to `version-semver`), the command reports a `VersionSchemeMismatch` error. Rerun the command with `--overwrite-version` to rewrite the existing entry.

> [!NOTE]
> The hash used in the version database is computed from the complete file contents of the port. Any untracked files in the port directory will affect the resulting hash. Users should ensure that any files they do not intend to track are removed before invoking this command.

## Options

All vcpkg commands support a set of [common options](common-options.md).

### `[port-name]`

Specifies the name of the port to be updated. If not provided, the user should use the `--all` option to process all ports.

### `--all`

Process all the ports in the [built-in](../concepts/registries.md#built-in-registry) `ports` directory.

### `--overwrite-version`

Rewrites an existing version entry in the database, including its recorded version scheme and, when applicable, Git tree.

Without this flag, vcpkg will refuse to overwrite existing versions.

> [!NOTE]
> This option is designed for ongoing development when preparing a version for registry inclusion. For example, consider addressing an issue in the `foo` port and executing `vcpkg x-add-version foo`. For subsequent modifications to the port, utilize `vcpkg x-add-version foo --overwrite-version` to refresh the version entry prior to registry inclusion.

### `--skip-formatting-check`

Skips the check for proper formatting in the manifest file (`vcpkg.json`) of the port. By default, proper formatting is
checked and required when vcpkg loads the manifest. With `--all`, vcpkg can skip loading the manifest if the port's
current git-tree SHA is already in the versions database, so this check might not run for every port.

### `--skip-version-format-check`

Skips the version format check. By default, versions are checked to ensure they adhere to a specific
[format](../users/versioning.md#version-schemes). With `--all`, vcpkg can skip loading the manifest if the port's
current git-tree SHA is already in the versions database, so this check might not run for every port.

### `--verbose`

Provides verbose output, giving more details about the operations being carried out.
