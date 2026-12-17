# Contributing to Mnemos

Thank you for wanting to help! Mnemos is a fully offline, private semantic search engine for your own documents, built from first principles with nothing but the Go standard library. Stars, issues, ideas, bug reports, docs fixes, and pull requests are all welcome, whether it is your first open-source contribution or your five-hundredth.

---

## 1. The One Non-Negotiable Rule: Zero Dependencies

Mnemos must always build and run using **only the Go standard library**. No third-party runtime packages, no `require` block in `go.mod`, no `go.sum`, no vendored copies of someone else's code, and no CDN scripts or remote fonts in any UI.

Pull requests that add a dependency will be closed, however useful the package is. If you are tempted to import something, the right contribution is to build the small part of it we actually need and document that in [STDLIB.md](STDLIB.md).

### Why we hold this line

- **Privacy you can audit.** Mnemos promises that your documents never leave your machine. That promise is only believable if the whole codebase can be read and verified. A single transitive dependency can open a network connection, log data, or change behavior in an update nobody reviews.
- **Supply-chain safety.** Every dependency is code written by a stranger that runs with your permissions. Incidents such as the 2018 `event-stream` npm compromise and the 2024 `xz` backdoor show how a trusted package can become an attack path. With zero dependencies, there is no tree to compromise.
- **Reproducible builds.** We publish byte-identical build hashes (see the [README](README.md) and [DEPENDENCY_PROOF.md](DEPENDENCY_PROOF.md)). That guarantee is much easier to keep when the only inputs are our source and the Go toolchain. See [reproducible-builds.org](https://reproducible-builds.org/).
- **It is the point of the project.** Mnemos exists to show what sits underneath tokenizers, vector indexes, storage engines, and ranking libraries. Replacing a package with understood, readable code is the feature, not a limitation.
- **Longevity and portability.** No version conflicts, no abandoned packages, no "works on my machine." `git clone` then `go build` is the entire setup.
- **A smaller, clearer codebase for learners.** Anyone can read any file and learn how the technique really works, with no black boxes.

The full list of standard-library substitutions lives in [STDLIB.md](STDLIB.md). Browse the allowed packages at [pkg.go.dev/std](https://pkg.go.dev/std).

> **Note:** `golang.org/x/...` packages (such as `x/crypto`, `x/sys`, or `x/term`) are **not** part of the standard library and are not allowed.

---

## 2. Before You Start

- Search existing issues to avoid duplicate work.
- Open an issue first for anything bigger than a small fix (new feature, new algorithm, change to a file format). Describe the problem, your proposed approach, and how it stays dependency-free.
- Issues labeled `good first issue` are a friendly place to begin.
- Be kind. We follow the [Contributor Covenant](https://www.contributor-covenant.org/) code of conduct.

---

## 3. Development Setup

```bash
git clone https://github.com/TrombokenduShiv/mnemos.git
cd mnemos
go build -trimpath -ldflags="-s -w" -o mnemos ./cmd/mnemos
go test ./...
```

*(On Windows, build with `-o mnemos.exe ./cmd/mnemos` and run `./mnemos.exe`.)*

You need only a recent Go toolchain (see the `go` line in [go.mod](go.mod) for the exact minimum). Nothing else is ever installed.

Try it on the sample corpus:

```bash
./mnemos ingest testdata/corpus
./mnemos query "how does encryption work"
./mnemos tui
```

---

## 4. Project Layout

| Path | What lives there |
| --- | --- |
| `cmd/mnemos/` | CLI entry point (`ingest`, `query`, `tui`, `stats`, `compact`) |
| `internal/storage/` | Write-ahead log, memtable, SSTables, compaction (the LSM engine) |
| `internal/tokenizer/` | Byte-Pair Encoding trainer and tokenizer |
| `internal/embed/` | PPMI co-occurrence + power-iteration SVD embeddings, `int8` quantization |
| `internal/index/` | SimHash locality-sensitive hashing index |
| `internal/rank/` | BM25, Reciprocal Rank Fusion, and the experimental MLP ranker |
| `internal/summarize/` | TextRank extractive snippets |
| `internal/ingest/` | Concurrent file ingestion and content hashing |
| `internal/tui/` | Custom 30 FPS double-buffered cyberpunk Terminal User Interface |
| `testdata/` | Sample corpus used by tests and demos |

---

## 5. Contribution Rules

### Dependencies and imports

- Only standard-library imports. Your PR must leave `go.mod` without a `require` block and must not create a `go.sum`.
- No `golang.org/x/...`, no CGO-linked third-party libraries, no copied or vendored third-party source.
- Any UI (the existing TUI or any future web UI) stays dependency-free: no external UI frameworks, CDNs, remote fonts, or analytics.
- Do not hand-write new cryptographic algorithms. If you add cryptographic functionality, compose the standard library's primitives (`crypto/aes`, `crypto/cipher`, `crypto/hmac`, `crypto/sha256`, `crypto/rand`).
- If your change replaces a package people normally use, add an entry to [STDLIB.md](STDLIB.md) describing what external package was replaced and how the standard-library implementation replaces it (e.g., `Normally: X, Instead: stdlib Y`).

Quick self-check before opening a PR (every command should print nothing):

```bash
grep -n "require" go.mod
ls go.sum 2>/dev/null
go list -deps -f '{{if not .Standard}}{{.ImportPath}}{{end}}' ./... | grep -v '^github.com/TrombokenduShiv/mnemos'
```

### Privacy and offline behavior

- Mnemos makes no outbound network calls. No telemetry, no update checks, no remote model downloads. Any local interface is strictly for local use.
- Never log document contents or queries to anywhere outside the user's own data directory.

### Correctness and data safety

- Changes to the storage engine (WAL, SSTable, manifest, compaction) need tests, including a crash or corruption case where relevant. Durability bugs are the most expensive kind.
- Keep on-disk formats stable. If a format must change, bump a version, document it, and provide a migration or clear error.
- Anything computed at ingest and reused at query time (vocabulary, embeddings, hyperplanes, ranker weights) must be persisted and reloaded, never silently rebuilt differently at query time. Avoid depending on Go map iteration order for anything that affects results; sort keys or use fixed seeds.
- Prefer deterministic behavior (fixed seeds, stable tie-breaks) so results and builds are reproducible.

### Honesty in ML and ranking changes

- Be explicit about what a feature does and does not do. Mnemos' embeddings are classical distributional embeddings, and summaries are extractive, not generated.
- Learned components (for example, the MLP ranker) must be trained on real relevance signal or clearly labeled as experimental, and they must be documented in the [README](README.md) and [STDLIB.md](STDLIB.md). If you claim a ranking improvement, include a before/after comparison on a fixed query set.

### Code quality

- Run `gofmt` and `go vet ./...` and fix findings.
- Run `go test ./...`, and ideally `go test -race ./...` for concurrent code.
- Follow idiomatic Go: small packages, clear names, wrapped errors (`fmt.Errorf("...: %w", err)`), doc comments on exported identifiers.
- Do not leave dead code. If a feature is not wired in, either wire it in or do not claim it.
- Avoid duplicating logic across packages; extract shared helpers when the same code appears twice.
- Add or update tests for every behavior change. Bug fixes should include a regression test.

### Performance

- For anything touching ingestion, indexing, or querying, note the effect on speed and memory. Include a simple benchmark or timing on the sample corpus when it matters.

### Repository hygiene

- Do not commit binaries (`*.exe`), local data directories (`.mnemos/`), PDFs, or machine-specific paths. These are covered by `.gitignore`; keep it that way.
- Keep PRs focused: one logical change per pull request.

---

## 6. Pull Request Process

1. Fork the repo and create a branch: `feature/short-name` or `fix/short-name`.
2. Make your change, following the rules above.
3. Write clear commit messages. [Conventional Commits](https://www.conventionalcommits.org/) are welcome (`feat:`, `fix:`, `docs:`, `test:`).
4. Make sure the build, tests, and the dependency self-check pass locally.
5. Open a PR describing what changed, why, how you tested it, and (if relevant) which package you replaced and how.
6. A maintainer will review. Expect questions and requests for changes; that is normal and friendly.

### PR checklist

- [ ] Standard library only; `go.mod` has no `require`, no `go.sum`
- [ ] `gofmt`, `go vet ./...`, and `go test ./...` pass
- [ ] Tests added or updated
- [ ] No binaries, data directories, or personal paths committed
- [ ] `STDLIB.md` and `README.md` updated if behavior or substitutions changed
- [ ] No outbound network calls or telemetry introduced

---

## 7. Reporting Bugs and Ideas

Open an issue with: what you did, what you expected, what happened, your OS and Go version, and (if possible) a minimal set of documents that reproduces it. For ideas, explain the problem first, then your proposed solution and how it would remain dependency-free.

**Security issues:** please do not post exploits publicly. Open a private security advisory on GitHub or contact the maintainer directly.

---

## 8. Good Places to Contribute

- **Tests:** storage crash recovery, tokenizer round-trips, ranking quality on a fixed query set
- **Faster BPE training:** priority-queue merges instead of full rescans
- **Public Go library API:** exposing a clean, dependency-free Go API outside `internal/` so external Go projects can import Mnemos directly
- **Optional at-rest encryption:** built exclusively by composing Go standard library `crypto/*` primitives (`crypto/aes`, `crypto/cipher`, `crypto/hmac`, `crypto/sha256`, `crypto/rand`)
- **Retrieval evaluation tooling:** recall and precision measurements on labeled queries
- **More file formats:** parsed using only the Go standard library
- **TUI polish:** accessibility, keyboard navigation, and usability improvements
- **Documentation:** tutorials and walkthroughs of how each component works

---

## 9. License

By contributing, you agree that your contributions are licensed under the project's [MIT License](LICENSE).

Every dependency is a stranger. Help us keep inviting none.
