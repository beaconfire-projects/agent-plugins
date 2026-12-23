# ATS Offer Pipeline people (admin, read only)

`list_offer_pipeline` lists the records of the ATS Offer Pipeline page (`recruiting.beaconfireinc.com/offer-pipeline`) and adds what ATS does not hold: whether the person is onboarded, whether they are in drill, and whether Slack is activated. It needs the `admin` or `recruiter_manager` role; for anyone else the server refuses, so tell the user and do not retry. It changes nothing.

## What a row is

One row per **Offer Pipeline record**, newest first, as on the ATS page: a person with several applications has several rows (`recordId` and `recordNo` tell them apart; `candidateId` is the person). Each row has the record (`status`, `stage`, `offerStatus`, `contractStatus`, `departureStatus`, `orientationStatus`, `positionName`, `batchName`, `atsRecruiterId`, `recruiterName`, `createdAt`, `updatedAt`), the person's `name` and `email` (no phone), and:

| Field | Meaning |
| --- | --- |
| `orientationStatus` | ATS Orientation status: `NONE` (not set), `SHOW` or `NO_SHOW`. |
| `onboarded` | HR has an onboarding of this person in status ONBOARDED **or** PENDING_ONBOARDING (submitted, waiting for HR). |
| `inDrill` | Drill has a trainee row for this record (drill writes it when the offer is signed). |
| `drillStatus` | When in drill: `ACTIVE`, `QUIT`, `FILTERED` or `TRANSFERRED`. `null` when not in drill. |
| `drillAccountBound` | The trainee has a drill account (matched by email). |
| `slackActivated` | `true` or `false` when drill knows it; **`null` means unknown** (no drill account, not in a batch roster, or Slack data not synced yet). |

**Never read `null` as "no".** `slackActivated: null` is not "not in Slack". As of now the Slack data is not there yet, so it is `null` for everyone: say "Slack status is not available yet" rather than counting people as not joined. Likewise `drillStatus: null` means not in drill, not quit.

ATS supports `NONE` since 2026-12-23. Before that every record started as `SHOW`, so `SHOW` on an older record may only be the old default: when the user counts who attended Orientation, say so.

## Call

`list_offer_pipeline` with any of:

- `status`: one or several of `ADDED`, `APPROVAL_PENDING`, `APPROVAL_REJECT`, `APPROVAL_ON_HOLD`, `OFFER_NOT_CREATED`, `OFFER_SENT`, `OFFER_REJECTED`, `OFFER_WITHDRAWN`, `OFFER_EXPIRED`, `OFFER_REACTIVATED`, `CONTRACT_PENDING_SIGNATURE`, `CONTRACT_SIGNED`, `CONTRACT_REJECTED`, `QUIT`, `FILTER`. "Signed" means the `CONTRACT_*` statuses plus `QUIT` and `FILTER` (those two are after signing); say which you used.
- `orientationStatus`: one or several of `NONE`, `SHOW`, `NO_SHOW`. `NONE` includes records without a value.
- `atsRecruiterId`: the ATS recruiter id shown in the rows. Take it from a result, never guess it from a name; to see one recruiter's people, list first and read the id from a row of that recruiter.
- `batch`: a batch id (exact) or part of the batch name, any case (for example `java full stack`); the rows show `batchId` and `batchName`. Use it for "the people of batch X" instead of paging through everything. It matches by name, so if a name matches more than one batch, say so.
- `onboarded`, `inDrill`: `true` or `false`.
- `page`, `pageSize` (up to 100, default 50). Results return `total`, `page`, `pageSize`, `hasMore`.

To answer "how many", use the filters with `pageSize` 1 and report `total`; do not page through everything to count. Combine filters for questions like "signed but not onboarded" (`status` signed statuses, `onboarded` false) or "onboarded but not in drill" (`onboarded` true, `inDrill` false).

## Showing it

- Show tables of name, status, the flags and the batch. Show the email only when the user asks for it or for one person, not in long lists. Times are US Eastern as everywhere in this skill.
- The data comes from the data warehouse and trails ATS, HR and drill by a short sync delay: if a very recent change is missing, say so.
- If the server answers that the data warehouse is not configured or did not answer, quote the message and stop: there is no other source, and nothing was changed.
