# Мамочка · Who said what?

[Open Mamoolya in Telegram](https://t.me/mamoolyaBot) · [Back to the portfolio](https://github.com/Byrja)

**A group chat has many speakers. A memory system needs to distinguish the person speaking from the person they’re talking about.**

Imagine Sam writes: “I play bass. Jo plays drums.” A week later, someone asks whether Sam and Jo play together.

<img src="mamoolya.png" width="415" alt="Fictional example: Sam describes their own instrument and reports Jo’s. Playing together is only a guess.">

**The answer I’d want:** “Sam said they play bass and that Jo plays drums. I don’t know if they’re in the same band.”

That last sentence is the design decision. Two instruments make a plausible story, but nobody said there was a band.

## How memory reaches a reply

1. **Identify the subject.** The author, a mentioned participant and the person being replied to can all be different people.
2. **Keep the source with the claim.** Memory distinguishes what someone said about themselves, what another participant reported and what the model inferred.
3. **Choose context for this turn.** The application retrieves a limited set of memories for relevant participants in the current chat. Each item carries a source label into the model’s context.
4. **Let people inspect memory.** `/remember` lets a participant supply a detail explicitly. `/facts` makes stored details visible for review.

## How I evaluate the feature

I use small changes to the same conversation to define what a good answer looks like. The application controls which memories reach the model; the model still has to word the answer carefully.

| Change one detail | Expected behavior |
| --- | --- |
| Jo says “I play drums.” | Jo is now a firsthand source. |
| Sam says “I’m buying a bass tomorrow.” | A plan to buy an instrument doesn’t establish that Sam plays it. |
| The question comes from a different group. | Don’t use the original group’s memories. |

These are acceptance examples, not a transcript or a live benchmark. All dialogue is fictional. Production code and chat data stay private.
