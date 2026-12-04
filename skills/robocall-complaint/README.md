# robocall-complaint

Handles an unwanted robocall or voicemail from intake through filed
complaints. Callbacks are part of the workflow: the assistant calls
the number back to gather intel, on the user's behalf with their
verified caller ID, and only after they approve that call. Drafts go
to the user before anything is submitted.

This skill does not read a Hegemonikron protocol or data snapshot. It
is a standalone Dialog skill.

## Configuration

No environment variables. Personal identity (name, address, phone,
email) comes from the host's personal-data store (the Vault). Never
ask for those in chat, and never write them into this skill.

Per caller number, keep a folder:

```
/workspace/complaints/<number>/
├── README.md
├── research notes
├── drafts
└── evidence/
```

A new number with the same pitch gets its own folder. Cite earlier
complaints as the same campaign.

## Invocation

### Dialog

```
/robocall-complaint
```

The skill asks only for facts it cannot find (caller ID, callback
number, date and time, pitch, do-not-call registration, and any
saved recording). There are no flags.

### Routine

Not a scheduled skill. Invoke it when a robocall or voicemail
arrives. The prompt is the same if a harness calls it.

## What it does

1. Gathers the facts of the call.
2. Researches the caller from public sources and records confidence.
   A trade name heard on a call is not a confirmed legal entity.
3. Calls back to gather intel. Required. Each call waits for the
   user's approval, uses their verified caller ID, and includes the
   AI-assistant disclosure. Try to extract the legal company name,
   the trade name, the rep's name, a mailing address, a callback
   number, and whether they are the seller or a lead generator.
   State a do-not-call request, and say that refusing to identify
   themselves will be reported to the FTC. Log time, duration, rep,
   and quotes. That log feeds the complaints.
4. Drafts FTC Do Not Call, state attorney general (Indiana's
   telephone privacy form is the worked example), and optional FCC
   complaints. Shows the drafts and waits for approval to file.
5. Converts voicemail to MP3 when the filing needs it.
6. Files through the browser only after the user says yes. On the
   Indiana form, Next on the Attachments page submits, and there is
   no review page.
7. Reports reference numbers, attachments, and confirmation
   screenshots. Does not place another call after that report unless
   the user asks.

## What it doesn't do

- **Never calls without a yes for that call.** Approval is per call.
- **Never uses a pretext.** No posing as a buyer, and no deceptive
  "trap" questions. Calls are honest.
- **Never calls on a loop.** Respect the phone tool's per-number
  daily limit. Repeated calls look like harassment.
- **Never files without a yes.** A government form is a submission.
- **Never stores personal data in this skill.**

## Files

```
robocall-complaint/
├── SKILL.md     # frontmatter + the prompt the agent runs
└── README.md    # this file
```
