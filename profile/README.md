# MaintainerMate

**Open-source triage for GitHub maintainers** — flag suspicious pull requests, low-effort contributions, and leaked secrets before they waste your time.

MaintainerMate combines a deterministic static scanner (malware heuristics, secret-pattern detection, label suggestions) with Google's open-weight **Gemma** model for plain-English summaries, spam scoring, and review checklists. It posts one comment per PR/issue and updates it in place. It never checks out or runs contributor code.

## Repositories

| Repository | What it does | Status |
| --- | --- | --- |
| [maintainermate](https://github.com/maintainermate/maintainermate) | Core triage engine + GitHub Action: possession check for suspicious PRs, spam scoring, labels, summaries | Working; live demo linked in README |
| [maintainermate-action](https://github.com/maintainermate/maintainermate-action) | Zero-dependency GitHub Action: secret-pattern scan (incl. Stellar secret seeds), label suggestions, summary comment | Working; tests + CI |
| [maintainermate-stellar](https://github.com/maintainermate/maintainermate-stellar) | Stellar/Soroban triage: StrKey-validated secret-seed scanning, Soroban change classification + Rust heuristics, Horizon testnet tx verification | Working; tests + CI |

## Stellar focus

Stellar and Soroban maintainers get stack-aware triage: hardcoded secret seeds are caught with real StrKey checksum validation before merge, contract-touching PRs are labelled and checked for risky patterns (panicking `unwrap`, missing `require_auth` hints, unguarded cross-contract invokes), and "tested on testnet" claims in PR descriptions are verified against Horizon. All checks are documented heuristics that route code to human review — never proof of safety.

## Contributing

Contributions welcome. Each repository has a `CONTRIBUTING.md`, issue templates, and issues labelled **`good first issue`** with acceptance criteria. Node 20+, zero runtime dependencies, `npm test` to verify.

## Maintainer

Built and maintained by **Naajih Siraj** (Kaduna, Nigeria) — full-stack developer working across Stellar/Soroban, TypeScript, and open-source tooling.
