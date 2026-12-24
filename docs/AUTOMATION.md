# Automation

Everything runs on GitHub-hosted runners, so no computer of yours needs to be
on. No workflow has write access to the repository: they report, and a person
decides what to change. Nothing commits, merges or opens issues.

| What | When (UTC) | Checks |
|---|---|---|
| `ci.yml` | pull requests, pushes to `main` | lint, types, tests, builds, migrations |
| `assurance.yml`, dependency scan | daily 09:37 | `pip-audit` and `npm audit` |
| `assurance.yml`, sanitizers | Sundays 11:07 | C++ tests under ASan + UBSan, then TSan |
| `assurance.yml`, security mutants | Sundays 11:07 | every protection in `backend/tools/security_mutants.json` is still guarded by a test |
| `dependabot.yml` | monthly | opens grouped update pull requests; CI must pass and you merge them |

The sanitizer and mutant jobs also run on pull requests that touch `cpp/`, the
mutation tool or the workflow itself.

## When a scheduled run fails

- **Dependency scan:** an advisory was published. Update the named package in
  a pull request. `npm audit` fails only for high and critical advisories.
- **Sanitizers:** the log shows the faulting stack. Reproduce it with the two
  commands in the job's Build step.
- **Security mutants:** a protection can be removed without any test failing.
  Add the missing test. Do not delete the mutant.

## Run, pause or disable

- **Run now:** Actions → Assurance → Run workflow.
- **Pause:** Actions → Assurance → `…` → Disable workflow. Enable it from the
  same menu. From a terminal: `gh workflow disable assurance.yml`.
- **Stop dependency pull requests:** delete `.github/dependabot.yml`.

GitHub turns off scheduled workflows in a public repository after 60 days
without repository activity; enable them again from the Actions page.

## Cost

Standard GitHub-hosted runners are free for public repositories. If this
repository became private, runs would count against the account's included
minutes.
