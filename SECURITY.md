# Security policy

This is the default security policy for repositories in the Hyper-Cord organisation. A repository's own `SECURITY.md`, where one exists, takes precedence.

## Reporting a vulnerability

Do not report vulnerabilities in public issues, pull requests or discussions.

- Use GitHub private vulnerability reporting (**Security → Report a vulnerability**) in the affected repository when it is enabled.
- Otherwise, write to [INSERT PRIVATE SECURITY CONTACT — the stewards must set this before any repository becomes public].

Please include:

- the affected component and version or commit;
- prerequisites and impact;
- a minimal reproduction;
- a suggested mitigation, if known.

Do not include live credentials, personal data or real user content.

We aim to acknowledge reports within 7 days. Please allow time for a fix before public disclosure, and we will agree a disclosure date with you. HyperCord is a non-commercial, volunteer project. There is no bug bounty.

## Scope

In scope: the HyperCord server, the clients (web, Android, Linux, Windows), the plugin runtime and SDK, the installer, and official release artifacts.

Out of scope: third-party dependencies (report those upstream, and tell us if HyperCord is affected), self-hosted deployments that you operate, and unofficial forks or builds.

## Impersonation

Builds or services that falsely claim to be official HyperCord put users of an encrypted messenger at risk. Report them through the same private channel.

## No warranty

HyperCord is provided as is, without any warranty of security, confidentiality or availability. See the licence and notice of the affected repository.
