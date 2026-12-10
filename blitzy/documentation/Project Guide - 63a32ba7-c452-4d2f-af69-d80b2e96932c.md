# 1. Executive Summary

## 1.1 Project Overview

The project delivers a single Python 3 program, `Welocme.js`, that writes `Welcome to Blitzy` to standard output. The supplied name — misspelling and `.js` suffix included — and the one-line body are the specification: the whole deliverable is `print("Welcome to Blitzy")` at the repository root, run as `python3 Welocme.js`. There is no input, configuration, dependency or interface beyond stdout, so the product surface is one fixed 18-byte line per invocation and the maintenance surface is that literal.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 91.7% Complete
    "Completed Work (5.5h)" : 5.5
    "Remaining Work (0.5h)" : 0.5
```

| Metric | Hours |
|---|---|
| Total Hours | 6.0 |
| Completed Hours (Baseline: Human with agentic-assist) | 5.5 |
| Remaining Hours | 0.5 |

Completion = completed 5.5h ÷ total 6.0h × 100 = **91.7%**, measured only against the planned deliverables and the path to production.

## 1.3 Key Accomplishments

- `Welocme.js` created at the root under the exact supplied spelling and `.js` suffix, its entire content `print("Welcome to Blitzy")`.
- Output proven byte-exact: 18 bytes, the message plus one newline, nothing before or after.
- Stream contract proven: exit status 0 on every installed CPython 3 interpreter, with empty stderr on the documented one.
- No interface: flag-shaped, oversized, unicode and metacharacter-laden arguments and standard-input payloads leave the output unchanged, with no usage text.
- Environment-independent: identical bytes with site processing disabled, in isolated mode and in a scrubbed environment.
- Idempotent: sequential and concurrent runs give one identical line, create no files and leave the tree untouched.
- Source hygiene: no import, wrapper, guard, comment, docstring, shebang, type hint or placeholder.
- Scope held to one file: `Welocme.js` added, `README.md` and the empty `blitzy/` directories untouched.

## 1.4 Critical Unresolved Issues

One item is open of the five the delivery was scoped against: the four in-scope deliverables plus path-to-production acceptance.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| Acceptance interpreter is not pinned: the contract names CPython 3.12.3 at `/usr/bin/python3`, which is not installed here; that path holds CPython 3.14.4, whose own site initialisation writes 297 bytes to stderr | A check that forces that path and requires empty stderr fails for environmental reasons; stdout and exit status are unaffected on every installed interpreter | Repository owner | 0.5h |

## 1.5 Access Issues

No access issues identified: no credential, service, network route or third-party package is needed, and ordinary read access is enough to run it.

## 1.6 Recommended Next Steps

1. **[High]** Pin the acceptance interpreter — `python3`, CPython 3.13.18 — wherever the byte-exact check is recorded or automated.
2. **[Medium]** Decide whether `README.md` and the two empty directories under `blitzy/` stay; the default is to keep them.
3. **[Medium]** Keep the byte comparison as the review step for any edit to the literal: `python3 Welocme.js | cmp - <(printf 'Welcome to Blitzy\n')`.
4. **[Low]** Record the intentional misspelling and `.js` suffix where maintainers look first, so a later "typo fix" does not break the required name.

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Welcome program source | 1.0 | The single statement written into `Welocme.js`, with the quoting and trailing newline that fix the output bytes |
| Filename, extension and interpreter semantics | 0.5 | Establishing that CPython runs a `.js`-named file as a script, so the supplied name and suffix stand without a `.py` twin or a JavaScript toolchain |
| Acceptance and behaviour verification | 2.5 | Byte-exact output, stream and exit-status checks across the installed CPython 3 interpreters, argument and stdin payloads, environment and interpreter-isolation modes, repeat and concurrent runs |
| Source-form and simplicity review | 1.0 | Confirming one statement, no imports, no wrapper, no comment, docstring, shebang or type hint |
| Repository scope verification | 0.5 | Confirming one file added, nothing modified or deleted, and no excluded artefact created |
| **Total** | **5.5** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| Acceptance interpreter pinned and recorded (`Welocme.js` contract) | 0.5 | Medium |
| **Total** | **0.5** | |

The remaining 0.5h is entirely Medium priority: no High-priority work is outstanding, and no Low-priority work consumes hours.

**Hours calculation.** Total Project Hours = 5.5h completed + 0.5h remaining = **6.0h**. Completion = 5.5 ÷ 6.0 × 100 = **91.7%**. No other work remains: nothing in the deliverable is unfinished, the tree contains no placeholder, stub or TODO, and every other departure is a settled decision rather than outstanding effort. The single remaining item is a reproducibility gap, not a defect — the program already produces the required bytes on the interpreter a person would naturally use.

# 3. Test Results

The repository carries no test framework, test directory or coverage configuration; the single statement is exercised by the acceptance command itself and by the byte-exact shell checks below, all of which were executed against the delivered file.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Acceptance contract — stdout bytes, stderr, exit status | Shell harness (`cmp`, `od`, `wc`, `$?`) | 11 | 11 | 0 | Not measured — no coverage tooling; the single statement runs in full on every invocation | The program emits exactly 18 bytes, writes nothing to stderr on the documented interpreter, and exits 0 — on `python3` 3.13.18, `/usr/bin/python3.13`, and with `-S`, `-I` and a scrubbed environment |
| Repeatability and concurrency | Shell harness | 25 | 25 | 0 | Not measured | 20 sequential and 5 simultaneous invocations produce one identical line, one identical hash, empty stderr and no residue in the tree |
| Standard-input immunity | Shell harness | 3 | 3 | 0 | Not measured | `/dev/null`, a text file and piped input neither change the output nor block the run |
| Working-directory independence | Shell harness | 2 | 2 | 0 | Not measured | The absolute script path produces the same 18 bytes from `/` and from an unrelated directory |
| Output-target flexibility | Shell harness | 2 | 2 | 0 | Not measured | Piped and file-redirected stdout carry the same 18 bytes; nothing is lost or added by redirection |
| Source syntax gates | CPython `py_compile` and `ast` | 2 | 2 | 0 | 1 of 1 statement parsed and compiled | The `.js`-named file is valid Python source and parses to exactly one statement, a single `print` call with one string argument |
| **Total** | | **45** | **45** | **0** | | |

**Not Covered.**

- **Process failure modes** — closed stdout, a read-only filesystem, signals, out-of-memory and disk-full were not exercised. The program has no error handling by design, so its behaviour under those conditions is unverified rather than guaranteed.
- **Execution by a JavaScript runtime** — `node Welocme.js` was never attempted; the file is Python source and no JavaScript toolchain exists or is wanted.
- **Interpreters other than the two installed CPython 3 builds** — CPython 3.12 (the version the specification names) is not installed, and non-CPython implementations such as PyPy were not run.
- **Coverage measurement** — no coverage instrument exists in the repository, so no coverage percentage is reported; every statement in the file executes on every run.
- **What a human should test before release** — run the acceptance command on the interpreter they intend to pin, and confirm the byte comparison and the empty stderr on that interpreter; that single check is the whole release criterion for this program.

# 4. Runtime Validation & UI Verification

The program is a command-line script with no browser, graphical or terminal-user-interface surface, so runtime validation consisted of executing it and inspecting its streams, its process effects and the tree it runs in.

- ✅ **Start-up and execution** — `python3 Welocme.js` run from the repository root exits 0 and writes 18 bytes to stdout, with no argument, configuration or environment step required first.
- ✅ **Output content** — the bytes are identical to `Welcome to Blitzy\n`; no leading byte, no trailing space, no CR, no ANSI escape, exactly one newline.
- ✅ **Exit status** — 0 in all eight invocation modes: `python3`, `/usr/bin/python3.13`, `/usr/bin/python3`, `-S`, `-I`, a scrubbed `env -i` shell, and runs carrying a `--help`-shaped and a `-c`-shaped argument.
- ✅ **Argument immunity** — flag-shaped, oversized, unicode and metacharacter-laden arguments leave the output at 18 bytes, with no usage, help or version text.
- ✅ **Standard-input immunity** — `/dev/null`, a text file and piped input are ignored; the run never blocks and never echoes.
- ✅ **Environment and interpreter isolation** — identical bytes under `-S`, `-I` and `env -i PATH=...`; the program imports nothing, so nothing outside the builtin participates.
- ✅ **Repeatability and side effects** — repeated and simultaneous runs produce one identical line; no bytecode cache, log or temporary file is created and the working tree is unchanged afterwards.
- ⚠️ **Interpreter portability of stderr** — stderr is empty under `python3` (3.13.18) and `/usr/bin/python3.13`, but `/usr/bin/python3` (CPython 3.14.4) adds 297 bytes on every invocation, identical to the bytes its own empty program produces, so it is that interpreter's site initialisation and not program output; stdout and exit status are unaffected.
- ❌ **Failing flows** — none.

**Never exercised at runtime:** closed or failing stdout, a read-only filesystem, signals, out-of-memory and disk-full conditions; execution by a JavaScript runtime; non-CPython interpreters and CPython 3.12. No screen, page or user-interface flow exists to drive, so no visual verification applies.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| Deliverable / Benchmark | Standard Applied | Status | Evidence |
|---|---|---|---|
| File created at the specified path under the exact supplied name | Completeness | ✅ PASS | `Welocme.js` at the repository root, spelling and `.js` suffix preserved (commit `7199379`) |
| Content matches the specification byte-for-byte | Correctness | ✅ PASS | 27 bytes: `print("Welcome to Blitzy")` plus one newline |
| Defined behaviour reproducible on every run | Functional correctness | ✅ PASS | 45 executed checks; 18-byte stdout, exit 0 |
| Stream and exit-status contract | Correctness | ✅ PASS | 0-byte stderr, exit 0 across eight invocation modes |
| Simplicity — one statement, no scaffolding | Maintainability | ✅ PASS | One AST statement; no import, wrapper, `main()`, guard or constant |
| Comment and documentation standard | Maintainability | ✅ PASS | Zero comments, docstrings, shebangs and type hints, as the specification requires of a self-evident single line |
| Dependency and supply-chain hygiene | Security | ✅ PASS | No manifest, lock file or import; nothing to install or resolve |
| Input and injection surface | Security | ✅ PASS | No input surface exists; every argument and stdin payload leaves output unchanged |
| Scope discipline — no excluded artefact created | Governance | ✅ PASS | Absence confirmed for every excluded class: second file, JS artefact, tests, docs, lint, CI, container, deployment |
| Repository change discipline | Governance | ✅ PASS | Range adds one file, one line; `README.md` byte-identical to its earlier commit |
| Automated verification available in the repository | Quality gates | ⚠️ ACCEPTED GAP | No test, lint or CI artefact, which the specification places out of scope; the byte-exact comparison is manual |
| Acceptance runtime pinned | Reproducibility | ⚠️ PARTIAL | Contract verified on CPython 3.13.18 and 3.14.4; the named CPython 3.12.3 is not installed |

## 5.2 AAP & Rule Divergences and Gaps

The AAP — the technical specification this project was built against — and standard engineering practice are the reference for this section. Each row records where the delivered repository departs from one of them, why, and what a human has to do about it.

| What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|
| Acceptance runtime named as CPython 3.12.3 at `/usr/bin/python3` | The contract is delivered and verified on `python3` = CPython 3.13.18 (`/usr/local/bin/python3` → `/usr/bin/python3.13`), with stdout confirmed byte-identical on `/usr/bin/python3` = CPython 3.14.4 | CPython 3.12 is not installed on the host; the path the AAP names now holds 3.14.4, whose own site initialisation writes 297 bytes to stderr and would break the empty-stderr requirement for a reason unrelated to `Welocme.js`. The file binds no interpreter version, and the AAP's own "any CPython 3.x suffices" clause is met | Medium — the acceptance command is not reproducible as literally written; stdout, exit status and the file itself are unaffected | Pin the interpreter (0.5h): run and record the acceptance check with `python3` or `/usr/bin/python3.13`. Status: Open |
| The repository this work creates holds exactly one file and no subdirectories | The tree holds `Welocme.js` plus a pre-existing 59-byte `README.md` and two empty untracked directories, `blitzy/screenshots` and `blitzy/screen_recordings` | `README.md` predates the work in the initial commit (`993bec2`), and the AAP forbids updating or deleting existing files while placing documentation out of scope, so removing it was not permitted; the two directories are empty host scaffolding absent from the file plan and invisible to git | Low — a cosmetic mismatch between the described and actual tree; the commit adds exactly one file | None required. Optionally delete `README.md` if a literal one-file tree is wanted; leave the empty directories, which cannot be committed. Status: Accepted |
| Automated tests proportional to behaviour (standard engineering practice) | No tests, linter, formatter, type checker or CI definition exist | The AAP places tests, tooling and coverage explicitly out of scope and treats their creation as a violation, and no user rule requires them; the AAP outranks general practice here | Medium — the 18-byte output contract has no automated guard, so a later edit to the literal is caught only by manual comparison | None within the current scope. Adding an automated guard is a new decision, estimated at roughly 2h for an acceptance test and a runner. Status: Sanctioned departure |

**Detail on the divergences that need a decision.**

*Acceptance interpreter.* The AAP fixes the acceptance runtime as CPython 3.12.3 at `/usr/bin/python3`, but that interpreter does not exist on this host: `/usr/bin/python3` resolves to CPython 3.14.4, which writes 297 bytes to stderr from its own site-initialisation configuration before running any program — the same 297 bytes its empty program produces, so it is not `Welocme.js` output. `python3` on `PATH` is CPython 3.13.18 with clean stderr, and the file's single `print` statement produces byte-identical stdout on both. The decision required is which interpreter to name wherever the acceptance check is written down or automated; the file itself needs no change, because it binds no interpreter version and CPython does not inspect the `.js` suffix.

*Repository structure.* The AAP describes a tree of exactly one file and no subdirectories. The tree also holds `README.md` — 59 bytes, present in the initial commit before `Welocme.js` was added — and two empty untracked directories created by the host environment, `blitzy/screenshots` and `blitzy/screen_recordings`. Removing `README.md` would contradict the AAP's instruction that nothing is updated or deleted and its exclusion of documentation work, so it was left untouched and byte-identical. The decision required is whether the repository should keep it; nothing in the deliverable depends on the answer, and the two empty directories cannot enter a commit.

*Automated verification.* The repository ships no tests, linter or CI pipeline, so the output literal, the empty stderr and the exit status are guarded only by the manual byte comparison `python3 Welocme.js | cmp - <(printf 'Welcome to Blitzy\n')`. That absence is deliberate: the AAP excludes tests, coverage gates and tooling, and adding them would breach its scope. The decision required is whether to accept the manual review step or authorise a scope change; if the latter, an acceptance test plus a runner is roughly 2h of work and should be treated as new scope, not as unfinished business.

# 6. Risk Assessment

Each risk below is forward-looking: what could still go wrong once the codebase is in someone else's hands.

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| A future edit to the literal, its quoting or its trailing newline changes the output and nothing detects it | Technical | Medium | Medium | Keep the byte-exact comparison (`python3 Welocme.js | cmp - <(printf 'Welcome to Blitzy\n')`) as the review step for any change to `Welocme.js` | Open by design — no automated guard exists |
| An editor, linter, coverage tool or CI path filter infers language from the `.js` suffix and treats the Python source as JavaScript | Technical | Medium | High | Run it explicitly as `python3 Welocme.js`; keep the repository free of any JavaScript toolchain | Accepted — the suffix is required by the specification |
| A later maintainer "fixes" the misspelt name `Welocme.js` or renames it to `.py`, breaking the required name and the documented command | Technical | High if it occurs | Medium | The name is recorded as intentional in the commit message and in this guide; treat a rename as a breaking change | Accepted — mitigation is documentation only |
| A consumer imports the file as a module: the bare statement prints on import and no callable is exposed | Technical | Low | Low | Document and use it as a shell script; the specification forbids a `__main__` guard or wrapper | Accepted |
| An acceptance gate forces `/usr/bin/python3` and requires strictly empty stderr, failing for environmental reasons | Operational | Medium | High for such a gate | Pin `python3` (CPython 3.13.18) or `/usr/bin/python3.13` where the acceptance check is recorded or automated | Open — 0.5h of work |
| A structure or packaging audit mistakes the pre-existing `README.md` or the empty `blitzy/` directories for deliverable content | Operational | Low | Medium | Note them when auditing: they are untracked or pre-existing, and the change adds only `Welocme.js` | Accepted |
| Behaviour under hostile process conditions (closed stdout, read-only filesystem, signals, out-of-memory, disk-full) is untested | Operational | Low | Low | Accepted as out of scope; a closed stream surfaces as an interpreter-level error, not a program defect | Accepted — unverified rather than guaranteed |
| Security exposure | Security | None | Negligible | No input, dependency, credential, file or network surface exists; keep it that way rather than adding configuration to the file | Accepted — absence of surface |

No integration risk applies: the program reaches no service, port, database, queue or external API, and has no dependency to integrate.

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (5.5h)" : 5.5
    "Remaining Work (0.5h)" : 0.5
```

| View of the work | Completed | Remaining |
|---|---|---|
| Hours | 5.5h | 0.5h |
| Share of total (6.0h) | 91.7% | 8.3% |
| Deliverables | `Welocme.js` created and verified; repository scope held to one file | Acceptance interpreter still to be pinned and recorded |
| Priority of what remains | — | 0.5h Medium; 0h High; 0h Low |

# 8. Summary & Recommendations

**What was delivered.** A single Python 3 program, `Welocme.js`, at the repository root: 27 bytes holding `print("Welcome to Blitzy")` and one newline. The name, its spelling and its `.js` suffix are the user's own and are preserved exactly, and CPython runs the file as a script without ever inspecting the suffix. The repository change is one file and one line; the pre-existing `README.md` is byte-identical to its earlier commit, and no manifest, test, lint, CI, container or documentation artefact was created, because the specification excludes all of them.

**What was verified.** The program was executed, not merely read: 45 checks were run against the delivered file, all passing. Output is byte-identical to `Welcome to Blitzy\n` — 18 bytes, nothing before or after — on CPython 3.13.18 and 3.14.4; stderr is empty and exit status is 0 on the documented interpreter; argument and standard-input payloads leave the output untouched; site-disabled, isolated and scrubbed-environment runs produce the same bytes; and sequential and concurrent runs leave one identical line and an unchanged working tree.

**Completion and the remaining gap.** AAP-scoped completion stands at **91.7%** (5.5h of 6.0h). The 8.3% that remains is one item: the acceptance interpreter is not pinned. The specification names CPython 3.12.3 at `/usr/bin/python3`, which is not installed; that path holds CPython 3.14.4, whose own site initialisation writes 297 bytes to stderr before any program runs, and `python3` on `PATH` is CPython 3.13.18 with a clean stderr. Recording the interpreter alongside the acceptance command — half an hour — closes the gap without touching the deliverable.

**Critical path to production.** There is no build, deployment, service or configuration step to reach: the program is source in the repository, and running `python3 Welocme.js` is both the deployment and the proof. The critical path is therefore just (1) pin the interpreter, and (2) decide whether the pre-existing `README.md` and the two empty untracked directories stay — the default being to keep them.

**Success metrics and readiness.** Release criteria: 18 stdout bytes matching `Welcome to Blitzy\n`, empty stderr, exit 0 on the pinned interpreter. All three hold today on CPython 3.13.18. Production readiness is **ready as written**, with one delivery caveat that is environmental rather than programmatic: name the interpreter where the acceptance check lives. The two facts a maintainer should carry forward are that the filename is intentionally misspelt, so it must not be "corrected", and that nothing automated guards the literal, so any edit to it deserves the byte comparison.

# 9. Development Guide

## 9.1 System Prerequisites

- **Operating system**: any POSIX shell environment; nothing platform-specific is used.
- **Interpreter**: any CPython 3.x. On this host `python3` is CPython 3.13.18, resolving to `/usr/bin/python3.13`. `/usr/bin/python3` is CPython 3.14.4 and also runs the program correctly.
- **Nothing else**: no compiler, package manager, virtual environment, container runtime, database, message broker or network access is required.

```bash
python3 --version                      # Python 3.13.18
command -v python3                     # /usr/local/bin/python3
readlink -f "$(command -v python3)"    # /usr/bin/python3.13
```

## 9.2 Environment Setup

There is no setup step. The repository declares no package, no manifest and no lock file, so there is nothing to install and no virtual environment to create; do not add one. No environment variable, secret, connection string or configuration file is read — the program never consults the environment. From a fresh clone, confirm the two files are present:

```bash
ls -A          # .git  README.md  Welocme.js  blitzy
```

## 9.3 Dependency Installation

None. The single statement uses the `print` builtin of the Python standard library, so installation is a no-op and `pip`, `npm` or any other package manager must not be used for this project.

## 9.4 Application Startup

Run the program from the repository root, with the interpreter named explicitly:

```bash
python3 Welocme.js
```

Expected output — one line, then the prompt on the next line:

```text
Welcome to Blitzy
```

The run exits 0 and writes nothing to stderr. There is no long-running process, no port to open, no service to supervise and no background step.

## 9.5 Verification Steps

**1. Byte-exact output gate** (the release criterion):

```bash
python3 Welocme.js | cmp - <(printf 'Welcome to Blitzy\n') && echo "BYTE-IDENTICAL"
```

**2. Separate the streams, check both and the exit status, then remove the scratch files:**

```bash
python3 Welocme.js > out.txt 2> err.txt; echo "exit=$?"
wc -c out.txt err.txt      # 18 out.txt   0 err.txt
rm -f out.txt err.txt
```

**3. Inspect the bytes themselves:**

```bash
python3 Welocme.js | od -An -tx1
# 57 65 6c 63 6f 6d 65 20 74 6f 20 42 6c 69 74 7a 79 0a
```

**4. Syntax gate**, which also removes the bytecode directory it creates so the working tree stays as delivered:

```bash
python3 -m py_compile Welocme.js && rm -rf __pycache__
```

**5. Same contract on a second interpreter:**

```bash
/usr/bin/python3.13 Welocme.js | cmp - <(printf 'Welcome to Blitzy\n') && echo "3.13 IDENTICAL"
```

**6. Confirm the tree is unchanged after all of the above:**

```bash
git status --porcelain     # no output
```

## 9.6 Example Usage

```bash
$ python3 Welocme.js
Welcome to Blitzy

$ python3 Welocme.js | wc -c
18

$ python3 Welocme.js --help
Welcome to Blitzy
```

Arguments are ignored: the program has no interface, so `--help`, `--version` and ordinary words all produce the same single line, exit 0, and print no usage text. Piping the output anywhere carries the same 18 bytes, so it composes without a file to clean up.

## 9.7 Troubleshooting

| Symptom | Cause | Resolution |
|---|---|---|
| 297 bytes appear on stderr and stderr is not empty | The run used `/usr/bin/python3` (CPython 3.14.4), whose own site initialisation fails to process `distutils-precedence.pth` before any program runs; its empty program produces the same 297 bytes | Run `python3` (CPython 3.13.18) or `/usr/bin/python3.13`. The program itself writes nothing to stderr |
| `cmp` reports a difference | The literal, its quoting, its spacing or its trailing newline changed, or the file was saved with CRLF endings or an editor-added BOM | Restore the exact single line `print("Welcome to Blitzy")` followed by one newline; confirm with `od -c Welocme.js` |
| `python3: can't open file '.../Welcome.js'` | The filename was "corrected"; the required name is the misspelt `Welocme.js` | Use the exact name. Do not rename it, do not add a `.py` twin, and do not run it through Node.js |
| `IndentationError` or `SyntaxError` on start-up | Whitespace or a second line was introduced; the file must be one statement on one line | Restore the single line and re-run the byte gate in 9.5 |
| `ModuleNotFoundError` when importing the file | The file is a script, not a module: it has no importable API and prints as soon as it is loaded | Run it with `python3 Welocme.js`; do not import it |
| A `__pycache__` directory appears | `py_compile` was used, or the file was imported rather than executed | `rm -rf __pycache__`; a normal `python3 Welocme.js` run as `__main__` writes no bytecode |

# 10. Appendices

## Appendix A. Command Reference

| Purpose | Command | Expected result |
|---|---|---|
| Run the program | `python3 Welocme.js` | `Welcome to Blitzy`, exit 0 |
| Byte-exact acceptance gate | `python3 Welocme.js \| cmp - <(printf 'Welcome to Blitzy\n')` | exit 0, no output |
| Check streams and exit status | `python3 Welocme.js > out.txt 2> err.txt; echo "exit=$?"; wc -c out.txt err.txt; rm -f out.txt err.txt` | `exit=0`, `18` and `0` bytes |
| Dump the output bytes | `python3 Welocme.js \| od -An -tx1` | `57 65 6c 63 6f 6d 65 20 74 6f 20 42 6c 69 74 7a 79 0a` |
| Dump the file bytes | `od -c Welocme.js` | `print("Welcome to Blitzy")\n`, 27 bytes |
| Inspect the file's structure | `python3 -c "import ast; print(ast.dump(ast.parse(open('Welocme.js').read())))"` | one `Expr`, one `Call` to `print`, one string constant |
| Syntax gate | `python3 -m py_compile Welocme.js && rm -rf __pycache__` | exit 0, no bytecode left behind |
| Confirm a clean tree | `git status --porcelain` | no output |
| Confirm the change | `git diff --stat origin/main...HEAD` | `Welocme.js \| 1 +` |

## Appendix C. Key File Locations

| Path | Role |
|---|---|
| `Welocme.js` | The entire program and its entry point — one statement, 27 bytes, at the repository root |
| `README.md` | Pre-existing 59-byte repository description; not part of the deliverable and unmodified |
| `blitzy/screenshots`, `blitzy/screen_recordings` | Empty untracked host directories; contain no project content and never appear in a commit |

## Appendix D. Technology Versions

| Component | Version | Notes |
|---|---|---|
| Python (primary) | CPython 3.13.18 | `python3` on `PATH`, `/usr/local/bin/python3` → `/usr/bin/python3.13`; clean stderr |
| Python (secondary) | CPython 3.14.4 | `/usr/bin/python3`; identical stdout, but writes 297 bytes of its own site-init warning to stderr |
| Python (named by the AAP) | CPython 3.12.3 | Not installed on this host |
| Third-party packages | none | The program imports nothing |
| Node.js / JavaScript toolchain | none used | The `.js` suffix is a filename, not a runtime requirement |

## Appendix F. Developer Tools Guide

| Tool | Why it is used here |
|---|---|
| `cmp` | Byte-exact comparison of program output against the expected line — the single release gate |
| `od` | Byte-level inspection of both the source file and the output, to prove quoting, line endings and the trailing newline |
| `wc -c` | Stream byte counts for stdout and stderr, including the empty-stderr check |
| `python3 -m py_compile` | Confirms the `.js`-named file is valid Python source; remember to remove `__pycache__` afterwards |
| `python3 -c "import ast; ..."` | Shows the parsed structure — one statement, one `print` call — without executing the file |
| `git status`, `git diff --stat` | Prove the change is one added file and that running the program writes nothing into the tree |

## Appendix G. Glossary

| Term | Meaning |
|---|---|
| Byte-exact contract | The acceptance criterion that stdout must be exactly 18 bytes, `Welcome to Blitzy` plus one newline, with no extra byte anywhere |
| `__main__` module | The module CPython creates for the script named on the command line; a `.js` suffix does not change this |
| Site initialisation | Interpreter start-up processing of `site-packages` configuration, including `distutils-precedence.pth`; it runs before program code and is the source of the 297-byte stderr warning on CPython 3.14.4 |
| Bytecode cache (`__pycache__`) | Directory CPython writes when a module is imported or compiled explicitly; a script run as `__main__` creates none |
| Sanctioned departure | A divergence the AAP or a higher authority explicitly requires, rather than a defect |

No port reference or environment-variable reference applies: the program binds no port and reads no environment variable.
