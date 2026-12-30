# Minimum Program

This exercise introduces a minimal Blood executable: a `main` function that
runs without producing output.

## New concepts

- `workspace.blood` lists the exercise package so commands can run from the workspace root.
- `package.blood` declares the package name and executable entry point.
- `main.blood` groups definitions in a namespace.
- `main` is the executable entry function.
- An inline test verifies that `main` runs.

Run these commands from the workspace root:

```sh
blood test minimum-program
blood build -o /tmp/practice-blood-minimum-program minimum_program.main
blood run minimum_program.main
```

The test checks the exercise, the build creates an executable in `/tmp`, and
the run command executes the program without producing output.
