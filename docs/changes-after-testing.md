# Scenarios, prompt changes and retests

The calls exercised fresh-loan qualification, a wrong-person answer, an existing property loan, an over-cap request, an out-of-order cash-income disclosure and a below-minimum tenure. Two of those scenarios have a second recording. The earlier Bolna prompt is preserved in Git at `bccf9d6:bolna-current-prompt copy.txt`. The [supplied final prompt](../prompts/system_prompt.md) provides the other side of the comparison.

## Cash income volunteered out of order · 04 → 06

**What failed.** In 04, the caller said their entire salary came in cash while describing a flat. Priya acknowledged cash and continued with three property checks. The PDF requires the call to end at the first clear disqualifying answer.

**What changed in the text.** The earlier Section 4 already listed cash income as a disqualifier and said to remember volunteered answers. The final Section 4 explicitly applies the rules to the customer's full reply after every turn. Question 5 now directs Priya to close immediately even when cash is mentioned in the answer to another question.

**What the retest showed.** In 06, the same disqualifier came up at the documents question. Priya asked bank or cash again and closed after the repeated answer. She reached the correct disposition sooner, but the immediate-stop and skip-already-answered requirements still failed. The disclosure came at different points in the two calls.

## Tenure below three years · 07 → 08

**What failed.** In 07, the caller requested two years. Priya gave the 3–15 year range, invited an adjustment and proceeded to handoff after the reply mentioned three years. The PDF allows an adjustment for the loan amount above ₹75 lakh. An out-of-range tenure triggers disqualification.

**What changed in the text.** Earlier Section 4, Question 7 explicitly asked whether the caller could consider a qualifying tenure. The final question directs Priya to state the range, go to the ineligible closing and end. It expressly rules out negotiating the tenure. The amount-cap choice remains in Question 4.

**What the retest showed.** In 08, the caller again requested two years. Priya stated the range and ended the call as ineligible in the same turn. The retest passed.

The dated edit notes place both retests on 10 December 2026 (India Standard Time). Call 06 ran on a different Bolna version from Call 04. Call 07 ran on the same version as 06, and Call 08 ran on a new version. The notes identify the version used for each call. The baseline and final prompt show the wording changes across the project, while the exact edit times and intermediate prompt texts remain unverified. [Call-by-call evidence](test-results.md)
