# Miracle Crew Field Manual

This directory is the crew's shared operating memory: practical instructions, verified procedures, agent evaluations, and technical decisions.

## Documentation rules

1. **Evidence before confidence.** Mark instructions as verified only after they have been executed successfully in the stated environment.
2. **Separate fact from proposal.** Use the status labels below; a plausible command is not a tested command.
3. **Record environment and date.** Versions, hardware, operating systems, and interfaces change.
4. **Preserve failures.** Record useful error messages and corrections; do not erase lessons by documenting only the final happy path.
5. **Prefer official sources.** Link upstream documentation and record when it was checked.
6. **Protect secrets.** Never commit passwords, API keys, access tokens, private keys, or sensitive personal information.
7. **Keep instructions reproducible.** Commands should verify the working directory and prerequisites before changing anything.
8. **Complete documentation intake.** When the steward requests material from the owner, preserve relevant reusable knowledge in the appropriate GitHub repository, verify the record, and report where it was stored. See [Documentation intake and institutional memory](../CONSTITUTION.md#9-documentation-intake-and-institutional-memory).

## Evidence status

- **Verified:** directly observed working in the stated environment.
- **Partially verified:** some steps or capabilities were observed; the complete workflow has not been tested.
- **Proposed:** a design or instruction not yet tested.
- **Blocked:** unable to proceed because of a documented dependency or limitation.
- **Retired:** no longer recommended; retained for historical context.

Always include the date and environment for time-sensitive verification.

## Sections

- [Operations](operations/README.md) — working conventions and troubleshooting.
- [Tools](tools/README.md) — tool-specific setup and integration notes.
- [Agents](agents/README.md) — recruitment status, evaluations, and trust boundaries.
- [Procedures](procedures/README.md) — repeatable installation and testing methods.
- [Hardware](hardware/README.md) — host capabilities and constraints.
- [Decisions](decisions/README.md) — durable architectural decisions and rationale.

## Relationship to other repositories

Miracle Crew documents the crew and its shared methods. It does not replace World-Seed's knowledge system or the operating records of individual projects. Link to authoritative project records rather than copying them wholesale.
