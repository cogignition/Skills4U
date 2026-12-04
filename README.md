# Skills4U

Skills4U holds standalone, shareable agent skills. Each skill is one folder under `skills/`.

## Skills

### robocall-complaint

Handles an unwanted robocall or voicemail. The assistant researches the caller, calls the number back to gather intel, and drafts FTC, state attorney general, and FCC complaints. Each callback happens only after you approve that call. On the call, the assistant asks for the legal name, trade name, rep, address, callback number, and whether the caller is the seller or a lead generator. The calls are honest, include an AI disclosure, and do not loop.

## Install

Drop the `skills/<name>/` folder into your agent's skills directory.

For robocall-complaint, copy `skills/robocall-complaint/` so the agent can read `SKILL.md` from that folder.
