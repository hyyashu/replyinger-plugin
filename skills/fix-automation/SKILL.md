---
name: fix-automation
description: Find out why a Replyinger automation isn't sending DMs or answering comments. Use when the user says an automation is not working, nobody got the DM, comments are not answered, or a test did nothing.
---

# Find out why it isn't answering

Check in this order and stop at the first cause you find.

1. **The account.** Call `list_accounts`. If its status is `reauth_required`, the connection ended: give the user the link from `get_connect_link`.
2. **Whether it is on.** Call `get_automation_test` with the automation's name.
   - `not_published`: it is still a draft. Offer to show the preview with `preview_publish`.
   - `paused`: offer to turn it back on with `set_automation_status`. That shows a preview first and needs a yes.
   - `not_run_yet`: nobody has set it off. Go to step 3.
   - `ran_no_dm`: it ran, but no DM has gone out. Check again in a minute.
   - `dm_sent`: it works. Ask which person or comment was missed.
3. **What sets it off.** Call `get_automation`. Compare the word, and the post it is limited to, with what the person really typed and where. If `hasUnpublishedChanges` is true, the live version is older than the draft the user sees.
4. **The test itself.** The user's own comments don't count, so it has to come from another account.
5. **Comments from before it went live** are not answered by themselves. `preview_rerun` shows how many could still get a reply, up to 7 days back. `start_rerun` sends them, only after a yes.

Tell the user the cause in one sentence and the one step that fixes it. If nothing explains it, say so and point them to https://replyinger.com/support.
