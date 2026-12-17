# Day-12: Last Cookie Standing [Web - Race Condition]

## Theory

- A **race condition** occurs when multiple requests interact with the same resource at nearly the same time, and the outcome depends on their timing.
- A common cause is a **check-then-act** sequence: the application checks a resource’s state, performs an action, and updates the state afterward. Concurrent requests may all pass the check before the update occurs.
- In the lab, the backend checks whether a report already has an investigation token, issues one, then marks the report as processed. If the check and update are not coordinated, simultaneous requests can issue duplicate tokens.
- **Atomic operations**, database locking, transactions, uniqueness constraints, and idempotency controls can help ensure that concurrent requests respect the same rule.
- An AI component may recommend an action, but the backend must enforce authorization and state changes.

## WriteUp

### PS — Problem Statement

McSkidy investigates the Wareville Incident Review Portal, where an AI-assisted reviewer marks a report as high risk and recommends issuing an investigation token. The portal should issue only one token per report. The lab first explores normal behavior, then uses concurrent requests to check whether the backend can mistakenly issue multiple tokens before recording the report as processed.

### Lab Report

#### Task 1: Understand the race condition

1. Review the cookie example: two requests check whether the same cookie is available before either records the claim.
2. Relate this to the portal’s sequence: check for an existing token, generate a token, then mark the report as processed.

**Finding:** If concurrent requests pass the initial check before the report state is updated, the backend may issue more than one token for the same report.

#### Task 2: Test normal token issuance

1. Open the Incident Review Portal at `http://10.49.160.19/`.
2. Review the high-risk report and its recommendation to issue an investigation token.
3. Click **Issue Investigation Token** once and confirm that a token is issued.
4. Click the button again and confirm that a sequential duplicate request is rejected.
5. Select **Reset Lab** to restore the report before testing concurrent requests.

**Finding:** A single request issues a token, while a second request made afterward is rejected. The sequential check appears to prevent duplicate tokens.

#### Task 3: Send concurrent requests

1. On the AttackBox, create and run the provided Python script that sends 10 concurrent POST requests to `/api/reports/12/issue-token`.
2. Return to the portal and refresh the report.
3. Inspect the **Token History** table and the investigation result.

**Finding:** Multiple simultaneous requests pass the check and issue tokens for report 12. The portal confirms the race condition and displays `THM{one_token_too_many}`.

#### Task 4: Review mitigations

1. Review how atomic operations and database locking can coordinate validation and state updates.
2. Consider transactions, uniqueness constraints, and idempotency controls for enforcing one token per report.
3. Confirm that the backend—not the AI recommendation—enforces the one-token rule.

**Finding:** The backend must make validation and token creation safe under concurrent requests, ensuring that only one valid investigation token can be issued per report.