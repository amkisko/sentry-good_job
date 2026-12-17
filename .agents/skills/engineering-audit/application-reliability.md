# Application reliability mode

Check whether a flow resumes after an interruption, retains promised work, and presents the state the product promises. Use the core audit's finding fields and scope rules.

## Establish the expected recovery

- Name the flow, build, platform, environment, starting state, and authoritative source for the result.
- Find the consumer's requirements for unavailable service, automatic or manual recovery, freshness, retained work, retries, and conflicts. Name the event that starts each recovery bound and the outcome that ends it.
- Record missing contract decisions and use a declared observation window for the run. Report what happened during that window. Leave the verdict blocked for any criterion that requires a missing decision.
- Select the interruption boundary and operation phase. Consider cuts before submission, during transfer, after commit with a lost reply, and before presentation. Use isolated test data in an authorized environment. Restore the test environment and remove temporary data when the run ends.

## Reconnect an open screen

1. Open a screen that shows a known value A from the authoritative source. Enter a draft or set a position when the contract promises to preserve it.
2. Keep the screen open and interrupt the connection the flow uses. Confirm the relevant requests or messages are affected at the chosen boundary.
3. Use a separate client or fixture outside that boundary to commit value B. Verify B at the authoritative source.
4. Restore the connection and verify reachability at the relevant service. Keep the original screen open without reloading or navigating away. If the contract specifies an in-screen refresh action, use it and record it as the recovery trigger. If the contract requires reload or restart, check that path as a separate scenario.
5. Check that the original screen displays B within the agreed recovery bound, when one exists. Verify any promised draft, position, and pending or accepted actions. Record the observed loading or error state and whether the person can continue.
6. If the screen promises ongoing updates, commit C after B appears and verify that C arrives through the promised update mechanism.

Record reachability, data received, client state, and displayed state separately where observable. A connectivity indicator or a successful response establishes only its own stage. Use the application's actual transport when testing loss or closure of a subscription. Report whether the fault was emulated, applied to the transport, or exercised on a device and identify any unverified conditions.

## Select other transitions

- First load with the service unavailable, then restored. Check that the documented load or retry path can progress from the initial failure.
- Read interrupted in flight. Check that the wait ends in the expected state and the resumed read can complete.
- Write committed, reply lost. Verify the committed effect independently. Check that the client resolves the uncertain result and that any permitted retry leaves the expected number of durable effects.
- Dependency unavailable while the device reports connectivity. Check that service availability governs progress and the person sees the relevant restriction or recovery action.
- Background, sleep, or suspend, then resume. Verify that the promised refresh, subscriptions, and pending work resume. Exercise process termination and relaunch separately to test the persistence boundary.
- Session expiry during an interruption. Verify the return after re-authentication and any work the same authorized person is entitled to retain.
- Older result delivered after newer state. Verify that it cannot violate the read contract or overwrite newer work.
- Repeated disconnect and reconnect. Observe retry, request, subscription, and queue counts against the product's bounds.
- Local and remote writes conflict. Verify the authoritative outcome, the visible resolution, and retention of local work according to the conflict rule.

Use the cache stage checks in the core when reusable client state participates. If the installed `durable-cache` skill includes `references/client-query-cache.md`, use it to inspect identity, freshness, and invalidation. If the reference is unavailable, record any resulting cache coverage gap and continue the recovery check. Apply `keep-the-work` when available for promised input or place retention.

## Report and retest

For each selected scenario, record the scope and starting state, interruption and operation phase, independent committed change when applicable, restoration evidence, expected outcome and bound, observed outcome, and test or trace evidence. Assign a result per criterion when a scenario has mixed outcomes.

- Passed. The observed outcome met the stated criterion.
- Failed. The exercised behavior violated the stated criterion.
- Blocked. Name the missing access, environment, evidence, or product decision that prevented a verdict.
- Not exercised. Name the omitted variant and why it was left out.
- Not applicable. Name the product or contract condition that makes the scenario irrelevant.

Keep source-based explanations as hypotheses until evidence locates the failure. When authorized to fix it, retain the original user-visible assertion through test repairs. Keep any observed product failure in the findings until a rerun of the reproducing scenario verifies the fix. Record skipped checks as coverage gaps.
