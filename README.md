# local-dump-py

Well-tested scanning that keeps your scripts tidy.

## Why

Built while working on a few side projects; sharing in case it is useful to someone else.

## Features

- Colored output when the terminal supports it
- Case-insensitive matching option
- Optional dry-run mode
- No network access required

## Getting started

```bash
cargo install easy-diff-lite
```

## Usage

```rust
$ easy-diff-lite --help
$ easy-diff-lite --input data.txt
$ easy-diff-lite --input data.txt --verbose
```

## Roadmap

- Publish prebuilt binaries
- Add a Windows-specific test matrix
- Speed up the hot path a little

## License

MIT
