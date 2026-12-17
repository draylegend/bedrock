# Product

What the product is and how it's shaped.

## 1. Product

Who it is for and what it does.

## 2. Shape

Runtime, main parts and how they talk to each other.

## 3. Security

What is trusted, what is not, and where data may go.

- **Trusted:** the maintainer's signed commits, GitHub as host of the code, and the npm registry.
- **Not trusted:** every new version until its quarantine ends
  ([`minimumReleaseAge`](../bunfig.toml)), install scripts of dependencies (none run), and any
  pull request, since it can change the checks themselves ([`CONTRIBUTING.md`](../CONTRIBUTING.md#checks)).
- **Pinned:** each version with its checksum in one file ([`AGENTS.md`](../AGENTS.md#repository)).
- **Data:** secrets never leave their scope; the scans run on every commit and in CI.

## 4. Milestones

| Milestone | Result                             |
| --------- | ---------------------------------- |
| M0        | Minimal base: configs, hooks, docs |
