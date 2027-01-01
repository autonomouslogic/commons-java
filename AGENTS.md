<!-- BEGIN shared AGENTS.md (synced from https://github.com/autonomouslogic/AGENTS.md, latest commit 2026-12-20T08:44:09Z, edit the source instead) -->
## Start here
- Read the README first. It covers what the project is, how to use it, and its policies. Don't copy README content into this file.
- Keep this file current. If a change affects anything it describes, update it in the same change. Remove stale information. Don't append corrections.
- If you change user-facing behavior, update the README in the same change.

## Design
- **[YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it) (You Aren't Gonna Need It).** Build only what the current task needs. Don't add speculative abstractions, config options, parameters, or extension points for later. Delete dead code instead of keeping it in case it's needed later.
- **[DRY](https://en.wikipedia.org/wiki/Don't_repeat_yourself) (Don't Repeat Yourself).** Every piece of knowledge lives in one place. Before you write a helper, look for an existing one. Extract duplicated logic, but don't merge code that only looks alike and changes for different reasons.
- **[KISS](https://en.wikipedia.org/wiki/KISS_principle) (Keep It Simple, Stupid).** Choose the simplest design that works. Prefer plain functions and straight control flow over clever abstractions.
- **Always be refactoring.** Existing code isn't sacred. If the code you touch is wrong, confusing, or fights your change, rewrite that part instead of adding a workaround. Keep the refactor inside the area you're working in, and cover it with tests.
- **Short functions with few parameters.** Each function does one thing. If describing it needs the word "and", split it. Keep parameter lists to three or four at most. Group related values into a struct, or pass the config section instead of its fields.
- Split files that grow large or cover several concepts. Group related code into small, focused modules instead of appending to one big file. When you work in an oversized file, split it.

## Code style
- Write self-explanatory code. Sensible names are better than comments.
- Keep comments to a minimum. Add one only when a non-obvious operation is coming up or the logic is tricky. Don't restate what the code says.
- Don't reference planning documents or decision IDs in comments, such as "decision 16" or "Phase 2". Planning documents get deleted once a feature ships, so the pointer rots. If the reasoning matters, write the reasoning into the comment.
- Be concise everywhere.
- Don't end log messages with `...`.
- Don't add dependencies without a clear need.

## Tests and bugs
- When fixing a bug, write a test that reproduces it first. Confirm that it fails, then implement the fix and confirm that it passes.
- Don't run tests that need external credentials, cloud resources, or paid services without asking first.

## Commits
- Use Conventional Commits: `type: summary` or `type(scope): summary`.
- Use a single line. No body text, bullet points, or long explanations. Say what changed and why, briefly.
- Use the imperative mood and a capitalized summary, under 72 characters. For example: `fix: Retry requests on server errors`.
- Types: `feat` is a minor release. `fix` and `perf` are patch releases. `refactor`, `test`, `docs`, and `ci` don't release. `chore` covers tooling and dependency updates. Where automated release tooling is used, `!` or `BREAKING CHANGE` makes a major release. Check the repo's release config for anything else.
- Don't add co-author trailers, session links, or attribution lines.

## Breaking changes
- Changes that remove something, or alter behavior users rely on, need the maintainer's approval before you choose a commit type or open a PR.

## Pull requests
- Keep PRs focused. Don't include unrelated changes or drive-by reformatting.
- Run the test and lint commands before opening a PR. If you can't run one here (no Docker daemon, no credentials), say so in the PR description. Don't claim it passed.
- PR titles go into the release notes, so keep them short. Use the Conventional Commits prefix and the past tense, for example `fix: Fixed retry on server errors`. If the title says what was added or shown, drop the verb and name the thing: `feat: Settings page`.
- PR description: concise, no fluff. State the problem and the solution. Include evidence (test output, before and after). Assume the reader knows the existing code.
- Preserve branch history on PRs.
- Don't add attribution lines such as "Generated with ..." to PR descriptions or comments.
- When you open a PR at the user's request, watch its CI pipeline until it finishes.
- Reviews can arrive after you open a PR. Fix the real problems, reply to the comments, and resolve the threads you addressed.
- Never merge a PR yourself, never enable auto-merge, and don't approve PRs.

## Generated and vendored files
- Never hand-edit generated files. Change the generator, then regenerate.
- Don't edit lockfiles unless the change requires it. Dependency updates are normally handled by a dependency update bot, so don't bump versions by hand unless the change needs it.
- Vendored third-party code: don't edit or reformat it. Refresh it with the repo's update command.

## Writing
- Always write toward Simplified Technical English. It is a guide, not a strict standard, so follow it as closely as you can. Use terse, plain sentences in the active voice. Use one idea per sentence. Cut words that add nothing.
- Don't join clauses with semicolons. Write two sentences.
- Don't use em-dashes. Use a comma, parentheses, or a new sentence.
- Don't write lists of exactly three items for rhythm.
- Avoid AI-sounding prose. Skip "not just X but Y" constructions, filler openers and inflated wording. Write the way a person would.
- These rules apply to all text: comments, docs, log messages, commit messages, and PR comments.
<!-- END shared AGENTS.md -->

# AGENTS.md

Read `README.md` first: it describes each public component and its usage. This file covers what the README doesn't.

## Project

- Single-module Gradle library, published to Maven Central as `com.autonomouslogic.commons:commons-java`.
- Compiles to Java 21; CI builds on JDK 25.
- Version comes from git tags (git-sensitive semantic versioning plugin); don't set it in `build.gradle`.
- Dependencies:
  - Guava is an `implementation` dependency (used by `ConcatCollection`).
  - RxJava 3 is `compileOnly`: consumers bring their own. Nothing outside `rxjava3` may reference RxJava.
  - No other runtime dependencies. Avoid adding any.
- CI (`build.yml`) runs `test`, `javadoc` and `jacocoTestReport`; `spotless.yml` runs `spotlessCheck`. Javadoc runs with `-Xdoclint:all,-html,-missing`, so broken `{@link}`s and bad tags fail the build. Run `./gradlew javadoc` after touching Javadoc.

## Components

All code lives under `com.autonomouslogic.commons`. Utility classes are static-only with a private constructor.

- `ListUtil`, `SetUtil`: static helpers. `ListUtil.concat` returns a `ConcatList`.
- `collection.ConcatCollection` (package-private, abstract) and `collection.ConcatList`: read-only views over several lists. The outer list is copied, the inner lists are not, so changes to them show through. `get` and `size` walk all lists (O(number of lists)). `containsAll`, `toArray`, `listIterator`, `subList` and all mutators throw `UnsupportedOperationException`.
- `ResourceUtil`: thin wrapper over `Class.getResourceAsStream` that throws `FileNotFoundException` instead of returning null.
- `Stopwatch`: not thread-safe. Starts running on creation.
- `cache.CachedSupplier`: not thread-safe; caches null.
- `config.Config`: Lombok `@Builder`. Reads `System.getenv()` on every `get()`, nothing is cached. Setting both `NAME` and `NAME_FILE` throws. File values are trimmed; empty values count as unset. A default value and a default method together throw only when the default is reached.
- `config.ConfigParser`: functional interface for custom types. `config.DefaultConfigParsers` maps the built-in types; add new built-in types there and to the `Config` Javadoc.
- `concurrent.VirtualThreads`: `callAll` and `runAll` keep at most `maxConcurrency` tasks in flight, pulling lazily from the iterator. On the first failure they `shutdownNow`, attach other failures as suppressed and rethrow the `ExecutionException`. `onVirtualThread` rethrows task exceptions unwrapped via `sneakyThrow`. `checkIsVirtual` throws `NotVirtualThreadException`.
- `rxjava3.Rx3Util`: the public entry point for everything RxJava. Implementations live in `rxjava3.internal` (public for access, not API) or as standalone transformers:
  - `toSingle`, `toMaybe`, `toCompletable`: wrap failures in `ExecutionException`; disposing cancels a `CompletableFuture`. `toCompletable` only wraps failures that have a cause.
  - `internal.ErrorWrap*Transformer`: tracks upstream errors in an instance field, so each `wrapTransformerErrors` result should be applied to only one stream.
  - `internal.OrderedMerger`: turns each source into a blocking iterator on the `io` scheduler and emits on `computation`. Disposal is not implemented.
  - `internal.ZipAll`: pads each source with endless `Optional.empty()` and stops when all are empty.
  - `WindowSort`: buffers `minWindowSize` items, sorts and emits everything except the last `minWindowSize`. Output is fully sorted only if no item is more than `minWindowSize` positions out of order.
  - `internal.CheckOrder`: errors when an item is less than the previous one; equal items pass.

## Tests

- JUnit 6 Jupiter, with Mockito, commons-io and junit-pioneer available. Tests mirror the main package layout, one `<Class>Test` per class (`Rx3Util_OrderedMergeTest` splits out `orderedMerge`).
- `ConfigTest` sets environment variables with junit-pioneer's `@SetEnvironmentVariable`; this needs the `--add-opens` JVM args in `build.gradle`.
- Contextual fixtures go in `src/test/resources/<package path>/<TestClass>/` (see `ResourceUtilTest`).

## Adding a component

- Add a README section in the existing format (description, short example, Javadoc and source links), kept in alphabetical order.
- Public API needs Javadoc that passes doclint.
- Follow the existing style: static utilities, simple implementations, no new dependencies.

## Workflow

- After every change, run `./gradlew spotlessApply` and make sure everything compiles.
- Run tests with `./gradlew test`.
- Never edit `CHANGELOG.md`; semantic-release writes it.
- Never run `publish.sh`.

## Code style

- Lombok is configured with chained accessors (setters return `this`); follow `lombok.config`.

## Git and PRs

- Never force-push.
- PR titles are conventional commits (enforced by `semantic-pr.yml`).
