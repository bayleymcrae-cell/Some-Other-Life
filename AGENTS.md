# Engineering rules for coding agents

## Definition of done
- Read the actual implementation and relevant tests first. Establish a reproducible baseline and preserve existing functionality.
- Specify expected user behavior and negative cases before changing code. Prefer small, reversible changes and independent assertions.
- Run the relevant tests and build. Fix the underlying issue; never delete tests, weaken assertions, suppress failures or change a test solely to get green. If a requirement has changed, explain it and add equivalent coverage.
- Check authentication, authorization, data integrity and dependency/security findings. Never expose secrets or use production customer data for experiments.
- Verify the deployed revision separately from the source revision. Test real user journeys on mobile and desktop when appropriate, using safe read-only or isolated test operations. A successful deployment is not proof of working functionality.
- Report each claim with a commit, test run, artifact or observed result. Distinguish written, tested (mocked or real), deployed, and end-to-end verified. Report failures, skipped steps and inaccessible systems explicitly.
- Stop at permission, cost or safety boundaries; never bypass them or start unbounded autonomous loops. Preserve rollback paths. Do not spend money without authorization.

## Project-specific acceptance checks
Run release embargo checks, TypeScript checking, lint and production build. Keep private supplier files and unreleased designs out of public assets. Test failed-load and failed-save behavior without using live records.

These instructions guide agents; CI and branch protection are independent enforcement mechanisms. Do not report this document itself as evidence that a feature works.
