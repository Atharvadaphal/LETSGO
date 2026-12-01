<div align="center">

# `LETSGO`

*Trying to learn Go every day—one problem, one test, one commit at a time.*

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Pace](https://img.shields.io/badge/pace-daily-22c55e?style=flat-square&labelColor=161b22)
![Started](https://img.shields.io/badge/started-dec%202026-38bdf8?style=flat-square&labelColor=161b22)

</div>

<br>

```go
package main

func main() {
	for day := 1; ; day++ {
		solve()
		test()
		commit()
	}
}
```

> [!NOTE]
> **What this is:** A public log of learning Go from the ground up. No shortcuts—just solving problems daily, writing clean unit tests, and noting down what clicks.

### Focus Areas

```text
├── fundamentals/   -> types, slices, maps, structs, interfaces, errors
├── dsa/            -> algorithms, data structures & Big-O notes
├── concurrency/    -> goroutines, channels, sync & context
└── mini-projects/  -> small CLI tools & HTTP experiments
```

### Daily Log

| Day | Date | Problem | Topic | Notes |
| :-: | :-: | :--- | :--- | :--- |
| `01` | 2026-12-01 | *Up next* | `fundamentals` | Kicking things off |

### Run Tests

```bash
go test -v -race ./...
```

---

<div align="center">
  <sub>Built day by day by <a href="https://github.com/Atharvadaphal">@Atharvadaphal</a></sub>
</div>
