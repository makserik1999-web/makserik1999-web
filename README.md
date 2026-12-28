# Marat

I'm a backend dev from Aktau, Kazakhstan. I make AI agents that work inside the tools a company already uses, and they ask a person before sending anything.

### Invoice Chaser

This one chases unpaid invoices. The agent writes the reminders and reads the replies, so if somebody promises to pay on Friday it just leaves them alone till Friday. My code checks all the numbers in the email against the invoice, and then the owner presses Send, Edit or Skip. I keep the approvals in a log that the database won't let anyone edit.

I wrote 18 bad emails to see what gets through, and the first version only caught 5 of them. Now it catches all 18. The last one was "we will take you to court", because there's no number in it to compare, so I added a second AI call that just reads the finished email and can only say no. A person still reads the emails before they go out.

[Watch the video (2:48)](https://youtu.be/kGjjITzVVqU). I made up the company in it. I've also run the agent on my own Gmail and a Google Sheet, but no business is using it yet.

### Morning Brief

Reads Gmail, Google Calendar and Google Sheets and sends the owner one Telegram message every morning with what needs attention. I tried turning some of them off and you still get the message, it just says what's missing.

### Akron

[akronustaz.com](https://akronustaz.com) turns science and math questions into short animated explanations in Kazakh. I'm co-founder and CTO, and I work on the backend with FastAPI, WebSockets, MongoDB and Docker. [Code](https://github.com/makserik1999-web/qwerty-AI)

### Lead Finder

A Telegram bot that reads public channels and finds people who actually need IT work done, without the job ads, self-promo and spam. It also tells you why it picked each one. [Code](https://github.com/makserik1999-web/parserbot)

---

I work with small automation agencies under their brand. If your client wants an agent, [write to me here](https://marat-ai-agents.vercel.app/#contact).
