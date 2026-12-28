# Bug Report Agent (n8n + Ollama + Jira)

Turns a failed Playwright test error into a draft Jira bug, using a free local AI model.

## How it works
1. I paste a test error, with steps, into the chat
2. A local AI model (Llama 3.2) writes the title and suggests a severity
3. JavaScript copies expected and actual directly from the error, then checks the report
4. If there are no problems, a Jira bug is created, marked "AI DRAFT"

![Ticket created](good-path.png)
![Ticket blocked](bad-path.png)

## How to run
Start Ollama and n8n, import "Bug Report Agent.json", then add your own Ollama and Jira credentials.

## What I found while testing the AI
- It removed the only difference between expected and actual, so the ticket described no bug
- On another run, it swapped expected and actual
- So code now handles the facts, and the AI handles only the wording
- It rated the same bug Low, Medium and High on different runs
- Without steps, it made them up

## Known limitations
- It can't tell a broken test from a broken app, so a tester must review every draft
- It only handles errors with "Expected" and "Received" text in quotes
- The error is pasted by hand, not sent by Playwright
