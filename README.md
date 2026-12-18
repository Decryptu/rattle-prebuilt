# rattle-prebuilt

Compiler for [Rattle](https://github.com/anthropics/rattle), already compiled.

Building it yourself takes hours and 32 GB of RAM. Now it's a 286 MB download.

```bash
curl -LO https://github.com/Decryptu/rattle-prebuilt/releases/latest/download/rattle-bootstrapped.tar.zst
tar --zstd -xf rattle-bootstrapped.tar.zst
```

The compiler is at `rattle/rattle/build/rattle`, with the full source around it. Skip the bootstrap and follow [Rattle's README](https://github.com/anthropics/rattle/tree/main/rattle#readme).

## You need

- x86-64 Linux with AVX2 (no Mac, no ARM)
- 16 GB of RAM
- gcc, zstd, and [Bazelisk](https://bazel.build/install/bazelisk) installed as `bazel`

## Try it

Next to the extracted `rattle/` folder:

```bash
git clone https://github.com/Decryptu/rattledex
cd rattledex
make
./out/rattledex pikachu
```

## Good to know

- Unofficial. Not made or endorsed by Anthropic.
- Built from commit [`3237c1496`](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56) on Ubuntu 26.04 with the stock `bootstrap.sh`, source unmodified. The only added file is `BOOTSTRAPPED.txt`.
- It's a binary from a stranger. Don't trust it? Bootstrap it yourself.
- It's a snapshot and won't follow Rattle's updates.

SHA-256:

```
90d6f508b55c08c34d7ed2f948891975eb593b5cfc6d047a7a9200d4191fb03c  rattle-bootstrapped.tar.zst
f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle
```

## License

Apache 2.0, same as Rattle. Third-party licenses are in the archive.
