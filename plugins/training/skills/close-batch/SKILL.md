---
name: close-batch
description: Close a training batch with drill_close_batch: hand the ACTIVE trainees of a batch to Marketing, which turns them into Candidates (Bench, In Preparation), copies Visa, date of birth and address from the HR record, and creates the four post-training progress tasks. Use for "close the batch", "finish training of batch X", "convert the trainees of a batch to candidates". Trainer Manager or Admin only; a batch can be closed once; preview first, then a second explicit confirmation. Not for trainee exits, attendance or weekly 1-on-1 work (use those skills) and not for the progress tasks afterwards (marketing-system, candidate-progress).
---

# Close batch

Close batch is a drill operation. `drill_close_batch` calls Marketing, and only after Marketing has processed **every** ACTIVE trainee successfully does drill record the batch as closed. The tool is listed only for Trainer Managers and Admins.

## Flow

1. Find the batch with `drill_list_batches` (take `batch_id`, the Mongo batch id) and, if useful, the roster with `drill_list_trainees` (`training_status` ACTIVE). Ask when several batches match.
2. **Preview**: `drill_close_batch(batch_id, confirm=false)`. Nothing is written. Show the user:
   - `to_convert`: trainees that will become Candidates;
   - `already_converted`: people who are already Candidates; they are updated to Bench / In Preparation as well;
   - `no_person`: trainees with no Marketing Person. Persons are never created here.
3. If `no_person` is not empty (`can_close=false`): tell the user exactly who is missing and **stop**. Closing would be rejected and nothing saved for anyone. The Person must be created in Marketing first, then preview again.
4. Otherwise ask for a **second, explicit confirmation** ("Close batch X and convert N trainees? A batch can be closed only once."). Only after a clear yes call `drill_close_batch(batch_id, confirm=true)`.
5. Report only what the server returned. If it returns an error, show the message as is and do not retry blindly; the batch is not recorded as closed after a failure, so after a fix the same call can be made again. `ALREADY_CLOSED` means the batch was closed before: say so, nothing changed.

## What closing does

- Candidate type Bench, marketing status In Preparation, current batch set.
- Visa (type, start, end), date of birth and current address are copied from the HR onboarding record onto the Person.
- Four progress tasks per trainee are created with **no assignee**: Tech Mock, Project Script, BQ Mock, FloCareer. A Trainer Manager or Admin then assigns the TA (Tech Mock, BQ Mock) and the primary trainer (Project Script, FloCareer) in the `candidate-progress` skill of the marketing-system plugin.

## Rules

- Never confirm on the user's behalf; the preview and the confirmation are two separate steps.
- A tool the user may not use is not in the tool list or answers `FORBIDDEN`: say so and do not look for another way.
- Reads use the Data Warehouse and lag about a minute; take the result of the write call as the truth.
- Minimize personal data in replies. Answer in the user's language; tool arguments stay in English.
