# Пацанский Ход · What happens when you tap Work?

[Open the Telegram bot](https://t.me/kolyan_byrbot) · [Run the offline review demo](https://github.com/Byrja/autonomous-coding-worker)

In this Telegram RPG, a player can leave the Mini App with too little energy for a job and come back ready to work. The server needs to account for the time away, even if the screen still shows the old balance.

<img src="gop.png" width="415" alt="The server checks energy before paying a reward. A player short on energy gets a wait estimate instead.">

## Why the clock belongs on the server

The Python backend calculates recovered energy from elapsed time when the player acts. That keeps the rule in one place and avoids running a timer for every inactive player.

- **Still short:** return the current energy, the cost and an estimated wait. Stop before calculating a payout.
- **Ready:** spend energy, calculate earnings with equipment and other bonuses, then account for active events and daily combos. Return the updated profile and the reward breakdown.

A daily combo can turn one job into two sources of income. If the screen shows only the base payout, a correct balance change can look like a bug.

## How I scope an AI coding task

I define the player-visible rule first: **the reported earnings must explain the change in balance.** For an isolated job with no other balance changes, these are my acceptance cases:

| Starting state | Expected result |
| --- | --- |
| One energy unit short after recovery | Wait estimate, no earnings |
| Exactly enough after recovery | Job succeeds, even if the old screen showed too little |
| Job completes a daily combo | The earnings include the combo reward exactly once |

I separate the agent writing a patch from the reviewer looking for a counterexample. The [Autonomous Coding Worker](https://github.com/Byrja/autonomous-coding-worker) demonstrates that workflow with a different, deliberately small reward bug. It uses real Git worktrees and scripted model responses. The examples above are review criteria, not a live game test report.

[Back to the portfolio](https://github.com/Byrja)
