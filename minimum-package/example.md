# Minimum Package

This exercise shows a valid Blood package with no executable entry point and
no library functions or types.

## New concepts

- `workspace.blood` includes this package as a workspace member.
- `package.blood` defines the package; an executable `entry` is optional.
- An empty `main.blood` is enough source for a valid package. The filename
  alone does not make it an executable; there is no `main` function or `entry`.
- `blood check` validates workspace packages without requiring a program.

Run this command from the workspace root:

```sh
blood check
```

This package has no tests or executable to build or run, so `blood check` is
the relevant validation command. It checks all workspace packages.
