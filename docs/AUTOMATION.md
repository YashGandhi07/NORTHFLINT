# Automation

Everything runs on GitHub-hosted runners, so no computer of yours needs to be
on. Checks are read-only. The only automatic change to `main` is a dependency
update: Dependabot's grouped minor and patch updates merge themselves once
every CI job passes. Major versions wait for a person.

| What | When (UTC) | Checks |
|---|---|---|
| `ci.yml` | pull requests, pushes to `main` | lint, types, tests, builds, migrations |
| `assurance.yml`, dependency scan | daily 09:37 | `pip-audit` and `npm audit` |
| `assurance.yml`, sanitizers | Sundays 11:07 | C++ tests under ASan + UBSan, then TSan |
| `assurance.yml`, security mutants | Sundays 11:07 | every protection in `backend/tools/security_mutants.json` is still guarded by a test |
| `dependabot.yml`, npm and pip | daily, npm 11:41 and pip 23:53 | releases at least 7 days old; minor and patch updates merge after CI passes |
| `dependabot.yml`, actions | monthly | opens pull requests for you to merge |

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
- **Stop automatic merging:** delete the `merge-dependency-updates` job in
  `ci.yml`. Update pull requests then wait for you.
- **Stop dependency pull requests:** delete `.github/dependabot.yml`.

GitHub turns off scheduled workflows in a public repository after 60 days
without repository activity; enable them again from the Actions page.

## Cost

Standard GitHub-hosted runners are free for public repositories. If this
repository became private, runs would count against the account's included
minutes.
