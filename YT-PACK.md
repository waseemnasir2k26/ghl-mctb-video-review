# YT PACK — GHL Missed-Call Text-Back (Claude Code)

NOT UPLOADED. Waseem reviews and publishes by hand.

## Title

Claude Code Built My GoHighLevel Missed-Call Text-Back Workflow (One Prompt)

A/B alternate: GoHighLevel + Claude Code: Build a Missed Call Text Back Workflow, Step by Step

## Thumbnail

A (16:9): thumbs/thumb_A_1280x720.png ("ONE PROMPT. BUILT.") · alt B: thumb_B_1280x720.png · Short cover: cover_C_1080x1920.png

## Description

I connected Claude Code to GoHighLevel with the official MCP server, pasted one prompt, and it built a full missed-call text-back + booking workflow for a dental office: tag, text with booking link, opportunity in the pipeline, team alert, wait for reply, one nudge. Then I tested it on a test contact and read the logs.

Free master prompt, test prompt and workflow files:
https://github.com/waseemnasir2k26/ghl-missed-call-text-back-claude-code

Connect GoHighLevel to Claude Code:
claude mcp add --transport http highlevel https://services.leadconnectorhq.com/mcp/anthropic/v2
Then type /mcp, pick highlevel, press Authenticate, choose your sub-account.

Honest note: my demo account has no phone number connected, so the missed-call trigger and the text delivery were not tested on a real call. Everything else ran: tag, wait, opportunity, notification, wait-for-reply. The SMS step logged "skipped: No Phone number". Connect an LC Phone number, call once, let it ring out, then go live.

Go-live checklist:

1. Check the booking link (custom value)
2. Register your texting number (A2P 10DLC in the US)
3. Turn off any other missed-call text-back so nobody gets two texts
4. Place one real test call, then publish inside GoHighLevel

Chapters:
0:00 Intro: one prompt, one workflow
0:11 What we build
0:42 Step 1: Connect GoHighLevel to Claude Code
1:10 Step 2: The master prompt
1:43 Step 3: Claude Code builds it (replay)
2:58 Step 4: What got saved in GoHighLevel
3:52 Dentist vs HVAC copy
4:13 Step 5: Test it (logs + what it proves)
5:27 Go-live checklist
5:45 Free repo + get it built

Want this built and managed for your business or your clients? Message us: https://skynetjoe.com/contact
Waseem Nasir, SkynetLabs

## Tags

gohighlevel, claude code, ghl mcp, missed call text back, gohighlevel workflow, ghl automation, claude code mcp, dental marketing automation, hvac automation, ai automation agency

## Pinned comment

The master prompt, the test prompt and the workflow JSON are free here: https://github.com/waseemnasir2k26/ghl-missed-call-text-back-claude-code
Which workflow should Claude Code build next: no-show recovery or review requests?

## Short (9:16) caption

Claude Code built this GoHighLevel workflow from one prompt. Missed call → text + booking link. Free prompt: link in bio / github.com/waseemnasir2k26/ghl-missed-call-text-back-claude-code
