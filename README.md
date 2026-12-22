![Alexander · AI-assisted engineering](banner.svg)

I build Telegram apps and tools for supervising coding agents. I define what should change, set the boundaries for the agent, and decide whether the evidence is good enough to ship.

**[Would you merge? Try the interactive review →](https://byrja.github.io/ai-engineering-workflow/)**

Challenge a coding agent’s patch, request a fix, then see what happens if the code changes after approval. [Browser simulation source](https://github.com/Byrja/ai-engineering-workflow) · [Product case studies](#product-work)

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

**[Пацанский Ход · Telegram RPG](https://t.me/kolyan_byrbot)** · [Inside the game economy](https://github.com/Byrja/Byrja/blob/main/gop.md)

Tap **Work** after a break. The server calculates how much energy you recovered, then tells you when to try again or pays out the job with your bonuses.

<a href="https://github.com/Byrja/Byrja/blob/main/gop.md"><img src="gop.png" width="415" alt="Work action: low energy returns a wait time without a payout; enough energy triggers bonuses and a balance update."></a>

**[Гадалка · Telegram Mini App](https://t.me/astro_byrbot)** · [Try the web version](https://byrja.github.io/planchik-app/) · [Case study](https://github.com/Byrja/Byrja/blob/main/gadalka.md)

Two taps to a free reading. A deeper AI interpretation is a separate choice, with the price visible before you ask.

<a href="https://github.com/Byrja/Byrja/blob/main/gadalka.md"><img src="gadalka.png" width="415" alt="Gadalka: first visit and the Queen of Pentacles reading"></a>

**[Мамочка · AI for Telegram groups](https://t.me/mamoolyaBot)** · [How memory works](https://github.com/Byrja/Byrja/blob/main/mamoolya.md)

One message can tell you something about two people. Mamoolya tracks who said what, so the model can distinguish a personal statement from a secondhand claim.

<a href="https://github.com/Byrja/Byrja/blob/main/mamoolya.md"><img src="mamoolya.png" width="415" alt="Fictional example: I play bass is a self-report, Jo plays drums is secondhand, and a shared band is only a guess."></a>

**[Карта дня · Try it in your browser](https://byrja.github.io/days-card/)** · [Source](https://github.com/Byrja/days-card)

Pick a theme and tap the card to reveal a daily message.

<a href="https://byrja.github.io/days-card/"><img src="cards.png" width="415" alt="Daily card on mobile, before and after the reveal"></a>

- **[Clarity CBT](https://github.com/Byrja/dnevnik)** — a guided reflection bot. The engineering challenge: keeping cancel and restart commands available throughout a conversation.

`Python` · `TypeScript` · `Playwright` · `Telegram` · `Linux`
