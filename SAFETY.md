# Safety and setup

Read the corresponding chapter before starting. All exercises use fictional companies, documentation domains and synthetic evidence. Private RFC 1918 addresses may overlap real networks; never assume they are safe to probe. Never send requests to example endpoints or substitute production credentials. Do not execute deliberately flawed code or AI recommendations; they are for critique only.

## Required tools

The tabletop and synthetic evidence exercises require only a Markdown reader/browser. The optional local exercises specify their own tools. Use Python 3.11+ for standard-library harnesses, Bash and OpenSSL 3.x for Lab 06, Linux for Lab 10, and Git for Lab 28's optional CLI demonstration. Lab 04's privileged namespace exercise requires a dedicated disposable Linux VM with iproute2, iptables, ping, Python and appropriate privileges; it is untested in this release. macOS/Windows readers should use a disposable Linux VM for Linux-specific exercises. No cloud credentials are required.

## Before running a local track

Use an isolated temporary environment without customer files, mounted production credentials or network access to real services. Inspect each command first. Mock services bind to loopback; do not expose them externally. No cloud provisioning is required. The optional privileged network track must never be run on a shared or production host.

Follow the exact per-lab cleanup guidance. Remove only resources created for that lab. Never run global Docker prune, delete unrelated clusters, or apply a cloud mutation as a learning shortcut. If you choose a separate real cloud sandbox, obtain authorisation, review service pricing and configure cost controls beforehand; the default companion exercises do not require it.

Fixtures, incident reports, customer details and placeholder credentials are fictional. Treat any real secret exposure as a security incident and follow your organisation's procedure. These exercises do not establish production root causes, legal obligations or actual provider feature availability.

[Return to lab index](README.md#lab-index)
