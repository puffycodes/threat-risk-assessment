# Submission of Clarifications

## Purpose

- Allow a user to answer clarification questions in the assessment browser, and submit the answers for the next re-assessment.
- Part of the assessment browser; see features.md.

## Workflow

- Link from an "Answer clarification questions" option on each subject's Questions page.
- Ask who is answering (name or role) at the start of a session.
    - Required before submitting; it is recorded as Answered by for every answer in the submission.
- Show the list of clarification questions that are Open, in file order (the file puts the most important first).
    - Answered in part questions are not offered: the assessor adds an Open follow-up question for what is missing.
    - For each question, show the question, its Why it matters text, and any answer already given in the clarifications file or in a pending submission, so the user doesn't answer it twice by mistake.
- For each question, allow the user to:
    - Write a free-text answer
    - Mark it "Don't know"
    - Skip it
    - Edit any answer given in this session, until the session is submitted.
- Save the answers.
    - Save the session (who is answering, and the answers so far) as a draft, so the user can close the browser and later load and continue.
    - Save automatically as the user types, and also when they choose Save.
    - One draft per subject: output/{{project-description}}/answers/draft.md
    - If the draft can't be read, show an error and turn off saving and Cancel, so the draft isn't overwritten.
- Submit the answers.
    - Before submitting, show a summary: questions answered, marked "Don't know", and skipped.
        - A question marked Answer but left empty counts as skipped; say so in the summary.
    - Don't submit until:
        - who is answering is filled in
        - there is at least one answer or "Don't know"
        - no answer contains what looks like a full card number
        - every question that changed since it was answered has been reviewed (see Questions that change before submission)
    - Write the submission as a new file: output/{{project-description}}/answers/answers-<YYYYMMDD-HHMMSS>.md
        - Never overwrite a file; if the name is taken, add a suffix (-2, -3 and so on).
    - Time stamp the submission in local time with the UTC offset, for example 2026-10-08T15:05:12+08:00.
    - Clear the draft after a successful submission, so the user starts a new session with no answers.
- Cancel changes since the last Save.
    - Upon user confirmation, forget all changes made in the current session after the most recent save.
    - A previous save, if any, should still be retained.
    - The most recent save is the last time the user chose Save, not an automatic save. The draft keeps that save as a checkpoint; Cancel goes back to it, or clears the draft if the user never chose Save.
- Withdraw a submission.
    - A pending submission can be withdrawn from the browser before a re-assessment uses it.
    - Withdrawing sets its Status to Withdrawn; the file is kept as a record.

## Submission file format

- Header table:
    - Status: Pending, Used in TRA version X.Y (set by the assessor), or Withdrawn
    - Submitted: the time stamp
    - Answered by: name or role
    - Clarifications file: file name and the version the answers were given against
- One section per answered question, headed `### Q-NN: <short title>`, with:
    - **Question:** the question text as it was shown
    - **Answer:** the user's answer, in their words
- A list of the questions marked "Don't know", with no answer, so the assessor can suggest someone else to ask.
- Skipped questions are not listed.

## Rules

- Record answers as the user wrote them; don't add, change or interpret anything.
    - The one exception: put a backslash before an answer line that starts with a Markdown marker (#, |, >, a list marker, a number followed by . or ), a code fence, or a line of only - or = characters, which would turn the line above it into a heading), so it can't be read as a heading, table, list or code block. Hide the backslash when showing the answer; the assessor keeps it when copying.
- Show every answer already in the clarifications file for a question: the Answer and any Further answers, each with who answered and when.
- Secrets:
    - Warn the user if an answer seems to contain a password, key or token, and suggest recording only that the item exists.
    - Don't accept an answer that contains what looks like a full card number (13 to 19 digits that pass the Luhn check). Don't save it in the draft either: the draft keeps that answer blank, so the number never reaches the disk.
- Questions that change before submission:
    - If the clarifications file has changed since the session started, show which of the session's questions changed, or are no longer Open, and let the user review them before submitting. The user marks them as reviewed once checked.
- Contradictions:
    - The browser doesn't check answers for contradictions, because it uses no agent. The assessor checks them when it uses the submission, including two pending submissions that answer the same question differently.

## Security

- The browser writes only to output/{{project-description}}/answers/, and only for a subject that has a clarifications file.
- Accept saves, submissions and withdrawals only from the browser's own page, so another website open in the same browser can't send answers.
- Limit the size of an answer and of a submission.
- Like every other output file, the answers stay out of git (output/ is git-ignored).

## Constraints

- Should not need to invoke any agents or skills.
- Should not modify the clarifications file, or any other document of the threat risk assessment; write only the draft and submission files described above.
