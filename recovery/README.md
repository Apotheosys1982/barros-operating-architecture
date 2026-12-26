# Independent recovery

Clone the public repository:

```sh
git clone https://github.com/Apotheosys1982/barros-operating-architecture.git
cd barros-operating-architecture
git rev-parse HEAD
sha256sum -c verification/SHA256SUMS
```

On macOS use `shasum -a 256 -c verification/SHA256SUMS`. Record the actual commit and verification result before using the registries. The manifest excludes itself by definition. Review AGENTS.md, architecture, registries, evidence classifications and the Codex handoff.

No private key, agent session or model is needed to recover this documentary repository. Recover project sources and separately authorized assets only through their own instructions and license boundaries.
