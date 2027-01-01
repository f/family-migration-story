# Evals

Two test cases for the `family-migration-story` skill:

- `gedcom-research-report`: GEDCOM file to researched dossier and HTML report.
- `turkish-video-from-tree`: family tree to narrated Turkish map video.

Each case has:

- `prompt.md`: the user prompt. The frontmatter holds Claude Code run settings.
- `case.yaml`: the expected outcome.
- `place-files.sh`: copies the input files from `files/` into the work directory.
- `graders/`: one check per file, graded against the run's trace and output files.

## Claude Code

Run the cases with `claude plugin eval`.

## OpenCode

OpenCode has no eval runner, so run a case by hand in an empty directory:

```bash
repo=/path/to/family-migration-story
case=gedcom-research-report   # or turkish-video-from-tree
work=$(mktemp -d) && cd "$work"
bash "$repo/evals/$case/place-files.sh"
cat > opencode.jsonc <<EOF
{
  "\$schema": "https://opencode.ai/config.json",
  "skills": ["$repo/skills"],
  "websearch": { "provider": "random" },
}
EOF
opencode run --auto --archived --format json \
  "$(awk 'f>=2; /^---$/{f++}' "$repo/evals/$case/prompt.md")" > trace.jsonl
```

- `awk` drops the frontmatter, so only the prompt body is sent.
- The `websearch` setting skips the first-use prompt that asks for a search provider. See [Web search](https://opencode.ai/docs/websearch).
- Add `--model <provider>/<model>` to choose the model.
- This run does not apply `max_turns`, `timeout_seconds` or `allowed_tools` from `prompt.md`.

To grade the run, check `trace.jsonl` and the files in `$work` against `expected_outcome` in `case.yaml` and against each file in `graders/`.
