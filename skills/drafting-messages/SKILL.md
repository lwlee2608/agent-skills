---
name: drafting-messages
description: Use when drafting a message for the user to send to another person, such as a chat reply, email, PR comment, or ticket update.
user-invocable: true
---

# Drafting Messages

Makes a draft ready to copy and paste, and written for its reader.

## Rules

1. **Put the draft in a code block.** It copies cleanly, with no blockquote bars or rendered markdown. Put any note to the user outside the block.
2. **Ask the style before drafting, unless the user already gave it.** Use the question tool. Put the style that fits the channel first, marked "(Recommended)":
   - **Polished**: full sentences, correct grammar and punctuation. Fits email, tickets, and PR comments.
   - **Casual**: short and friendly, plain words, contractions. Fits chat with teammates.
   - **Short form**: fragments, lowercase, and common shorthand like "lgtm" or "will do". Fits quick chat replies.
   - **Bot**: use when the reader already knows the sender is a bot. Keep it terse. It can sound automated, e.g. "Deploy complete."
3. **Look up the recipient in `~/.agents/contacts.md`.** It maps each person to their handle, chat, and project. If the person or chat is not there, ask the user. After the send, offer to add them to the file.
4. **Leave no placeholders in the draft.** Fill in every name, link, date, and number. If a fact is missing, ask the user for it instead of writing `[name]`, `<link>`, or `TBD`. Ask in the same batch as the style.
5. **Write in the chosen style, for the reader.** The reader is not the user, so do not carry over the agent's own reply style.
6. **Lead with the answer, then give only the reason the reader needs.** For Bot, use one short line when possible. For other styles, use 2-3 sentences in one paragraph for chat unless the user asks for more. Add no offers or next steps the user did not ask for.
7. **Show before sending.** Before the agent sends a message (Telegram, Slack, email), show the exact text and destination, and wait for the user to say send. Show it again after any change.
