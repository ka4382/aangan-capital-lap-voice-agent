# Aangan Capital · Loan Against Property voice agent

Priya is a Hindi-speaking Bolna agent for existing Aangan Capital customers. She verifies who answered, introduces a pre-approved Loan Against Property (LAP) offer of up to ₹75 lakh, and checks whether a senior loan expert should call. The expert handles exact rates and the application. The [assignment PDF](prompt-engineer-voice-agent-design-aangan-capital-lap.pdf) defines the rules.

**Eight Hindi calls were reviewed.** The two-year tenure retest ended correctly. The cash-income retest reached the correct decision but still asked a redundant question. The fresh-loan call reached handoff with all seven answers, although the opening transcript has blank names and the handoff omits exact rates. [Results by call](docs/test-results.md) · [Pass/fail matrix](docs/test-matrix.md)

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
2. Use the supplied [system prompt](prompts/system_prompt.md). The file preserves the attachment byte for byte, including its leading `system_prompt :` field label. The instruction text for Bolna starts at `# SECTION 1: IDENTITY AND DEMEANOUR`.
3. Supply a fictional `customer_name` for a test call. Section 9 also names `current_date`, `current_day`, `current_time`, `additional_context_from_rag`, `conversation_history` and `customer_utterance`. The PDF also requests `company_name`, `agent_name`, `agent_gender` and `language_to_speak`. The supplied prompt fixes Aangan Capital, Priya, her gender and Hindi in its wording. Those four variable bindings are absent.
4. Check the welcome message separately in Bolna. Section 2 assumes the welcome has already played. Verify the test customer's name appears in the opening and that identity is clear before the pitch. The exact welcome configuration and deployed version for each call were not supplied.

## How the calls were reviewed

Each numbered ZIP represents one attempt, including the two retests. The recording and transcript filenames were paired, each archive passed its integrity check, and each MP3 decoded through the end. The findings use the sequence of speaker turns in the supplied transcripts. Each matrix verdict applies to its stated scenario. The changes note compares the preserved Bolna baseline with the final prompt and identifies what the retests actually demonstrate.

[Test results](docs/test-results.md) · [Test matrix](docs/test-matrix.md) · [Changes after testing](docs/changes-after-testing.md) · [Drive upload checklist](docs/drive-upload-checklist.md)

## Before submitting

- [ ] Review the exact prompt, test verdicts and changes note. The separate sanitized results summary was missing at review time. Reconcile it if available. Confirm per-call prompt versions in Bolna if making claims about when an edit went live.
- [ ] Review the known gaps before signing off, particularly immediate cash disqualification, welcome-message names, variable bindings and explicit mention of exact rates at handoff. If you edit the deployed prompt, export the new text and identify any new test runs separately.
- [ ] Review each recording and transcript for personal details and permission to share. Prepare shareable copies, then upload the eight pairs to Drive using the [pairing checklist](docs/drive-upload-checklist.md). Keep the raw Bolna CSV, recordings and transcripts outside GitHub.
- [ ] Set the submitted Drive links to **Anyone with the link** with **Viewer** access. Open every link while signed out and check both playback and transcript readability.
- [ ] After your explicit approval, publish the reviewed Git project if desired. Submit the system prompt text, the viewable recording/transcript links and the short note on planned scenarios and prompt changes through the recruiter's submission form.
