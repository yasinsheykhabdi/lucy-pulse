# lucy-pulse

A lightweight CLI workspace inspector written in **Lucy 2.0.7**. Run it inside any project folder to list entries, detect standard repository files, and print a quick health summary.

## Features (v0.1)

- Displays the current workspace folder name and full path via `Dir` and `Path`
- Scans entries in the current directory and highlights standard project files (`README.md`, `LICENSE`, `.gitignore`, `lucy.toml`, `VERSION`, `CMakeLists.txt`, `package.json`)
- Prints a quick entry count and project health label
- Uses pure Lucy with zero external dependencies (works even with `LUCY_ENABLE_SQLITE=OFF`)
- Demonstrates Lucy features: built-in `String` extension, typed functions, `unless`, `??` nil coalescing, and string interpolation

## Requirements

- [Lucy 2.0.7](https://github.com/lucy-langu/lucy) built for Windows or Linux (or available on your `PATH`)

## Project Structure

```text
lucy-pulse/
├── src/
│   └── main.lucy
├── lucy.toml
├── .gitignore
├── LICENSE
└── README.md
```

## Usage

Clone this repository and run the script inside any folder you want to inspect:

```bash
git clone [https://github.com/yasinsheykhabdi/lucy-pulse.git](https://github.com/yasinsheykhabdi/lucy-pulse.git)
cd lucy-pulse
lucy src/main.lucy
```

On Windows, if `lucy.exe` is not yet on your `PATH`, pass the full path to the binary (for example, `C:\Users\My\lucy\build\lucy.exe src\main.lucy`).

If your `lucy.toml` command entry matches the current Lucy manifest specification, you can also run:

```bash
lucy commands
lucy run pulse
```

## Example Output

```text
=== LUCY PULSE ===
Folder: lucy-pulse
Path:   /path/to/lucy-pulse

Workspace entries:
1 | [OK] .gitignore -> Git ignore rules
2 | [OK] lucy.toml -> Lucy project manifest
3 | [OK] README.md -> Documentation
4 | [  ] src

Summary:
Total entries: 4
Standard files: 3
Health: Good (3 standard files found))
```

*(Exact entry order depends on your operating system and directory contents.)*

## Roadmap

- [ ] Recursive directory traversal and per-extension file counts
- [ ] Safe file inspection with `try/catch` (line count and `README.md` preview)
- [ ] CLI flags for filtering files and exporting Markdown/JSON summaries
- [ ] Splitting helper modules into `src/` once module import conventions are finalized

## License

MIT License — see [LICENSE](LICENSE) for details.