# Go I/O, Filesystem Operations, Paths, and Embed Directives

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [Go os Package Documentation](https://pkg.go.dev/os): Platform-independent file, directory, and temporary storage operations
- [Go path/filepath Package Documentation](https://pkg.go.dev/path/filepath): Cross-platform path construction, parsing, and `WalkDir` traversal
- [Go embed Package Documentation](https://pkg.go.dev/embed): Compile-time file and directory embedding via `//go:embed`
- [text_encoding_and_data.md](./text_encoding_and_data.md): `io.Pipe` streaming and `json.Decoder` over `io.Reader`
- [errors_and_control.md](./errors_and_control.md): `defer f.Close()` cleanup and error propagation
- [networking_cli_and_system.md](./networking_cli_and_system.md): CLI tools, `os/exec` pipes, and HTTP response body streams

## Description

Go builds file, terminal, and embedded-asset I/O around `io.Reader`/`io.Writer`, `bufio` buffering, `os` filesystem calls, and `path/filepath` portability. This guide covers standard-input scanning, buffered/seekable file reading and durable writing, cross-platform paths, directories, temporary files, and `//go:embed`.

## Concepts

### 1. Standard Input Scanning and Line Filters

`bufio.NewScanner(os.Stdin)` reads line-delimited input streams efficiently without manual buffer slicing, pairing cleanly with `strings.Fields` and `strconv` for CLI filters.

- **Tokenizing Input Lines**: `scanner.Scan()` advances one line at a time; `strings.Fields(scanner.Text())` splits on arbitrary spaces and tabs automatically.
- **Error Check**: Always check `scanner.Err()` after the scan loop to catch underlying I/O read errors (which `Scan() == false` stops on).

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"strconv"
	"strings"
)

func main() {
	scanner := bufio.NewScanner(os.Stdin)
	for scanner.Scan() {
		parts := strings.Fields(scanner.Text())
		var nums []int
		for _, p := range parts {
			if n, err := strconv.Atoi(p); err == nil {
				nums = append(nums, n)
			}
		}
		fmt.Println("numbers:", nums)
	}
	if err := scanner.Err(); err != nil {
		fmt.Fprintln(os.Stderr, "read error:", err)
	}
}

// Input (stdin):  "10   20 foo 30"
// Output:         numbers: [10 20 30]
```

---

### 2. Reading Files and Seeking

Go supports both one-shot memory reads (`os.ReadFile`) and fine-grained cursor control via `*os.File` (`Read`, `Seek`, `io.ReadAtLeast`) and `bufio.NewReader`.

- **Whole File vs. Stream**: `os.ReadFile(path)` loads the entire file into `[]byte`; `os.Open(path)` returns an `*os.File` (pair with `defer f.Close()`).
- **Cursor Positioning (`Seek`)**: `f.Seek(offset, whence)` supports `io.SeekStart` (`0`), `io.SeekCurrent` (`1`), and `io.SeekEnd` (`2`); rewind with `f.Seek(0, io.SeekStart)`.
- **Robust & Buffered Reads**: `io.ReadAtLeast(f, buf, min)` ensures minimum bytes are filled, while `bufio.NewReader(f)` adds `Peek(n)` and reduces syscalls on small reads.

```go
package main

import (
	"bufio"
	"fmt"
	"io"
	"os"
	"path/filepath"
)

func main() {
	path := filepath.Join(os.TempDir(), "go_read_demo.txt")
	os.WriteFile(path, []byte("hello\ngo\n"), 0644)
	defer os.Remove(path)

	f, err := os.Open(path)
	if err != nil {
		panic(err)
	}
	defer f.Close()

	f.Seek(6, io.SeekStart)
	buf := make([]byte, 2)
	io.ReadAtLeast(f, buf, 2)
	fmt.Println("at offset 6:", string(buf))

	f.Seek(0, io.SeekStart)
	peeked, _ := bufio.NewReader(f).Peek(5)
	fmt.Println("peek 5:", string(peeked))
}

// Output:
// at offset 6: go
// peek 5: hello
```

---

### 3. Writing Files and Flushing

Writing files ranges from single-call `os.WriteFile` to buffered `bufio.Writer` streams, with `Flush()` and `f.Sync()` controlling application vs. OS disk caches.

- **Two-Stage Caching**:
  1. `bufio.NewWriter(f)` buffers writes in a Go `[]byte` slice; call `w.Flush()` to push bytes to the OS file descriptor.
  2. `f.Write` / `f.WriteString` write to OS page cache; call `f.Sync()` to force flush to stable storage.
- **Permissions**: `os.WriteFile(path, data, 0644)` uses standard Unix octal permission modes (`0644` for files, `0755` for directories).

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"path/filepath"
)

func main() {
	path := filepath.Join(os.TempDir(), "go_write_demo.txt")
	f, err := os.Create(path)
	if err != nil {
		panic(err)
	}
	defer os.Remove(path)
	defer f.Close()

	f.WriteString("direct\n")
	f.Sync()

	w := bufio.NewWriter(f)
	n, _ := w.WriteString("buffered\n")
	w.Flush()
	fmt.Println("buffered bytes written:", n)
}

// Output:
// buffered bytes written: 9
```

---

### 4. Cross-Platform Paths, Directories, and Temp Storage

`path/filepath` normalizes OS path separators (`/` vs. `\`), while `os` handles directory trees and conflict-free temporary files and directories.

- **Portable Paths (`path/filepath`)**: Always join paths with `filepath.Join` (never string concatenation); inspect components via `Dir`, `Base`, `Split`, `Ext`, `IsAbs`, and `Rel(base, target)`.
- **Directories**: `os.MkdirAll("a/b/c", 0755)` creates nested paths (`mkdir -p`); `os.ReadDir` returns `[]fs.DirEntry`; `filepath.WalkDir` traverses trees recursively; `os.RemoveAll` deletes whole trees (`rm -rf`).
- **Temporary Files & Dirs**: `os.CreateTemp("", "prefix")` creates a uniquely named open file in `os.TempDir()` (`/tmp` on Linux, `AppData\Local\Temp` on Windows); `os.MkdirTemp("", "prefix")` creates a unique directory. Always `defer os.Remove` / `defer os.RemoveAll`.

```go
package main

import (
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
	"strings"
)

func main() {
	p := filepath.Join("dir1//", "..", "dir1", "config.json")
	ext := filepath.Ext(p)
	fmt.Println("clean:", p, "stem:", strings.TrimSuffix(filepath.Base(p), ext))

	tmpDir, err := os.MkdirTemp("", "sampledir")
	if err != nil {
		panic(err)
	}
	defer os.RemoveAll(tmpDir)

	os.MkdirAll(filepath.Join(tmpDir, "sub"), 0755)
	os.WriteFile(filepath.Join(tmpDir, "sub", "a.txt"), []byte("ok"), 0644)

	filepath.WalkDir(tmpDir, func(path string, d fs.DirEntry, err error) error {
		if err != nil {
			return err
		}
		rel, _ := filepath.Rel(tmpDir, path)
		fmt.Println("walk:", rel, "dir:", d.IsDir())
		return nil
	})
}

// Output:
// clean: dir1/config.json stem: config
// walk: . dir: true
// walk: sub dir: true
// walk: sub/a.txt dir: false
```

---

### 5. Compile-Time Asset Embedding (`//go:embed`)

The `//go:embed` compiler directive bundles static files and folders directly into the compiled Go binary at build time.

- **Target Variable Types**:
  - `string` or `[]byte` for a single file (`//go:embed folder/single_file.txt`).
  - `embed.FS` for multiple files or wildcard globs (`//go:embed folder/*.hash`), providing a read-only in-memory virtual filesystem (`Open`, `ReadDir`, `ReadFile`) with zero runtime disk I/O.
- **Import & Path Rules**: Paths are relative to the directory containing the `.go` source file. If only `string` or `[]byte` targets are used without referencing `embed.FS`, use a blank import `_ "embed"`.

```go
package main

import (
	"embed"
	"fmt"
)

//go:embed folder/single_file.txt
var fileString string

//go:embed folder/single_file.txt
//go:embed folder/*.hash
var assets embed.FS

func main() {
	fmt.Print(fileString)
	data, _ := assets.ReadFile("folder/file1.hash")
	fmt.Print(string(data))
}
```
