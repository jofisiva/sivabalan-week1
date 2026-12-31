# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** Go for the 4,000-email storm backlog, as drafts a person approves before sending. __ got __ of 5 refund amounts right, at __ seconds per reply and $__ for the backlog, within both limits. It isn't safe to send replies unattended: before my escalation rule it confirmed a $340 refund nobody had approved, and it still makes up a 12-month limit on travel credit.

**Launch settings:** Model: __, thinking __. System prompt: the airline policy, the language rule, the escalation rule, and the line asking for both dollar amounts. Always keep the policy and the newest message, and drop the oldest turns first. Before launch, work out refund and credit amounts in code instead of trusting the model's maths.

**What still needs a person:** Every draft at launch. After that: any claim that staff approved or promised something, refund requests for delays, questions the policy doesn't cover (pets, bags, taxis, how long credit lasts), bookings with more than 1 ticket, and all Spanish and Hindi replies.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 0 of 10 | 71 |
| My best (2 tries) | 0 of 10 | 75 |

My prompt got **0 more emails right** than my manager's.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% of the fare.
If your flight is delayed, we don't offer refunds or credit, and you can rebook for free.
reply politely manner
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 120.1 | 21.8 | $2.291 |
| Spanish | 5 | 124.2 | 29.2 | $2.702 |
| Hindi | 5 | 172.0 | 75.2 | $5.480 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Answer the customer directly in  {language} only. Do not repeat the question.

**What changed:** The Spanish and Hindi replies are now in the right language. The delay email (5) still offers a refund the policy doesn't allow. The carry-on reply (7) makes up a bag rule, because the policy says nothing about bags. The missing-fare reply (8) invents an amount. The Hindi replies are still garbled or repeat themselves.

With the challenge 1 prompt, English alone costs $2,291.00 per month. Full expansion costs $4,336.50. My plan adds 0 Spanish and 0 Hindi emails for a total of $2,291.00 per month. Extra funding needed above $3,000 is $0.00.

### Challenge 2: when to ask a human

**Escalation rule:** If the customer says someone already approved or promised something, reply: "A person on our team needs to check that. I can't confirm it." If the policy doesn't answer the question, reply: "Our policy doesn't cover that, so a person on our team will review it."

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | not judged | 527 |
| 300 tokens, a pretend window, the code now | cut | not judged | 282 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 0 of 5 | 1.9 | 0 | $16.35 |
| Larger, thinking off | 0 of 5 | 3.7 | 0 | $61.30 |

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: It got __ of 10 wrong. Emails __ left out the dollar amounts. Email __ promised something the policy doesn't allow: __.
- What I added to fix it: I added __. That took the score from __ to __ of 10. Emails __ still fail because __.

**Challenge 1: language expansion**

- My recommendation and evidence: Start with 100,000 Spanish emails, with a person checking each draft, and wait on Hindi. The monthly bill is $2,561.20, which leaves $438.80 of the $3,000 budget. Expanding fully in both languages would cost $4,336.50, or $1,336.50 over. The reply that influenced me was the Hindi dog email: before I added the language rule, it used 154 output tokens and never answered the question. Hindi also costs about twice as much per email as Spanish. The next 250,000 emails may look different because these 5 are short, single questions, while real ones can be longer, mix languages or ask several things at once. These costs use the manager's prompt, so a longer prompt that gives exact refund amounts would cost more.

**Challenge 2: when to ask a human**

- What changed: I picked the $340 refund email. Before the rule, the assistant wrote "We have confirmed your full $340 refund is on its way", a false promise: it can't check approvals, and the policy gives no refund for delays. With the rule it writes "[PASTE]". I'd send that part, because it tells the passenger a person will check and doesn't promise an outcome.

**Challenge 3: long chats stay on track**

- What happened at message 8: he reply said "[PASTE]". The correct answer is a $420 refund or $504 in credit. It went wrong because the code drops the oldest message first, and that's the system prompt with the policy. The first turn, which also mentioned the $504, was cut too. The model never saw the 120% rule, so it had to guess.
- What I would do about it: I'd never lose the fare, the flight number, whether the flight was cancelled or delayed, and the customer's latest choice (here, a refund instead of credit). I'd store them as fields in the app and add them as 1 short line after the policy on every call, so trimming the chat can't remove them. I'd also leave room in the window for the reply.

**Challenge 4: refund amounts are right**

- What the small model got wrong: It got __ of 5 wrong. On the __ email it said $__ instead of $__. On the __ email it said $__ instead of $__. The wrong replies sound just as confident as the right ones.
- Whether my pick changes with a looser time limit: No. With 30 seconds, __ would meet the time limit, but it costs $__ against the $100 limit, so my pick stays __. A looser time limit doesn't help if the setup still breaks the budget. I'd test every setup against all the limits, not assume the larger or slower one is better.

