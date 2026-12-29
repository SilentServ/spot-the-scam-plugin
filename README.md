# Spot the Scam

Got a strange text, email or call? Show it to Claude and ask if it's a scam. You hear what gives it away and what to do next. If you already clicked, replied or paid, it walks you through the steps, most urgent first, with words to say on the phone.

It's free, and there's no account.

## What's inside

- **check-a-message**: reads a message, email or link and says "looks like a scam", "be careful" or "nothing known was found". It never says a message is safe.
- **already-clicked**: the steps to take after a scam worked. They follow the Federal Trade Commission's own advice.

## Try it

- "I got this text about an unpaid toll. Is it real?"
- "My dad gave a caller a code from his bank. What do we do now?"

## What it sends, and where

Both skills use one online tool, at `https://api.silentserv.dev/spot/mcp`, run by SilentServ.

- When you ask about a message, its words, the link and the sender's address go to that tool. It looks up how old a linked site is and whether it's on a list of dangerous sites, by asking public registries and Cloudflare. For a short link, such as bit.ly, it also asks the shortening service where it leads. The message is read, answered and dropped. We keep a count of answers, never the text.
- When you ask what to do, only the choices that fit go there, such as "gave a code".
- The plugin runs nothing on your computer, reads none of your files, and asks for no passwords.

Privacy: https://silentserv.com/privacy

## Good to know

It can be wrong. When in doubt, reach the company or person in a way you already know. The tool is shared, and it stops for the day after a set number of answers.

Made by [SilentServ](https://silentserv.com), who also run [spotthescam.ai](https://spotthescam.ai). Spot the Scam isn't part of any company or agency it mentions.
