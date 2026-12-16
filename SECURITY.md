# Security Policy

Status: Current

## What this covers

Ops Herder is a folder of documents and one agent definition. There is nothing to install
and nothing that runs on its own. A security problem here is a problem with the words:

- A rule or the agent definition in `agents/` that could lead an agent to change, restart,
  or write to a live system while it is supposed to be only looking.
- Guidance that could lead an agent to leak secrets, credentials, or private data.
- Private details that were committed by mistake, such as a company name, a system name,
  or customer data.

A rule that is simply wrong or unhelpful is not a security problem. Open a normal issue
for that. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Supported versions

Only the latest commit on `main` is supported. There are no releases to patch.

## How to report

Please do not open a public issue for a security problem.

Report it privately with GitHub's private vulnerability reporting:

1. Go to the [Security tab](https://github.com/polecatspeaks/ops-herder/security) of this
   repository.
2. Click **Report a vulnerability**.
3. Say which file and rule is involved, what could go wrong, and how you found it.

Leave out company names, system names, and customer data. The report almost never needs
them.

## What happens next

This kit is kept by one person, so there is no promised response time. If the report holds
up, the fix lands on `main`.
