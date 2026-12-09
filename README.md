# Aangan Capital LAP voice agent

Priya conducts a preliminary Loan Against Property (LAP) eligibility check for existing Aangan Capital customers. The offer is for up to ₹75 lakh. The assignment tests what Priya says, which answers she remembers, and when she ends the call or refers the customer to a specialist. The [four-page assignment brief](prompt-engineer-voice-agent-design-aangan-capital-lap.pdf) defines the requirements.

**Platform used:** Bolna Auto Build. The project owner reports creating Priya with a female voice and Hindi selected. The recruiter’s Google Form is the submission route. The workspace contains preparation materials. The exact prompt used for the final calls and the recording/transcript pairs are pending.

## Project files

| File | Use |
| --- | --- |
| [Bolna baseline](bolna-current-prompt%20copy.txt) | Original nine-section text file supplied beside the PDF. Preserve this file for comparison with the final export. |
| [Prompt audit](docs/prompt-audit.md) | Compare the available configuration evidence with the PDF. Check the source and status of each finding before editing Bolna. |
| [Proposed prompt](prompts/candidate_prompt.md) | Suggested instructions for review and testing. |
| [Final tested prompt](prompts/system_prompt.md) | Placeholder to replace with the verbatim Bolna system instructions used for the selected calls. |
| [Test matrix](docs/test-matrix.md) and [blank test log](docs/test-log.md) | Role-player cues, expected outcomes and a place to record actual observations. |
| [Call evidence guide](call-evidence/README.md) | How to pair real audio with its transcript and check reviewer access. |

## Reproduce a call

1. Open Priya in Bolna. Compare the active instructions with the preserved baseline. Copy the full, separately configured welcome message to the configuration record below. For a baseline call, use that configuration and label the run accordingly.
2. For a proposed change, keep the baseline intact. Apply the selected wording in the test agent and check the welcome message separately. It must verify the named customer before disclosing the relationship or offer. Make sure that the system instructions and welcome message produce one opening question.
3. For the Hindi demonstration, supply fictional test values for `customer_name` (Rahul / राहुल), `agent_name` (Priya / प्रिया), `agent_gender` (female), `company_name` (Aangan Capital) and `language_to_speak` (Hindi). Select a professional voice. For the English-language test, change the language input and use matching speech settings. Restore Hindi for the Hindi demonstration. Check the actual values available in Bolna before each run.
4. Start a real test call with a consenting role-player. Use a fresh conversation and a case from the matrix. Let the role-player speak naturally, ask questions and give partial answers. Listen from the first audio turn, including the welcome message.
5. Copy the exact saved instructions used for the selected calls into the final tested prompt file, replacing its entire placeholder. Record the welcome message, language, voice and version below. After a prompt change, keep the original run and reference its version in the log. Give every retest a new run ID.
6. Follow the evidence guide, then fill in the test log from the actual calls. No application installation or API credentials are needed for these repository files.

| Tested Bolna configuration | Fill after the selected calls |
| --- | --- |
| Agent version, export date or prompt commit | [Pending] |
| Voice and language used per selected run | [Pending] |
| Exact separate welcome message used | [Pending] |

## Submission checklist

- [ ] Run multiple real calls across different scenarios. Include at least one Hindi call (PDF p. 3). The PDF gives no exact total beyond “multiple”.
- [ ] Supply the final system prompt text and verify that it matches the version used on the selected calls.
- [ ] Pair each selected recording with its actual transcript/call log. Use fictional customer details. Check the audio, transcripts, filenames and platform export headers for real personal data.
- [ ] At submission time, set every submitted evidence link to **Anyone with the link can view** and test playback and transcript access while signed out. The PDF requires viewable evidence links. The repository can stay local.
- [ ] Complete the short note below using the actual call log. Describe scenarios planned and changes made after testing. Identify any retest by run ID.
- [ ] Submit the prompt, evidence links and short note through the recruiter’s Google Form.

### Short submission note to complete after testing

**Situations planned.** Identity and privacy, Hindi qualification, eligibility limits, recalled and corrected answers, diversions, busy callbacks, disinterest and the loan-transfer switch. See the matrix for the caller cues.

**Changes after testing.** [Pending real calls. For each change, give the run ID, the behavior heard, the wording changed and the retest outcome. If testing led to no edits, say so after reviewing the calls.]
