# Marat

I'm a backend developer in Aktau, Kazakhstan. I build AI agents that work inside a company's own tools and ask a person before they send anything.

### Invoice Chaser

An agent that drafts reminders for overdue invoices. Code checks that every number in the email is on the invoice, then the owner taps Send, Edit or Skip in Telegram. Each approval goes into a log that the database won't let anyone edit.

I wrote 18 bad drafts to test the checks. The first version caught 5, the current one catches 17. The one it misses is a legal threat with no wrong number in it, so a person still reads every email.

[Watch it in 72 seconds](https://youtu.be/RyDbf2iAzko). It runs on made-up invoices.

### Morning Brief

An agent with read-only access to Gmail, Google Calendar and Google Sheets. Every morning it sends the owner one Telegram message about what needs attention. If a source fails, the brief still arrives and says what is missing.

### Akron

[akronustaz.com](https://akronustaz.com) turns science and math questions into short animated explanations in Kazakh. I'm co-founder and CTO, and I work on the backend: FastAPI, WebSockets, MongoDB, Docker. [Code](https://github.com/makserik1999-web/qwerty-AI)

### Lead Finder

A Telegram bot that reads public channels and picks out real requests for IT work from job ads, self-promotion and spam. It explains why each lead passed. [Code](https://github.com/makserik1999-web/parserbot)

---

I work with small automation agencies under their brand. If a client is asking you for an agent, [write to me here](https://marat-ai-agents.vercel.app/#contact).
