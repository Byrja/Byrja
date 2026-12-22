# Гадалка · A free reading in two taps

[Open in Telegram](https://t.me/astro_byrbot) · [Try it in a browser](https://byrja.github.io/planchik-app/) · [Explore the frontend](https://github.com/Byrja/planchik-app)

**Where should AI enter the experience?** I wanted someone who never asks for an AI reading to leave with something useful. So the first card includes both a short interpretation and a suggestion for the day.

<img src="gadalka.png" width="620" alt="First visit and the Queen of Pentacles, with a free suggestion above the optional 7 Mana reading">

The Queen of Pentacles, for example, suggests offering help without taking on someone else’s responsibilities. That’s a complete stopping point. The button below offers a more personal interpretation for **7 Mana**, the app’s currency.

## What I ask a coding agent to preserve

I separate the interaction into three decisions. A screenshot of the final card alone can’t tell me whether the first two happened in the right order.

| Action | Expected result |
| --- | --- |
| Choose **Открыть бесплатную карту** | Show the back of the card. Wait for a tap. |
| Tap the card | Reveal the card, its meaning and a practical suggestion. |
| Read the result and stop | Keep the free text available. Leave the AI request behind a separate button with its price. |

A timer that flips the card automatically could produce the same final screenshot. I’d reject that change: the user should decide when to reveal the card. That’s why I check the intermediate screen as well as the result.

## Reproduce the walkthrough

Open the web version in a fresh browser session and follow the first two rows. The card can vary. Scroll to see the price below the free text.

I captured these screens with Playwright in mobile Chromium at 390 × 844, with non-GET requests blocked. This walkthrough covers the public reading flow only. It doesn’t exercise Telegram sign-in, a payment or a live AI response.
