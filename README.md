# CLA Approved

This repository is used by KhulnaSoft to manage Contributor License Agreement (CLA) approvals for GitHub contributions.

It works alongside the [KhulnaSoft CLA Assistant](https://github.com/khulnasoft-bot/cla-assistant) to track and verify that contributors have signed the required CLA before their pull requests are merged.

## How it works

- Contributors open a pull request in a KhulnaSoft repository that requires a CLA.
- CLA Assistant checks whether the contributor has an approved CLA signature.
- If a signature is required, the contributor is prompted to sign the CLA.
- Once approved, the contributor's signature is recorded and the pull request check passes.

## For contributors

If you were asked to sign a CLA:

1. Follow the link posted by the CLA Assistant bot on your pull request.
2. Review the CLA terms carefully.
3. Sign in with your GitHub account and submit the required information.
4. Return to your pull request — the CLA check should update automatically.

## For maintainers

- Configure the CLA Assistant for the target organization/repository.
- Ensure the CLA gist/document used by CLA Assistant is current.
- Review signature records and CLA status from the CLA Assistant dashboard.
- Keep the pre-approved bot list up to date in [`cla-approved-bots.yml`](./cla-approved-bots.yml).

## Pre-approved bots

Some automation accounts do not need to sign a CLA. When a pull request is opened by a pre-approved bot, the CLA check should treat the account as approved automatically.

The canonical list is maintained in [`cla-approved-bots.yml`](./cla-approved-bots.yml).

Current pre-approved bots include:

- `dependabot[bot]` / `dependabot-preview[bot]`
- `renovate[bot]`
- `github-actions[bot]`
- `github-advanced-security[bot]`
- `greenkeeper[bot]`
- `snyk-bot`
- `imgbot[bot]`
- `allcontributors[bot]`
- `mergify[bot]`
- `coderabbitai[bot]`
- `khulnasoft-bot`

To request an addition, open a pull request updating `cla-approved-bots.yml` with the bot name and reason.

## Related

- [khulnasoft-bot/cla-assistant](https://github.com/khulnasoft-bot/cla-assistant) — KhulnaSoft CLA Assistant deployment
- [cla-assistant/cla-assistant](https://github.com/cla-assistant/cla-assistant) — upstream CLA Assistant project

## Support

See [SUPPORT.md](./SUPPORT.md).

## Security

See [SECURITY.md](./SECURITY.md).
