# cccc-pre-commit

Run [cccc](https://github.com/moznion/cccc) on staged Python and Rust files without compiling it.

```yaml
repos:
  - repo: https://github.com/JafarAbdi/cccc-pre-commit
    rev: v1.6.0
    hooks:
      - id: cccc
        args: [--max-cyclomatic=10, --top-cyclomatic=20, --table]
```

```sh
prek install
prek run --all-files
```

Linux x86_64/aarch64 only. Requires `curl`, `sha256sum`, and `tar`. The first run downloads and verifies the pinned musl binary; later runs use the cache.

Requires prek 0.2.14+ or pre-commit 4.4.0+. Tested with prek 0.5.0 and pre-commit 4.6.2. Tags match cccc versions; wrapper-only fixes append `-N`.
