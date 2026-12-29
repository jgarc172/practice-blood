# Minimum Program

This exercise contains a Blood package with an empty `main` function. It can be
run directly, but it produces no output.

## New Concepts

- `namespace` and `pub fn main()` define an executable package.
- `blood run` builds and runs a program.
- `blood build` compiles a program into an executable.

Run these commands from the repository root, in this order:

```sh
blood test ./minimum-program
blood build -o /tmp/practice-blood-minimum-program minimum_program.main
blood run minimum_program.main
```

The test command verifies the package. The build creates an executable in
`/tmp`, and `blood run` executes the package directly.
