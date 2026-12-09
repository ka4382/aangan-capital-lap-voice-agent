# Aangan Capital Hindi voice agent

This SalesAgents AI assignment asks a Hindi-speaking voice agent to run a preliminary Loan Against Property (LAP) eligibility check for an existing customer. The demonstration should show how the agent handles a complete call, remembers volunteered details, and ends a call when another outcome applies.

## Prompt audit before editing

The project folder was empty at the initial inspection. It contained no assignment PDF, notes, existing prompt, recordings, transcripts, or Git history. The requirements supplied in the assignment request are the working brief. If the original assignment is supplied, compare its wording and submission instructions before finalizing.

| Audit question | Finding |
| --- | --- |
| Does the existing prompt contradict or omit a rule? | No baseline text was available to inspect. Identity gating, question order, eligibility limits, and exit handling all await comparison against the original prompt. |
| Does the existing prompt make unsupported claims? | Cannot assess without the text. Check especially for a minimum property value, exclusions for joint owners or self-employed customers, quoted rates or fees, or a promise of final approval. The supplied brief supports none of these. |
| What is actually deployed? | **Platform used — [awaiting platform name].** The active prompt and any separate opening greeting are unverified. |
| What has been demonstrated? | No real call evidence was supplied. The test matrix contains planned cases. The test log is empty. |

## Set up and reproduce the demonstration

1. Use a test agent in the chosen voice platform and a consenting role-player. The [candidate prompt](prompts/candidate_prompt.md) fixes the fictional customer name as **किरण वर्मा** so the demonstration does not depend on platform-specific variable syntax.
2. Configure spoken Hindi and copy the candidate into the agent's system instructions. If the platform has a separate opening greeting, have exactly one opening question, asking only whether the named customer is speaking. Check what the caller actually hears from the start of the recording.
3. Save the configuration used for the calls. Reopen or export the active version, then copy the **exact saved text** into [the deployed prompt file](prompts/system_prompt.md), replacing its entire placeholder. Record the platform name below. Capture any separate greeting and the language/voice settings so another tester can reproduce the call. If the saved text contains private information, replace it in the platform with fictional details before copying and testing that version.
4. Pick a case from the [test matrix](docs/test-matrix.md). Run a real test call with the role-player giving the inputs in that row. Use a fresh conversation for each independent outcome. Some cases require two separate calls to exercise both sides of a boundary.
5. Listen back, pair the recording with its transcript using the [evidence guide](call-evidence/README.md), and fill in the [test log](docs/test-log.md) with what happened. If you change the prompt, preserve the earlier run, identify its prompt version, and rerun the affected cases on the new version.

### Configuration to fill from the actual platform

| Setting | Value |
| --- | --- |
| Platform name | [Pending] |
| Tested agent version or local prompt commit | [Pending] |
| Speech language and voice used | [Pending] |
| Separate greeting, if configured (exact text) | [Pending] |

## Submission checklist

- [ ] Reconcile the supplied requirements with the original assignment file and confirm the requested submission format and call count, if specified.
- [ ] Fill in the verified platform configuration and replace the deployed-prompt placeholder with the exact active text.
- [ ] Run the scenario matrix. Log observed results, including deviations, and record any fixes and retests.
- [ ] Select the real calls required by the assignment. Check that each recording plays, its transcript matches, and the test log identifies the pair and prompt version.
- [ ] Review the submission for fictional identities and absence of phone numbers, credentials, private links, and customer data.
- [ ] Assemble the final prompt, call evidence, and any other items expressly requested by the assignment. Submit through the requested channel when ready.
