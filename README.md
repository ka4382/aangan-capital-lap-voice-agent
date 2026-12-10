# Aangan Capital · Loan Against Property voice agent

Priya is a Hindi-speaking Bolna agent for existing Aangan Capital customers. She verifies who answered, introduces a pre-approved Loan Against Property (LAP) offer of up to ₹75 lakh, and checks whether a senior loan expert should call. The expert handles exact rates and the application. The [assignment PDF](prompt-engineer-voice-agent-design-aangan-capital-lap.pdf) defines the rules.

## Review the submission

| File | What to look for |
| --- | --- |
| [Exact Bolna system prompt](prompts/system_prompt.md) | Priya's instructions, including when to stop the eligibility check or hand off to a specialist. |
| [Eight-call test matrix](docs/test-matrix.md) | The expected behavior, observed outcome and pass/fail verdict for each Hindi call. |
| [Changes after testing](docs/changes-after-testing.md) | What failed in the cash-income and tenure tests, how the prompt changed, and what happened on each retest. |
| [Detailed results](docs/test-results.md) | Transcript turn references for the decisions in the matrix. |

**Four of eight calls passed their scenarios.** Call 06 correctly ended as ineligible, but Priya asked about cash a second time after a clear answer. That extra question failed the immediate-stop requirement. Call 08 passed the tenure retest by closing on the first two-year request.

## Voice and decision flow

Priya uses short Hindi turns and familiar terms such as *loan* and *bank*. She checks the named customer's identity before discussing the offer. A wrong-person answer ends the call. A busy customer can give a preferred callback time.

| Fresh-loan check, in order | Decision under the brief |
| --- | --- |
| 1. Property type | Residential, commercial and industrial qualify. Agricultural property ends the check. |
| 2. Ownership | Sole and joint ownership both qualify. |
| 3. Documents | Original property documents must be available. |
| 4. Amount | Above ₹75 lakh, explain the cap and ask whether the caller will proceed at ₹75 lakh. Continue only on acceptance. |
| 5. Occupation and income mode | Capture both parts. Salaried and self-employed applicants qualify with bank income. Cash income ends the check immediately. |
| 6. Estimated market value | Record the caller's estimate. The PDF sets no minimum value. |
| 7. Repayment tenure | Three through fifteen years qualify, including both endpoints. An out-of-range request ends the check. |

The question order gives the call structure. A caller can answer several questions at once, so Priya must check the whole reply for a reason to stop and remember details already supplied. An existing loan on the property or a request to reduce its EMI switches the call to a loan-transfer specialist. For a fresh loan, a diversion leaves the unanswered question pending. All seven fields must be clear and passing before the senior-expert handoff.

## Bolna setup

1. The project history identifies Bolna Auto Build, Hindi and a female voice. To reproduce the setup, create or open the Priya test agent and select a professional Hindi-speaking female voice. The source files do not identify the voice model or provider.
2. The prompt file preserves the Bolna text byte for byte, including its leading `system_prompt :` field label. Paste the instructions beginning at `# SECTION 1: IDENTITY AND DEMEANOUR` into the agent.
3. Supply a fictional `customer_name` for a test call. Section 9 also names `current_date`, `current_day`, `current_time`, `additional_context_from_rag`, `conversation_history` and `customer_utterance`. The PDF also requests `company_name`, `agent_name`, `agent_gender` and `language_to_speak`. The supplied prompt fixes Aangan Capital, Priya, her gender and Hindi in its wording. Those four variable bindings are absent.
4. Check the welcome message separately in Bolna. Section 2 assumes the welcome has already played. In Call 01 the transcribed greeting left the names blank. Verify that the test customer's name appears and that identity is clear before the pitch.

## How the calls were reviewed

Each numbered call is one attempt. The matrix scores the first attempt and retest separately. Each recording was paired with its transcript and decoded through the end. The review used the order of the speaker turns to check when Priya had enough information to act. The sanitized Bolna summary records all eight calls as completed. The verdicts measure whether each call met the behavior specified in its matrix row.
