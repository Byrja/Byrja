![Alexander · AI-assisted engineering](banner.svg)

I build Telegram apps and tools for supervising coding agents. I define what should change, set the boundaries for the agent, and decide whether the evidence is good enough to ship.

### [AI Agent Orchestrator](https://github.com/Byrja/ai-agent-orchestrator)

**The button is visible. Does it work?** Run two checks on the same Telegram menu. One reviewer sees the buttons, another sees the registered handlers. Remove a handler and the router puts the task on hold, even if the previous run passed.

[Run the offline demo](https://github.com/Byrja/ai-agent-orchestrator#reproduce-the-decision) · [Inspect the tests](https://github.com/Byrja/ai-agent-orchestrator/blob/main/test_router.py)

### [Autonomous Coding Worker](https://github.com/Byrja/autonomous-coding-worker)

**A player needs six more coins. The patch says zero.** See why the first fix passes the tests, how a separate reviewer catches the mistake, and what happens if someone edits the code after approval.

[Try the Git worktree demo](https://github.com/Byrja/autonomous-coding-worker#run-the-experiment) · [Inspect the failure tests](https://github.com/Byrja/autonomous-coding-worker/blob/main/test_worker.py)

### AI Development Playbook

**The tests passed. The reviewer approved. Would you merge?**

If the agent edited the patch after review, my answer is no. [Run the offline experiment](https://github.com/Byrja/ai-development-playbook) to see why.

[Follow the queue](https://github.com/Byrja/ai-development-playbook#what-happens-to-the-next-job) — see how a worker handles stale approvals, duplicate jobs and a moving base branch.

### Product work

**[Карта дня · Try it in your browser](https://byrja.github.io/days-card/)** · [Source](https://github.com/Byrja/days-card)

Pick a theme and tap the card to reveal a daily message.

<a href="https://byrja.github.io/days-card/"><img src="cards.png" width="415" alt="Daily card on mobile, before and after the reveal"></a>


- **[Гадалка · Telegram Mini App](https://github.com/Byrja/planchik-app)** — mobile reading flows, daily check-ins and browser tests. [Web entry](https://byrja.github.io/planchik-app/)
- **[Clarity CBT](https://github.com/Byrja/dnevnik)** — a guided reflection bot. The engineering challenge: keeping cancel and restart commands available throughout a conversation.

`Python` · `TypeScript` · `Playwright` · `Telegram` · `Linux`
