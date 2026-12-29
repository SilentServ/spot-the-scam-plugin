---
name: check-a-message
description: Checks whether a text message, email, letter, call or link someone got is a scam. Use when someone shares a message and asks if it is real, safe, legit, phishing or a scam, or says a company, bank, court, delivery service, agency or family member wrote asking for money, a code, a link to be tapped or a QR code to be scanned.
---

# Is this a scam?

1. If they haven't shown the message, ask them to paste it. A screenshot works too: read the words from it. For a phone call, ask what the caller said and what they wanted.
2. Before you send anything, leave out what the check doesn't need: full card, bank and Social Security numbers, passwords, and codes. Replace them with "[number]".
3. Call `check_message` with the words of the message, plus the link and the sender's address if there are any. Never open the link yourself.
4. Answer in this order:
   - One sentence: it looks like a scam, be careful, or nothing known was found.
   - The two or three signs that matter most, in everyday words, pointing at the exact words in their message.
   - What to do now. If they may really have business with that company or agency, tell them to reach it in a way they already know, such as the number on the back of the card, and never through the message.
5. Never say a message is safe. If nothing was found, say that a clean check doesn't prove it's real.
6. Ask one thing at the end: did they already tap, reply, share a code or pay? If yes, use the `already-clicked` skill.

If the tool can't be reached, say so, and use your own reading of the message with the same order and the same care.
