# fctest-content

A throwaway content repository for testing [factoryctl](https://github.com/Consultologist/factoryctl).
The test build `fctest` (its code repository is
[fctest-sandbox](https://github.com/Consultologist/fctest-sandbox)) also changes this repository:
its sessions push this repository's own integration branch, `fctest-build`, directly. factoryctl's
gate does not merge here; the owner merges `fctest-build` into `main` at the end, as for M39's
contract repositories.

- `contract/greetings.md`: the greetings the sandbox's library offers, kept in step with it.
