# Documentation and Host Contracts

**Feature Branch:** feature-documentation-core-alignment

## Shared Contributor Structure

Contributor guidance follows the merged X SSO baseline, with module-specific requirements kept in its own section. Authoring scaffolds and documentation validation use the same role-specific structure. XML formatting uses four-space indentation without changing translation values. Route metadata validation requires explicit path and access descriptors; existing module-specific safety checks remain in place.

## Role-Specific Authoring Templates

Contributor scaffolds identify README, USAGE and TECHNICAL in their titles and visible authoring prompts. Each section explains its own audience and required content. Validation rejects unfilled authoring markers in published documentation, including comments and code examples; tests also reject repeated or incorrectly typed template guidance.

## Component-Specific Documentation

The Info, Usage and Technical views describe this module’s actual tasks, setup, public interfaces and operational limits in all four supported languages. Usage includes concrete procedures and expected results; Technical identifies administrator fields, installed command syntax and owned source files. Marketplace links resolve into the same bundle. Validation rejects stock filler and checks documented fields and commands against the manifest and real CLI registration.

## Structured documentation

Info, Usage and Technical are complete localized document families declared by the module manifest. User introductions, practical procedures and current API/configuration contracts have separate views. Strict layout, reference and filename checks run in the standalone suite and CI. Source-file links follow the default branch; changelog labels retain concise commit references.

## Gateway diagnostics

Runtime diagnostics follow the host logging gateway and its output policy. Command reports use terminal streams, and a native-console guard checks module JavaScript, including aliases and computed access. Existing provider ownership, authorization and tutorial completion identities are preserved.

## Descriptive bindings

Syntax-tree naming validation scans JavaScript and TypeScript source, tooling, tests and fixtures without baselines or per-file exemptions. It checks runtime bindings, signature labels, private members, owned composite type names and methods. Conventional short forms remain valid as direct names such as `db`, `this.db`, `args` and LDAP `dn`. Composites expand non-unit abbreviations, including names inherited from upstream: `DatabaseExecutor`, `KeyringDatabaseExecutor`, `createDatabaseExecutor`, `baseDistinguishedName` and `registerStaticDirectory`. Opaque shorthand, numbered placeholders and consumed ignored bindings fail validation. Unused, unexported `_`, `id` and arithmetic `i`/`j`/`k` counters retain their defined roles; generic type parameters, canonical dependency/platform names and public payload keys retain their contracts. Owned API declarations, imports, exports and callers use one consistent name; naming-only aliases, including type aliases, fail validation. Regression fixtures protect the direct/composite distinction and canonical platform APIs. Localized technical manuals, contributor guidance, module versions, lockfiles and packaged hashes are synchronized. Measurement-unit tokens such as `ms`, `sec`, `px`, `rad` and `deg` stay abbreviated inside composites; timing and pixel expansions are restored to forms such as `INVITE_EXPIRY_MS`, `timeoutMs` and `widthPx`. Regression fixtures enforce the unit exception without admitting opaque neighboring words.

## Commits

- [aebdd20](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/commit/aebdd200a70db17c6e97b76cf88ef227f161b4a5)
- [d47b3a6](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/commit/d47b3a6872389446b739af45345497a3cea2c7bb)
- [d7a59c8](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/commit/d7a59c81a82ce26cc6086d7cb56b8bd2a74508c8)
- [0b26047](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/commit/0b26047e65adeac6187baf24479af99916d0f3eb)
- [66fc627](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/commit/66fc627907840eb9a79deb8bd6d74ed856bc5ed9)
- [b5ed6a7](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/commit/b5ed6a7b7e21e9ee4d4b7ef7670d6fd0930918c2)
- [c84bbcb](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/commit/c84bbcb48017f8da1aa74bb556a44f4bf9bec862)
- [9759bbf](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/commit/9759bbfbf413b32bc8ac215a0e9deac71cabbe31)
