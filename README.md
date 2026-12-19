# Claude Code skills

Skills I wrote and use daily with [Claude Code](https://claude.com/claude-code) (and Codex), mostly
for building games and software where **the agent writes the code and a person is the scarce
resource**.

The thread running through them: an agent's bottleneck is not how much code it writes, but how
much of its own work it can *prove* without a human saying "run it and tell me if it looks right".
So each skill turns a class of silent failures (the game that works, but not as intended; the
test that always passes; the architectural boundary that erodes in three sessions) into something
the agent can check by itself, before it says "done".

Every lesson in them is dated and traced to the project where it was measured (CampCrawler,
flipper-boom, Boomlitude and others), not copied from a style guide.

> The skills themselves are written in **Portuguese**. This page is in English so you can tell
> what each one does; see the [Portuguese summary](#resumo-em-português) below.

## The skills

### Games built by agents

| Skill | What it does |
|---|---|
| [`jogos-ai-first`](jogos-ai-first/SKILL.md) | Engine-agnostic decision method: the zero rule (the bottleneck is what only a person can verify), engine choice, project start by stop gates, refutable experiments with stop criteria fixed in advance, risk matrix and the agent's decision box. The code and verification patterns live in each engine skill; ADRs and fitness functions in depth, in `arquitetura-ai-first`. Grounded in a measured study of one agent building the same mobile game in Godot, Unity and Defold. |
| [`ai-first-godot`](ai-first-godot/SKILL.md) | Godot 4: engine-free domain in `RefCounted`, a single input adapter, seeded RNG, JSON event logs, and a verification gate that imports, compiles everything, runs the specs and reads the log instead of trusting the exit code. |
| [`ai-first-defold`](ai-first-defold/SKILL.md) | Defold: pure-Lua domain, engine-free test suite on LuaJIT and Lua 5.x, LuaLS, `bob` builds, robot-driven runs, Automation Bridge and editor API scripts. |
| [`ai-first-love`](ai-first-love/SKILL.md) | LÖVE (love2d): the scene as a **draw list**, so visual bugs become data the agent can test (layout invariants, pixel sampling, per-frame replay and diff), plus a custom `love.run`, headless passes under Xvfb and Android notes. |

The engine skills share two single-source lesson files ([`gerais-de-jogo.md`](gerais-de-jogo.md)
and [`gerais-de-lua.md`](gerais-de-lua.md)) that [`distribuir.py`](distribuir.py) copies into
each skill and checks for drift, with its own test suite in [`tests/`](tests/).

### Software engineering

| Skill | What it does |
|---|---|
| [`arquitetura-ai-first`](arquitetura-ai-first/SKILL.md) | Architecture decisions for agent-built backends and full-stack apps: drivers before technology, module boundaries drawn from subdomains and bounded contexts, trade-off analysis, numbered ADRs, each decision turned into an executable fitness function in CI and a rule in `AGENTS.md`, including TDD and refactoring with an agent. |
| [`code-audit`](code-audit/SKILL.md) | Audits PRs, local diffs and bug reports with verifiable evidence; evidence outranks the author's description, even when the author is another agent. Fixing is a separate mode that requires explicit approval. |
| [`python-on-rails`](python-on-rails/SKILL.md) | Rails for agent-written Python: what holds in every project (uv with a lockfile, a fixed ruff rule set, strict basedpyright that fails on warnings, pytest with tests seen failing first, a single `make check` gate shared by the agent, the Stop hook and CI, typed data, explicit errors, config validated at startup, dependency audit, suppressions only with a written reason), what is a default with a declared exit (`src/` layout, a pure domain enforced by import-linter), what each project decides, and FastAPI and Django references, all measured on throwaway projects. |
| [`revisao-de-codigo`](revisao-de-codigo/SKILL.md) | Read-only first-pass code review for bugs, logic errors and objective `AGENTS.md`/`CLAUDE.md`/ADR compliance using parallel review fronts and independent false-positive validation (confidence ≥ 80). Works across Antigravity (Gemini), Codex and Claude Code, feeding `revisao-engenharia` and `code-audit`. |
| [`revisao-engenharia`](revisao-engenharia/SKILL.md) | Read-only second-pass engineering review covering security, performance and resource usage, edge-case/concurrency correctness and high-impact maintainability, with severity-ranked findings and verdict. Standalone adaptation complementing `revisao-de-codigo` and feeding `code-audit`. |
| [`seguranca-ai-first`](seguranca-ai-first/SKILL.md) | Security for agent-built apps that hold secrets or personal data, drive a logged-in browser or parse files from outside: name the attacker before choosing a defense, then close the four shortcuts measured on throwaway apps that survived one to four rounds of code review and audit (outside files parsed in the process that holds the secret, world-readable databases, a browser without sandbox because of a library default, passwords taught on the command line), each with a fix and a test the agent runs by itself. |

### Security testing

| Skill | What it does |
|---|---|
| [ai-first-pentest](ai-first-pentest/SKILL.md) | Runs authorized lab, bug bounty, internal and consulting tests with live scope checks, command explanations, evidence and reporting briefs. |

### Working with other models

| Skill | What it does |
|---|---|
| [`delegar`](delegar/SKILL.md) | Keeps Claude Code as the only harness and stretches a short Claude plan by handing heavy, checkable work (tests, refactors, boilerplate, sweeping a large repo, a second opinion) to GPT through the Codex CLI and to Gemini, or Claude, through the Antigravity CLI, each billed to its own subscription. Claude writes a self-contained brief, runs the other agent non-interactively, reads only its final message and the diff, and verifies with tests before reporting who did what. Includes the measured trap where `agy -p` silently denies every shell command unless the settings carry an allow-list. |

### Fiction editing

| Skill | What it does |
|---|---|
| [`revisao-de-capitulo`](revisao-de-capitulo/SKILL.md) | Structural diagnosis of a finished chapter: open scaffolding notes, real-world fact checks, scene-by-scene function in the arc, and a keep / rewrite / cut decision. Never rewrites the author's prose. |
| [`revisao-de-livro`](revisao-de-livro/SKILL.md) | Second pass over a whole book's chapter reviews, looking for what only exists *between* chapters: unpaid promises, shifting internal rules, characters who vanish, the reader's engagement curve. |
| [`pega-mania`](pega-mania/SKILL.md) | Hunts the agent's writing tics that the author rejects in text he will narrate or publish (stating and denying in the same breath, suspense that only announces, questions the text answers itself, punchline fragments, closers that repeat), using one living list shared by every project, a grep pass and the `/humanizer` skill, and records each new tic he confirms with the real sentence and its rewrite. |

### Token triage in the browser

| Skill | What it does |
|---|---|
| [`olha-essa`](olha-essa/SKILL.md) | Quick, read-only triage of a pump.fun (Solana) memecoin open in the author's Chrome: reads the token page without touching it, cross-checks GMGN and the creator's profile in parallel tabs, and answers in two lines with a two-part grade: a letter from A to J for safety (J fails outright) and a number from 1 to 10 for potential, each point that moved the grade shown with its source. The grade is a count of the author's written criteria and never a recommendation to buy or sell. Instructions only, no code, with a budget of eight browser calls and reference cases to recheck when a limit changes. |

### Clinical study

| Skill | What it does |
|---|---|
| [`casos-ai-first`](casos-ai-first/SKILL.md) | Simulated patient built from a real, openly licensed case report in PubMed Central: the agent plays the patient without leaking the diagnosis (answers that carry no signal when the report is silent, preparation in a subagent, spoilers at the end of the case file), the user leads as the physician, and the correction grades against diagnostic criteria applied to the facts, not the authors' label, and against the guidelines the project has annotated. One method, one reference file per specialty: psychiatry today; pain and anesthesiology are stubs. Study material, not clinical advice. |

## Using them

Each folder with a `SKILL.md` is a self-contained skill. To use one in Claude Code, put the folder
in `~/.claude/skills/`:

```sh
git clone https://github.com/mateuscamp/claude-skills.git
cp -r claude-skills/ai-first-godot ~/.claude/skills/
```

How the repository itself is maintained (branches, generated copies, the Codex links) is in
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## Credits

- `jogos-ai-first` and `arquitetura-ai-first` distill their decision method from *Fundamentals of
  Software Architecture* and *Software Architecture: The Hard Parts* (Richards, Ford, Sadalage,
  Dehghani).
- The layered-testing references of `arquitetura-ai-first` and `python-on-rails` (double-loop TDD,
  the test pyramid, test doubles, functional tests) adapt *Test-Driven Development with Python*,
  3rd edition (Harry Percival), freely readable at obeythetestinggoat.com.
- The domain reference of `arquitetura-ai-first` (subdomain types, ubiquitous language, bounded
  contexts, context map, the tactical decision tree and the test shape per pattern) adapts
  *Learning Domain-Driven Design* (Vlad Khononov).
- `seguranca-ai-first` starts from an article by Fabio Akita on hardening a vibecoded Linux GUI app;
  its shortcut list was measured here, not taken from the article.
- `code-audit` adapts the `pr-audit`, `iss-audit` and `github-resolution` rules described in an
  article by Fabio Akita; it is an adaptation, not a copy of the original files.
- `revisao-de-codigo` adapts the multi-agent high-signal review workflow of Claude Code's
  `/code-review` and Anthropic's official `code-review` plugin (Apache-2.0) into a standalone,
  harness-agnostic Portuguese skill.
- `revisao-engenharia` adapts Anthropic's `engineering` plugin `code-review` skill into a
  standalone Portuguese engineering review skill.

## License

[GNU AGPL-3.0](LICENSE).

## Resumo em português

Skills próprias do Claude Code, escritas em português e usadas no dia a dia. Quatro são de jogo
feito por agente (`jogos-ai-first`, que é o método, e uma por motor: Godot, Defold e LÖVE), seis
de engenharia (`arquitetura-ai-first`, `code-audit`, `python-on-rails`, `revisao-de-codigo`,
`revisao-engenharia` e `seguranca-ai-first`), uma de trabalho com outros modelos (`delegar`, que
passa tarefa pesada ao GPT e ao Gemini para poupar a cota do Claude), duas de revisão de ficção
(`revisao-de-capitulo` e `revisao-de-livro`), uma de estudo clínico (`casos-ai-first`, paciente
simulado a partir de relato de caso real, com psiquiatria preenchida e dor e anestesiologia em esqueleto) e uma de triagem de memecoin no navegador (`olha-essa`, só leitura, sem recomendar compra nem venda). A ideia comum é fazer o agente provar sozinho o que
hoje só uma pessoa consegue verificar. Cada lição traz a data e o projeto em que foi medida. A
operação do repositório está no [`CONTRIBUTING.md`](CONTRIBUTING.md).
