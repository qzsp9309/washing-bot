# AI development guidelines
## Scope and safety
- Read the actual current source and local project instructions before making changes. Establish testable acceptance criteria and a baseline commit. State material assumptions; ask only when unresolved decisions materially affect the result.
- Make the smallest change that solves the requested problem. Avoid unrelated refactors, features, dependencies and speculative abstraction. Preserve behavior, security, compatibility, data and existing contracts. Do not weaken tests to obtain a pass.
- Use existing local test tooling; reproduce relevant baseline failures separately, test the candidate and inspect the diff. Record actual commands, results, regression coverage, known issues, unresolved blockers and rollback. Never claim a test ran if it did not.
- No upstream live integration, automatic upstream updates, third-party scripts or telemetry, new paid calls, credential disclosure or unnecessary network access. No production deployment, destructive actions, real-data writes, schedule changes or main merge without approval. Existing project requirements take priority.
- For UI changes, preserve approved identity, layout and content unless explicitly requested; compare a more usable proposal against baseline screenshots at matching sizes, check keyboard/mobile/overflow, and obtain visual approval before release.
- Independently authored guidelines inspired by Karpathy coding guidance, gstack QA and design-md practices; no external dependency or copied runtime.
## Project-specific QA
자동화: 합성 입력으로 정상·예외·중복·재실행·실패 복구를 검증한다. 실제 작업 실행·외부 전송·스케줄 변경 금지. 유지보수 범위만.
