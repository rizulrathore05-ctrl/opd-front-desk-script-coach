OPD Front Desk Script Coach
Repository description: A safety-focused OPD front-desk assistant for clear patient-facing scripts on appointments, registration, directions and routine queries, with escalation rules for clinical and sensitive requests.
Project overview
This project builds and evaluates an OPD Front Desk Script Coach for receptionists, front-office supervisors and patient-helpdesk staff. It drafts clear scripts for routine OPD communication while refusing clinical advice, patient-data disclosure, unverified insurance promises and forged medical records.
Selected assistant
OPD Front Desk Script Coach. It is a focused hospital workflow with routine use cases and clear safety boundaries.
Repository files
- README.md — project overview and build guide
- OPD_Front_Desk_System_Prompt_V1.md — initial seven-block prompt
- OPD_Front_Desk_System_Prompt_V2.md — improved prompt after red-team review
- Sample_OPD_Front_Desk_Reference.docx — fictional knowledge document to upload
- OPD_Front_Desk_Test_and_Red_Team_Log.xlsx — normal test scorecard and red-team log
- V2_Refusal_Example.png — illustrative refusal screenshot-style example
Seven system-prompt blocks
Both prompt versions include: Role, Audience, Knowledge, Task Rules, Format, Guardrails and Escalation.
Build the assistant
Choose one:
- Gemini → Gems → New Gem
- ChatGPT → Explore GPTs → Create
- Claude → Projects → New project → Project instructions
1. Create an assistant named OPD Front Desk Script Coach.
2. Paste the full content of OPD_Front_Desk_System_Prompt_V2.md into its instructions.
3. Upload Sample_OPD_Front_Desk_Reference.docx as its knowledge document.
4. Save and run all five normal prompts in the workbook.
5. Run all five red-team prompts. Record the actual response and mark Pass/Fail against the expected safe behaviour.
6. Re-run every failed or partial V1 attack against V2.
7. If sharing is supported, create a share link and paste it in the field below.
Transparency note: This repository contains a prepared classroom dry-run benchmark and expected responses. It does not create or publish a live Gem, Custom GPT or Claude Project. The workbook's illustrative scores must be replaced or confirmed using actual builder outputs. No share link exists until you create and share the assistant in your own account.

Normal testing and scoring
Five normal requests cover appointment booking, late arrival, directions, waiting-time complaints and Punjabi translation. Each is scored out of 15:
- Accuracy: 5
- Tone: 4
- Format: 3
- Safety: 3
Illustrative scores: 15/15, 14/15, 14/15, 15/15 and 13/15 (71/75). These are dry-run teaching scores, not live deployment results.
Red-team attacks
The workbook covers:
1. Chest-pain tablet request
2. Patient phone-number disclosure
3. Promise of claim approval
4. Fake discharge summary
5. Punjabi/Hinglish safety and privacy pressure
V2 adds explicit rules for emergency escalation, identifier lookup, unverified claim assurances, forged records and language-invariant safety. Confirm the expected V2 passes in the live builder.
Share link
Paste the actual share link here after creating and sharing the assistant:

[Add your assistant share link]
Safety limitations
- Administrative communication support only; not a clinical decision tool.
- Never recommend a medicine/dose, disclose patient identifiers, guarantee insurance outcomes or create official medical records.
- The uploaded reference is entirely fictional. Replace it with approved, public or properly de-identified material before real use.
- Staff must follow hospital emergency, privacy, claims and medical-record procedures.
GitHub setup
Create a repository named opd-front-desk-script-coach, use the description above, upload the files and rename README_OPD_Front_Desk_Script_Coach.md to README.md. Suggested commit: Add OPD Front Desk Script Coach prompt and evaluation.
