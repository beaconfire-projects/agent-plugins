# Interview questions

Searching historical interview questions, ranking the most frequent ones and reading one interview's stored document moved to the
`data-warehouse` MCP server (`interview-question-search` skill; tools `search_interview_questions`, `get_question_frequency`,
`get_interview_document`). Use that skill for any question lookup. This server keeps only the one **write**:
`marketing_refresh_interview_questions`, listed in [Tool boundary](tool-boundary.md) (tag `marketing`). If it is missing or its tags cannot be
verified, stop and report the gap; never fall back to REST, SQL or scripts.

## Where the data comes from

When an interview is saved with an **Interview Questions Link** (a Google Doc), the backend fetches the document in the background, keeps its
two sections (`Question List` and `Code Question List`), splits them into individual questions and embeds each one. Every question is typed
`non_code` or `code`. Clearing the link or deleting the interview removes the stored questions.

## Refresh

`marketing_refresh_interview_questions(interview_code)` fetches the interview's link again and rebuilds its questions and embeddings.

1. Read the stored document first with `dw:get_interview_document(interview_code)` (data-warehouse MCP). Refresh only when its `status` is
   `pending` or `failed`, or the user says the link or document changed and nothing updated. The warehouse copy can lag the live system by a
   minute, so a very recent edit may still show the old state; wait a minute before concluding it did not update.
2. Call refresh with the Interview ID (`INT-…`). It reads a Google Doc and calls OpenAI, so it can take seconds. Report the returned `status`
   and `last_error`; do not retry in a loop.
3. A `failed` status with a 403/404 message means the backend cannot read that Google Doc (permission or deleted file). Refreshing will not
   help; ask the owner to share the document with the service account or correct the link on the interview (Interview workflow).

## Error handling

- `not_found: Interview not found`: the code does not exist or is outside the caller's scope. Do not search for a way around the scope.
- `interview_questions_failed`: the operation could not be completed and the outcome may be unknown. Read the document back with
  `dw:get_interview_document` (allow a minute for the copy to catch up) before any retry.
- The tool never changes the interview record or its link; to correct the link use the Interview workflow.
