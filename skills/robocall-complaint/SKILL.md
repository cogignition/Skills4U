---
name: robocall-complaint
description: >
  Handle an unwanted robocall or voicemail through caller research,
  callbacks to gather intel, and drafted FTC, state attorney general,
  and FCC complaints. The assistant places each callback on the user's
  behalf with the user's verified caller ID, after the user approves
  that call. Use when the user gets a spam, telemarketing, or robocall
  call or voicemail and wants the caller identified, a do-not-call
  demand made, or complaints filed with the FTC, their state attorney
  general, or the FCC.
user-invocable: true
---

# robocall-complaint

Take an unwanted call from "I got another spam call" to filed complaints with reference numbers. Callbacks are part of the workflow: you call the spammer back to gather intel, on the user's behalf, after they approve each call. Every filing and every call is the user's to approve. A government form is a submission, so get their yes before the step that submits.

## 1. Gather the facts
Ask only for what you can't find. Use one multi-step question card.
- The caller ID that rang and the callback number they gave, if it was different.
- The date and time of the call in the user's zone, and whether it was prerecorded, a live person, or a recording that transferred to a person.
- What they were selling, and any names or company they used.
- Whether the user is on the National Do Not Call Registry and their state's list, with registration years.
- Whether they saved a voicemail or recording. Ask them to attach it.
Pull the user's name, address, phone, and email from the Vault. Never ask for them in chat, and never put them in this skill.

Keep one folder per caller number under `/workspace/complaints/<number>/`, holding a README, research notes, drafts, and an `evidence/` folder. When the same pitch comes from a new number, start a new folder, but cite the earlier complaints as the same campaign.

## 2. Research the caller (read-only)
- Look up the toll-free number's RespOrg (Somos snapshots, carrier notices) and any known ties.
- Search the trade name in state business registries (start with Florida Sunbiz), the BBB, CourtListener, and FTC, FCC, and state AG enforcement actions.
- Write down your confidence in each finding. A trade name heard on a call is not a legal entity, so never call one confirmed.

## 3. Call back to gather intel
This step is required. Call the number back to gather intel before you draft the complaints. Place each call on the user's behalf with the user's verified caller ID, and only after the user approves that call.
- Use the phone-call tool with the user's verified caller ID. Include the AI-assistant disclosure and any standing script lines the user has set.
- On each call, try to extract the legal company name, the trade name, the rep's name, a mailing address, a callback number, and whether they are the seller or a lead generator.
- State a do-not-call request, and say that refusing to identify themselves will be reported to the FTC.
- Calls must be honest. No pretexting, posing as an interested buyer, or deceptive "trap" questions.
- Don't call on a loop. The phone tool limits calls per number per day, and repeated calls look like harassment.
- Log the time, duration, rep name, and quotes for each call. These are evidence and feed the complaints.

## 4. Draft the complaints
- **FTC Do Not Call:** https://www.donotcall.gov/report.html. It's two pages and the comments box holds 1,000 characters, so keep the text under that. Choose "Warranties & protection plans" for car warranty calls. There's no email field. The confirmation says it was accepted but gives no reference number.
- **State attorney general:** find the state's telephone privacy form. Indiana's is https://inoag.my.site.com/TelephonePrivacyComplaintForm/s/, and IC 24-4.7 and IC 24-5-14 apply there. Indiana wants one form for each call. The time picker steps in 15 minutes, and the form has no county, caller-ID-name, or age fields. Choose the address exactly as entered instead of the USPS suggestion. Attachments must be PDF, PNG, JPG, TXT, MP3, or WAV under about 4.3 MB.
- **FCC (optional):** https://www.fcc.gov/complaints, choosing Phone, then unwanted calls/texts, then all other unwanted calls/messages. It issues a ticket number.
- Federal rule to cite: 47 CFR 64.1200 (TCPA). CAN-SPAM covers email only, so correct that if the user mentions it.
- Fill every placeholder from the facts, the call log, and the Vault before you show the drafts. Show the drafts and get approval to file.

## 5. Prepare the evidence
Convert phone voicemails (usually .m4a) to MP3 before filing: `ffmpeg -i in.m4a -codec:a libmp3lame -q:a 2 out.mp3`. Check the duration and size.

## 6. File through the browser
- Load the `box-desktop` skill. Hand each form to a browser task with every answer spelled out.
- **Warning:** on the Indiana form, clicking Next on the Attachments page submits it, and there is no review page. Get the user's yes to submit before that step, and attach the evidence before clicking Next.
- Ask about the consent page (disclose that they filed, their name, their number) and the truth affirmation. These are the user's choices.
- When adding evidence to an earlier filing, file again and start the comments with "SUPPLEMENT TO <reference number>", explaining that it's the same incident.
- Capture a screenshot of each confirmation page.

## 7. Report back
Send the reference numbers, what was attached, and the confirmation screenshots. Record them in the caller's README. Offer the FCC filing if it hasn't been filed. After this report, do not place another call to the spammer unless the user asks.
