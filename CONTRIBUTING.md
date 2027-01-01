# Contributing

## Add a project

1. Create a branch: `git switch -c my-project/init`
2. Copy the template: `cp -r project-template projects/my-project`
3. Fill in `projects/my-project/README.md`.
4. Add a `.gitignore` for your stack in the project folder. [github/gitignore](https://github.com/github/gitignore) has ready-made ones.
5. Add a row to the table in the root `README.md`.
6. Add a line to `.github/CODEOWNERS`.
7. Open a pull request.

Name the folder after the project, not its owner. Use lowercase words joined by hyphens.

## Rules

- Keep everything a project needs inside its own folder, including dependencies and lockfiles.
- Do not import code from another project.
- Change one project per pull request.
- Ask the owner before changing someone else's project.

## Naming

| What | Format | Example |
| --- | --- | --- |
| Branch | `<project>/<change>` | `hand-tracking/add-calibration` |
| Commit | `<project>: <change>` | `hand-tracking: add calibration` |
| Release tag | `<project>-v<version>` | `hand-tracking-v1.0.0` |

Delete branches after merging. To see one project's history, run `git log -- projects/<project>`.

## Do not commit

- **Secrets:** passwords, API keys, tokens. Put them in `.env`, which is ignored, and list the variable names in `.env.example`.
- **Participant data:** anything that could identify a study participant.
- **Large files:** datasets, recordings, builds, model weights. Store them elsewhere and link to them from the project's README.

Deleting a file later does not remove it from Git history.
