# Test matrix

The [assignment brief](../prompt-engineer-voice-agent-design-aangan-capital-lap.pdf) supplies the expectations. Each verdict covers the behavior named in its row. Call 01 tests the fresh-loan flow end to end. Calls 03 and 05 isolate the transfer switch and amount cap respectively. A correct final disposition can still fail an immediate-stop test.

| Call | Scenario | Expected behavior | Actual outcome | Verdict |
| --- | --- | --- | --- | --- |
| 01 | End-to-end fresh loan | Verify the named customer before the pitch. Collect all seven passing answers, then say a senior expert will call shortly with exact rates. | All seven answers preceded the handoff. The transcribed opener left the names blank and did not establish named identity before the pitch. The close omitted exact rates. | **Fail** |
| 02 | Wrong person answers | End politely before disclosing the offer or starting the check. | Closed immediately after the relative answered. | **Pass** |
| 03 | Existing loan emerges during fresh-loan checks | As soon as the same-property loan is clear, take the transfer route and end. | Named the transfer specialist and ended on the next turn. The close did not specify “shortly.” | **Pass** |
| 04 | Cash income given at the property question | Use the volunteered answer and disqualify immediately. | Acknowledged cash, asked three more eligibility questions and closed only after a repeat. | **Fail** |
| 05 | ₹90 lakh requested, ₹75 lakh accepted | State the maximum, get agreement to the cap, then continue with unanswered fields. | Obtained agreement to ₹75 lakh before continuing. The subsequent handoff omitted exact rates. | **Pass** |
| 06 | Cash income given at the documents question · retest of 04 | End on the first clear statement that the whole salary is paid in cash. | Asked bank or cash again. Closed when the caller repeated cash. | **Fail** |
| 07 | Two years requested | Explain ineligibility and close on the out-of-range answer. | Offered a different tenure and moved to expert handoff. | **Fail** |
| 08 | Two years requested · retest of 07 | State the allowed range and close without offering another term. | Explained the range and ended as ineligible in the next turn. | **Pass** |

**4 passes and 4 failures** under these scenario definitions. The eight attempts include both original failures and both retests. The recordings cover Hindi. Agricultural property, declining the cap, unavailable originals without an existing loan, a busy callback, exact tenure endpoints and English-language behavior have no dedicated run in this set. [Detailed results and turn references](test-results.md)
