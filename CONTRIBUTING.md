# Contributing to Glimmer

Volunteer contributions are welcome. A small bug fix, accessibility improvement, test, or documentation update is a good first PR.

1. [Fork the public repository](https://github.com/projectatomai/glimmer/fork), clone your fork, and create a branch for your change. Don’t push directly to the upstream `main` branch.
2. Make one focused change and run the relevant checks below. Use sample data. Never include secrets, private records, signing credentials, or files you don’t have permission to share.
3. [Open a pull request](https://github.com/projectatomai/glimmer/pulls) from your fork’s branch to this repository’s `main`. Explain what changed, why, and how you tested it. Mention anything you couldn’t test and attach screenshots if they clarify a UI change. A maintainer reviews changes before merging.

## Local checks

See the [README build instructions](README.md#build-it-yourself). Open `native/Glimmer.xcodeproj` in Xcode and run the **Glimmer** scheme on My Mac or a simulator. Run the relevant UI tests and see [native checks](native/README.md#checks). Local development works without iCloud.

Prefer testing, design, or documentation help without a PR? See the [volunteer app-support roles](https://jobley.ai/volunteer/#app-support) or [Project ATOM’s open-source app directory](https://projectatom.ai/apps#open-source).
