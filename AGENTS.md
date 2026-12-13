# D2V Agent Guidelines

## Code Style

- No code comments. Name functions, variables, and types so the code explains itself; a reader should never need a comment to understand what something does or why.
- A self-documenting name states what it actually checks or does, not a generic verb. `verify_srt` tells a reader unfamiliar with the project nothing; `assert_srt_has_well_formed_cues` does. Prefer the specific claim over the generic action every time.
- Declare every literal value that carries meaning as a named constant or variable: timeouts, poll intervals, ports, addresses, URLs, paths, file names, voice IDs, document names, expected messages and thresholds. The name documents what the value is for. Declare it once, in the narrowest shared place every user can reach, and refer to it from there.
- Define anything used in more than one place once, in a shared location, and reuse it: helpers, request field sets, polling loops, assertions and constants. Shared test code lives in `d2v-headless-api-tests/src/lib.rs`; a value or helper used by a single test file lives at the top of that file.
- Give every item the narrowest visibility that still lets each user reach it: private unless another module or crate uses it, and `pub` only for what another crate imports. The compiler reports unused private items, so narrow visibility is what catches dead code. Shared code keeps its single shared definition at the narrowest visibility all its users can reach.
- Code compiles with zero errors and zero warnings. `d2v-headless-api-tests/Cargo.toml` sets `[lints.rust] warnings = "deny"`, which turns every warning into a build failure; fix the cause of a warning, and keep that setting in place.

## Testing

- `d2v-headless-api-tests/` is a Rust integration test suite covering the headless API's happy paths and failure cases, run against a live instance with no mocking. See [Testing](README.md#testing) for the required environment variables and how to run it.
- Tests run one at a time (`.cargo/config.toml` sets `RUST_TEST_THREADS=1`), since they share the same `temp/`/`output/` folders and the single-worker Kokoro TTS service a real conversion would use. Never remove that setting or run the suite with a higher thread count.
- The same file sets `jobs = 1`, so the build compiles and links one test binary at a time. Linking every binary at once exhausts the memory of an 8 GB machine running the D2V services. Never pass `--jobs` or remove that setting.
- When changing workflow behavior that a test covers, run the relevant test file against the live system afterward and confirm it still passes before considering the change done.

## n8n Workflow Preferences

- Keep every Docker n8n node in the single `d2v-workflow-main` workflow, including error handling: its `Conversion Failed` Error Trigger runs because the workflow names itself as its own Error Workflow. Ask the user before creating any other workflow.
- Do not suggest Execute Command nodes or Code nodes in n8n workflows. Use built-in nodes only. Expressions inside node fields (e.g. Edit Fields) are fine.
- Do not edit the exported workflow JSON file directly, and do not make workflow edits by clicking through the n8n UI in the browser (slow and error-prone: CodeMirror's auto-bracket-closing can silently corrupt expression edits). Make all workflow edits using the n8n MCP tool (e.g. `n8n_update_partial_workflow`). Use the browser only for live testing and verification of a running workflow, never for making edits.
- In the browser, open the Docker n8n at `http://127.0.0.1:5678` and the bare-metal n8n at `http://localhost:5679`. Browsers scope cookies by host and ignore the port, and both instances use the same session cookie, so two instances on one host name sign each other out. Separate host names keep both signed in at once.
- When inspecting files, read them directly with the Read tool. Do not use commands or scripts (e.g. python3, grep, jq) to parse them.

## Writing Style

- Every title and heading in a markdown file uses title case: capitalize the first and last word and every major word; keep articles, coordinating conjunctions, and short prepositions (a, an, the, and, but, or, nor, for, so, yet, as, at, by, in, of, on, to, up, off, out, via) lowercase unless they open or close the title, or follow a colon. Leave established casing for product and technical names alone (n8n, ffmpeg, macOS, iOS) rather than force-capitalizing them. Leave verbatim quoted text (e.g. an exact error message) untouched.
- No em dashes (—) in user-facing messages (form descriptions, error messages, labels, dropdown option text, etc.), or in GitHub issues, pull requests, or comments. Use a comma, period, colon, or plain hyphen instead, whichever reads most naturally.
- In documentation, commit messages, or any other written content, never state what something doesn't do, doesn't contain, or isn't. This includes comparative phrasing that implies the same thing, like "rather than X", "instead of X", "without X", "not just X", or "no X". State only what it actually is or does.
- Never use "real", "actual", "genuine", "tested" or similar meaningless emphasis as a qualifier, in documentation, commit messages, or any other written content. If something needs distinguishing, name what it's being distinguished from; otherwise drop the word entirely.
- Don't frame a requirement as a choice between two options when only one side is real (e.g. "keep this running in the background" falsely implies a meaningful "foreground" alternative exists). State the actual requirement directly instead.
- Don't list self-evident or trivial options as if they were meaningful guidance (e.g. "run it in a terminal tab" as a way to keep a service running). Only state specifics that are actually non-obvious or that this repo itself provides.
- Instructions tell the user what to do, never what not to do or what they don't need to do. If a row/step has no action, state the action that applies instead of noting the absence of one (e.g. "Run Continue mode again", not "Nothing to delete").
- Any instructions anywhere in this repo (installation steps, usage guides, troubleshooting, code comments that walk through a procedure) tell the reader what to do to get something running or working, not how it works internally. When a Nix module or service already handles a component fully on its own, omit that component from the instructions entirely rather than explaining the mechanism (what it clones, builds, or downloads) or noting that no action is needed.
- When a numbered step in a procedure covers more than one action, split it into its own separate numbered steps instead of packing it into one dense paragraph or burying the extra actions as sub-bullets underneath a single number. Each numbered step is one action.
- When a step's command is identical on every platform but runs in a different place, show the command once and name where to run it on each platform in the step's own sentence, e.g. "Pull a vision-capable Ollama model, in a terminal on macOS and NixOS or in PowerShell on Windows, for example:".
- Format the same kind of term consistently within a list or sentence, in any markdown file in this repo: if one package, command, option, or file name in a group gets backticks, every other item of that same kind in that group gets them too, not a mix of plain text and code formatting.

## Installation Instructions

- Installation steps tell the reader how to install and set up the software: what to run, what to configure, what to click. They never describe architecture (what talks to what, how a component works internally) or normal usage (what a feature does once the thing is installed, what a day-to-day workflow looks like). That content belongs in [Architecture](README.md#architecture) or [Usage](README.md#usage) instead.
- For installing anything not part of this repo (not a Nix config, script, or other file checked in here), prefer linking to that thing's own official documentation over spelling out exact install commands, to the greatest extent possible. Official docs stay current as install methods change; hardcoded steps here don't. Don't add the install command alongside the link either, even as a convenience: it's just as likely to go stale, and there's no one keeping this file updated as each dependency's install instructions change.
- Link text should match the linked page's own title or main heading, not a paraphrase of it.

## Dockerfile Package Pins

- `nemo-normalizer/Dockerfile` pins `gcc` and `python3-dev` to exact apt versions for build reproducibility. When `python:3.10-slim`'s Debian release moves on and the pinned versions stop resolving, run `docker run --rm python:3.10-slim bash -c "apt-get update -qq && apt-cache policy gcc python3-dev"` against the current base image and update the pins to the versions it reports as `Candidate`.

## Commit Messages

- Base commit messages and pull request descriptions only on the diff itself. Read the actual code changes and describe those; never factor in anything from the conversation that produced them (what was investigated, which approach was tried first, why a change was made, who asked for it). If the diff doesn't show it, it doesn't belong in the message.
- Only include sections the user actually asked for. A pull request description needs a summary of the change; add a test plan, checklist, or any other section only when the user asks for one, not by default.
- Never truncate or abbreviate a word in the title (e.g. "dedup" for "deduplication", "config" for "configuration"). Spell it out in full.
- Keep the title at or under 50 characters, 72 as a hard ceiling. GitHub and most git tools truncate titles past ~72 characters with an ellipsis, and that cut lands mid-word regardless of what you wrote — a title that's too long causes exactly the mid-word truncation this file already forbids, just via the renderer instead of your own wording. If spelling a word out in full would push the title past the ceiling, cut other content from the title and move it to the body instead; never shorten a word to make it fit.
- Never state the current state of a specific machine or instance (e.g. "still unpublished in n8n") — that's true only right now, on one system, and is wrong or irrelevant the moment anything changes or anyone else reads the history.
- Never describe how the commit was produced (exported via MCP vs. the UI, typed by hand vs. generated) or who asked for it and when. The commit message documents the change, not the circumstances of making it.
- Never add a `Co-Authored-By` trailer or any other AI-attribution line.
