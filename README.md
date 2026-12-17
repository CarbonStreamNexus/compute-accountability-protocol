# Compute Accountability Protocol

Developed by CarbonStream Nexus (CSN)

## The problem

Compute is a growing share of global electricity demand, and the claims made about its energy and emissions cannot be checked. Two operators can report different figures for the same workload, and neither can show a customer, an auditor or a registry how the number was built.

## What this repository holds

The CSN-CAR Core specification: an open record format for compute energy and carbon accounting. Each record states what was measured, how, with what uncertainty, and who attributed it. Records are signed, hashed and reproducible, so an independent implementation can check them.

Included: the specification, JSON schema, registries, 46 signed test vectors, a reference validator, and the change proposals (CSIPs) that govern revisions.

## Who it is for

- **Data center and cloud operators** who need to issue records that a customer or registry can verify.
- **Validator and registry builders** who need a deterministic format and test vectors to build against.
- **Reviewers** who want to test the specification before it is ratified.

## What to do today

Run the reference validator on three published test vectors and open an issue describing where it breaks. It takes about 20 minutes. Contributors are credited by name.

## Current publications and open proposals

| Item | Status | Location |
|---|---|---|
| CSN-CAR Core v1.0, Release Candidate 2 (1.0.0-rc.2) | Current. Technical Review Release. Not ratified. Issued 16 December 2026. | `car-core/rc2/` |
| CSN-CAR Core v1.0, Release Candidate 1 (1.0.0-rc.1) | Superseded by RC2. Kept for reference. | `car-core/rc1/` |
| CSIP-0001: editorial change class and visible review durations | Closed 15 December 2026 with no comments recorded. Implemented in RC2. | `csip/CSIP-0001.md` |
| CSIP-0002: hybrid energy supply declaration | Open for public review, 16 December 2026 to 15 January 2027. | `csip/CSIP-0002.md` |

The Zenodo record of each release is the canonical copy. Files in this repository are a convenience copy.

## Status and limits

RC2 is a release candidate. It is not ratified and has not had formal peer review. Known limits: both verifiers share one author, the seed test vectors cover 114 of 259 requirements, and the reference validator does not resolve did:web or verify RFC 3161 tokens. The review of RC1 produced seven comments from two practitioners, recorded in the review disposition note. An open issue or proposal does not by itself modify a specification.

## Contributing

Raise specific questions or proposals through GitHub Issues. Support substantive proposals with reasoning, evidence and the affected section. Changes follow the CSIP process in Section 18 of the specification.

## Licence

Specification text: CC BY-ND 4.0. Validators, test vectors, schema and registries: Apache-2.0. The full terms for CSN-CAR Core are in `car-core/LICENSE`.

## Maintainer

CarbonStream Nexus Limited. Contact: ceo@carbonstreamnexus.com. GitHub: https://github.com/CarbonStreamNexus
https://doi.org/10.5281/zenodo.25321374.
