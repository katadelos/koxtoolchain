Choose the archive for the device target and the Linux environment that runs the compiler.
For example, use `kindlepw2-linux-arm64.tar.zst` in an ARM64 Linux container on Apple Silicon
or `kindlepw2-linux-amd64.tar.zst` in an x86-64 Linux container.
Both compilers target the same Kindle.

To use them, download the appropriate archive and unpack it in your `${HOME}`,
so that the toolchain ends up in (here, for `kindlepw2`)
 `${HOME}/x-tools/arm-kindlepw2-linux-gnueabi`.  Then add `${HOME}/x-tools/*/bin`
to your `PATH`.

The `x-compile.sh` script included in this repo can do that (and more) for you.
Using `kindlepw2` as an example toolchain again:
- if you need a persistent custom sysroot (e.g., if you intend to build a full dependency chain):
`source ${PWD}/refs/x-compile.sh kindlepw2 env`
- if you just need a compiler:
`source ${PWD}/refs/x-compile.sh kindlepw2 env bare`
