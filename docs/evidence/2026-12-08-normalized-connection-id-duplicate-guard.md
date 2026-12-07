# Change Evidence Packet — Normalized Connection ID Duplicate Guard

**Status:** IN_PROGRESS  
**Task:** Ensure duplicate connection detection uses the canonical trimmed connection ID.  
**Owner:** Praful-Jadhav — Openmind maintainer  
**Risk:** Low. This tightens duplicate detection and prevents a normalized identifier from silently replacing an existing registry entry.

## Scope

- Construct the connection through the existing `createConnection` validation and normalization path before checking the registry for duplicates.
- Check the map using `connection.id`, which is the canonical trimmed identifier.
- Add a regression test for registering `github` followed by ` github `.
- Do not change lookup, disable, or removal semantics in this patch.
- Do not add dependencies or change provider integrations.

## Acceptance criteria

1. A first registration with ID `github` succeeds.
2. A second registration with ID ` github ` fails with `Connection already exists: github`.
3. The failed duplicate registration does not replace the original record.
4. The registry still contains exactly one connection after the rejected registration.
5. The repository test command, TypeScript type-checking, and GitHub Actions pass on the reviewed PR revision.

## Verification

- Regression test added in `tests/connection-registry.test.ts`.
- Source and test candidate revision: `f6c277ae380067bda5143f3ba9a9e49c5cf3cc66`.
- A temporary local harness compiled the domain/registry implementation with the repository's strict TypeScript compiler options; compilation passed.
- Two Node runtime smoke tests passed: whitespace-normalized duplicate rejection with original-record preservation, and unchanged provider/capability filtering.
- Full repository `npm test` and `npm run typecheck` were not completed: dependency installation timed out in this environment.
- GitHub Actions and commit-status queries returned no run/status for the PR head at the time of review. CI remains **UNVERIFIED**, not passed.
- This packet must remain `IN_PROGRESS` until the exact PR revision has successful repository-level test and type-check results.

## Validation

The focused runtime checks cover the defect and a nearby existing behavior. They do not replace the repository's complete test suite or establish production behavior or external integration reliability.

## Privacy and security

- No credentials, tokens, private customer data, or operational secrets are added.
- No network or provider calls are introduced.
- No dependency or workflow permissions are changed.

## Limitations

- The patch addresses duplicate registration after ID trimming only.
- Existing `get`, `disable`, and `remove` methods continue to require the exact stored ID.
- No claims are made about deployment, production readiness, external adoption, or ecosystem criticality.

## Recovery

Revert the changes in reverse commit order if the patch causes a regression:

```bash
git revert f6c277ae380067bda5143f3ba9a9e49c5cf3cc66
git revert aaa1fdb6942807a20bce7c63d520f48c9bc41258
```

## Tested revision

The focused harness exercised the source/test candidate revision `f6c277ae380067bda5143f3ba9a9e49c5cf3cc66`. The final PR head still requires a successful GitHub Actions run before this packet can be marked `VERIFIED`.
