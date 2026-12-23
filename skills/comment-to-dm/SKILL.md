---
name: comment-to-dm
description: Set up an Instagram or Facebook automation in Replyinger that sends a DM when someone comments a word, messages a word, or replies to a story. Use when the user wants to send a link, guide or price list to people who comment, collect emails in DMs, or automate DM replies.
---

# Set up an automation

An automation goes live only after the user has seen exactly what it will send and said yes.

1. **Find out what is missing.** You need three things: what sets it off (a word in a comment, a word in a DM, or a story reply), what people should get, and the user's real link. Ask only for what they haven't said, in one message.
2. **Pick a template.** Call `list_templates` and choose the closest one. Common ones: `comment_to_dm` sends a link to people who comment, `email_list` asks for an email first, `dm_keyword` answers a word in DMs, `story_replies` answers story replies.
3. **Make the draft** with `create_automation`. Nothing goes live and nothing is sent.
4. **Fill it in.**
   - For the word and the link only, use `edit_keywords_and_links`. It keeps everything else.
   - For the messages, or to limit it to one post, read the draft with `get_automation`, change its `recipe` or `flow`, and save the whole of it with `save_automation`. Use `list_posts` to find the post.
5. **Show the preview** from `preview_publish`: what sets it off, every message, every link, and any warning. A sample link warning means the user's own link is still missing, so ask for it.
6. **Publish** with `publish_automation` and the preview's `confirm` code, only after a clear yes. If the code is refused, the draft changed or ten minutes passed: preview again.
7. **Help them test it.** Pass on `howToTest` from the result. The test must come from another account, because the user's own comments don't count. Then check `get_automation_test`.

## Writing the messages

- Choose one short word that is easy to type, such as GUIDE or PRICE.
- Say what they are getting in the first line, and put one link on one button.
- Write the way the user writes. Don't promise anything they didn't say.
