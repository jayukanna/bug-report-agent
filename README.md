# bug-report-agent
Bug Report Agent
# Bug Report Agent (n8n + Ollama + Jira)

Turns a failed Playwright test error into a draft Jira bug, using a free local AI model.

## How it works
1. I paste a test error, with steps, into the chat
2. A local AI model (Llama 3.2) writes a bug report
3. A JavaScript check makes sure every field is filled in and the severity is allowed
4. If there are no problems, a Jira bug is created, marked "AI DRAFT"

![Ticket created](good-path.png)
![Ticket blocked](bad-path.png)

## How to run
Start Ollama and n8n, import bug-report-agent.json, then add your own Ollama and Jira credentials.

## What I found
- Without steps, the AI made them up. With steps, it used mine
- It rated the same bug Low, Medium and High on different runs
- So a tester must review every draft

## Known limitations
- The error is pasted by hand, not sent by Playwright
- The check can't tell if the content is true
