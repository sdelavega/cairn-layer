# Security

## What to expect

Cairn Layer is planned as a compatibility layer, not a security boundary.

- An application run under it has the full privileges of the user who started it: files, network, devices.
- None of macOS's protections are enforced. There is no app sandbox, no privacy permission prompts, no Gatekeeper or notarization check, and hardened-runtime restrictions are not applied.
- A prefix organizes files. It does not confine anything.
- macOS malware should be assumed to work as well as any other macOS program does.

Run only software you would be willing to run natively. To contain an application, use the host's own tools: a separate user account, a container, or a sandboxing wrapper.

## Reporting a vulnerability

There is no released code yet. Once there is, report vulnerabilities in the layer itself privately through the repository's "Report a vulnerability" option under the Security tab, not in a public issue. Applications misbehaving because the layer enforces no macOS policy is expected behavior, as described above, and is not a vulnerability.
