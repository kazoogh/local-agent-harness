# Deferred Verification Cases

Local Study Assistant | Local Agent Systems | Jason Galanie

These cases carry forward from the reserved IDs in the case registry. Run them when their corresponding scope returns. Current status for every case is Deferred / Not Run.

| Case | Requirement | Procedure | Expected result |
| --- | --- | --- | --- |
| TC-014 | REQ-14 | Focus the note field with a screen reader. Start a background job and trigger progress and terminal states. | Status is announced without moving focus or interrupting typing. Completion or failure remains visible. |
| TC-015 | REQ-15 | Create a recurring rule for a time zone crossing a daylight saving transition. Link material to one meeting and revise the rule. | Affected dates use the correct offsets or explicit ambiguity errors. The linked meeting remains available. |
| TC-016 | REQ-16 | Save a note beside readable slides. Ask for suggestions, accept one evidence-backed edit, and repeat with an image-only slide. | Accepted edits create a separate revision with exact evidence. The original remains unchanged, and no slide claims are added for unreadable slides. |
| TC-017 | REQ-17 | Import a readable PPTX with distinct text on two slides. Repeat with a malformed presentation and an oversized archive. | Text citations preserve slide numbers. Malformed and oversized inputs report errors without publishing partial sources. |
| TC-018 | REQ-18 | Invoke a permitted operation from a trusted local desktop page. Try the same method from an untrusted surface and an unlisted method from the trusted page. | The trusted allowed request completes. The other requests return access errors and cause no write. |
| TC-019 | REQ-19 | Submit an answer to a saved quiz item. Repeat with local inference unavailable. Start from a fixture with a known expected answer and citation. | The expected answer and source remain available in both attempts. Generated feedback is formative when available, and model failure is reported. |
| TC-026 | NFR-07 | Generate enough metadata events to trigger rotation, with a unique token in note text. Disable log writes and save another note. | Rotation stays within configured limits, the token is absent from diagnostics, and notes still save when logging fails. |

