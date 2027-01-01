# Turning Juno's cash-only users into regular crypto investors

**[View the slide deck →](https://ankitag-25.github.io/juno-investor-activation/deck/)** · **[Try the prototype →](https://juno-investor-activation.vercel.app/)**

*This was a suggested work in progress during my time at Juno. I was a risk analyst moving into product management, and I worked on it with senior colleagues.*

*It never finished, because Juno turned off crypto. There were no launch dates, final metrics or results, and I had limited access to data. So the numbers here are my own estimates, and the metrics and roadmap show how I would plan it.*

---

- **Problem:** Some people keep cash on Juno but have never bought crypto (digital money such as Bitcoin). They're curious, but the app never shows them how to begin.
- **Solution:** "First $10". One small card, a choice of Bitcoin or Ethereum, a $10 first buy, a 3-month plan, then a clear choice: continue, raise, explore or stop.
- **AI:** It was not an option back then, so the solution uses simple, fixed screens. [What I'd do differently with today's AI](#9-what-i-would-do-differently-with-todays-ai) is at the end.
- **Main goal:** Regular investors, not one-time buyers. Target (close assumption): regular investors go from 1 in 100 to 3 in 100.
- **Honest note on money:** This proves the habit. Real revenue comes later, and only if people raise their amounts.

---

## 1. Background

Juno is a US app where people keep cash and buy crypto in one place.

- **Size:** over 75,000 customers as of October 2022.
- **Cash earns a bonus.** From 19 October 2022, cash earns 5% on the first $10,000 and 3% above that, up to $250,000.
- **Crypto buys now have a fee.** From 15 October 2022, Juno charges a trading fee, which is a small cut of each buy or sell.
- **How Juno earns:** from trading fees and from "interchange", the small fee a shop pays when a customer uses a card.

---

## 2. The user

**Someone who keeps cash on Juno, has never bought crypto, and is curious but unsure.** I call them "cash-only users" in this case.

**Not for:**
- People who already buy crypto. They don't need a first step.
- People who say they aren't interested. We ask once and respect the answer.

**How many are there?** We assume **20% of customers, about 15,000 people (close assumption)**.

---

## 3. What the app shows today

The home screen shows balances and promotes other things, like the Juno Store and a metal card.
The coin list shows prices and Buy buttons, but doesn't explain what each coin is or how much to start with.
**There is currently no nudge that motivates a cash-only user to invest.**

---

## 4. The problem

People don't invest for two reasons:

1. **They don't know how to start.** The app lets them buy but doesn't guide them.
2. **Their cash is already doing well.** It earns 5% with far less risk.

**We're solving only reason 1.** We leave the 5% alone. Keeping cash is a sensible choice, and this case doesn't argue against it.

That's also why the first buy is so small: $10 moved out of cash gives up about 50 cents of bonus a year ($10 × 5%).

### Root causes, in order

1. **No clear first step.** The home screen doesn't say where to begin.
2. **The coin list assumes you already know crypto.** It gives prices, not explanations.
3. **No suggested small amount.** A beginner has to guess what's reasonable.
4. **Risk isn't explained at the moment of buying.** That's when it matters most.
5. **Nothing brings people back after one buy.** Juno can turn part of a paycheck into crypto automatically, but that only helps people who send their salary to Juno.

### Proof that this is real

A Quinnipiac poll asked US adults in March 2022 why they don't own crypto. Three of the reasons they gave:

| Reason | Share of people who don't own crypto |
|---|---|
| Not interested | 46% |
| Don't understand it enough | 43% |
| Don't know how to invest in it | 22% |

---

## 5. The solution: "First $10"

### Step 1. One small card

Cash-only users see one card on the home screen: **"Curious about crypto? Start with $10."** It has two buttons, **Show me how** and **Not for me**.

"Not for me" removes the card. It also tells us something useful: how many people are truly curious.

### Step 2. Pick one: Bitcoin or Ethereum

Each coin gets two lines of plain explanation, plus a clear note that the price can fall. Neither is marked as recommended, and the order is shuffled between users.

**Why only two?** It's enough choice that Juno isn't telling people what to buy, and few enough that nobody freezes.

- **Why not Bitcoin only?** It looks like advice.
- **Why not USDC (a coin built to stay at $1)?** It isn't meant to grow, so people would give up their 5% for nothing.

### Step 3. $10, already filled in

The user can change the amount. Before they buy, the screen shows:

- **The fee:** $0.10 (1% of $10)
- **What they get:** $9.90 of the coin they picked
- **What they give up:** about 50 cents of bonus a year
- **The risk:** "You could lose some or all of this $10. Crypto is not FDIC insured."

*FDIC insurance is the US government protection that covers bank deposits if a bank fails.*

### Step 4. The 3-month plan

Right after the first buy, the app asks: **"Want to do $10 every month?"**

- It's **off unless they say yes.**
- The first buy counts as buy 1. Auto-buy (a buy that happens by itself each month) makes buys 2 and 3.
- They get a message before each buy, and can pause or stop anytime.
- **If they say no,** they get one reminder a month for the next two months. Nothing more.

### Step 5. The plan ends, and the app asks once

After the 3rd buy there are four equal buttons:

| Button | What it does |
|---|---|
| **Continue** | Keeps going at $10 a month |
| **Raise** | The user chooses a new amount |
| **Explore** | Try the other coin, or read a short lesson. No risky new coins |
| **Stop** | Ends the plan |

The screen shows what they put in and what it's worth now, **even if it's down**. It never says prices are rising.

**Why does the plan end by itself?** If it ran forever, people who forgot about it would look like "regular investors". Ending it means staying is a real choice.

### How this differs from the Nifty 50 index fund approach

In India, a beginner can start with an index fund, a single product that spreads money across many companies. A Nifty 50 fund spreads it across 50.

Crypto has no equally safe starter. Bitcoin is a single coin. So we don't call the first buy "safe". **We make it small and clear instead.**

---

## 6. Success metrics

**Main metric: the % of cash-only users who become regular investors.**

"Regular" means at least one buy in each of three 30-day periods, counted from the person's own first buy.

| Out of 100 cash-only users | Today (close assumption) | Target (close assumption) |
|---|---|---|
| Make a first buy (within 30 days of launch) | 3 | 6 |
| Become regular investors | 1 | 3 |
| First buyers who keep going | 1 in 3 | 1 in 2 |

**Why the last row matters:** if only first buys doubled, people would still quit as often as before. The habit is the goal, so that row has to improve too.

### How we compare

The feature goes live for all 15,000 cash-only users (close assumption). We measure the "today" numbers in month 1, before launch, and compare them with the numbers after launch.

| If targets are met (close assumption) | Today (close assumption) | After launch (close assumption) |
|---|---|---|
| First buyers | 450 | 900 |
| Regular investors | 150 | 450 |

**The weak spot:** crypto prices swing a lot, so a price jump could look like our success. With no group left out to compare against, we have to read the results next to what prices did over the same dates.

### Also track

- Taps on "Show me how" vs "Not for me"
- Share who say yes to auto-buy
- Share who choose to continue after month 3
- Share who raise their amount
- Where people drop off

### Warning signs

- Auto-buy cancellations
- People selling within 30 days
- Complaints like "I didn't mean to turn this on"
- Cash leaving Juno
- Any legal or regulator complaint (**must stay at zero**)

---

## 7. Six-month roadmap

| Month | Focus | What happens |
|---|---|---|
| **1** | Learn | Count real cash-only users, find where they stop, interview 10–15 of them, legal check on wording |
| **2** | Build | Card, coin choice, $10 buy, 3-month plan. **Live for all users** at the end of the month |
| **3** | First buys | 30-day window for first buys. Fix the biggest drop-off point |
| **4** | Habit | Auto-buys 2 begin. Monthly reminders for people who said no |
| **5** | The choice | First users reach buy 3 and see Continue / Raise / Explore / Stop |
| **6** | Decide | Last users finish their 90 days. Compare with the numbers from before launch, then **decide**: grow it, change it, or stop |

---

## 8. Historical note

On 3 January 2023, Juno turned off crypto buying and asked users to move their crypto out. This project was still in progress at that point. It never finished, so there are no launch dates or results to share.

---

## 9. What I would do differently with today's AI

**The first step would stay the same.** One card, two coins and $10 still fix the main problem, and they don't need AI. What AI changes is how well we can help each person around that step.

These are ideas. None of them has been built or tested.

| Idea | What it would do | What it must never do |
|---|---|---|
| **1. Plain-word helper** | Sits on the coin and buy screens. Answers "What is Bitcoin?" or "Why is there a fee?" in simple words | Answer "Should I buy?". It says it can't advise, and shows the risk note |
| **2. Search that understands beginners** | Someone types "how do I start?" and lands on the First $10 steps, not a list of coin codes | Rank coins or call one "best" |
| **3. Lessons that fit the person** | Picks which short lesson to show next, based on where they paused. Stuck on the fee? Show the fee lesson | Use lessons to push someone to buy |
| **4. Better-timed reminders** | Learns when a reminder helps and when to stay quiet | Send more than the one-a-month limit, or use price jumps as a hook |
| **5. A call or chat for people who are stuck** | Offers an AI conversation, only if the user asks for it. Passes anything unusual to a person | Sell, or hide that it's AI |
| **6. Faster learning for the team** | Groups interview notes and support messages into themes, so we find the biggest drop-off sooner | Replace talking to real users |

### What I'd build first

1. **Start with idea 6.** It's used only by the team, so a mistake never reaches a customer.
2. **Then the plain-word helper (idea 1).** It answers questions at the moment someone is deciding. The legal team approves its topics, and we test that it refuses advice questions every time before launch.
3. **Ideas 2 to 5 only after** the basic flow is shown to build the habit.

### How I'd know the AI is worth it

- More people who open the helper finish their first buy **and** are still buying in month 3
- Fewer people drop off on the coin and buy screens
- **Zero** cases of the AI giving buying advice. One case means we switch it off and fix it

### What AI still wouldn't fix

- Crypto prices can fall, and people can lose money
- Some people simply aren't interested
- Cash earning 5% is still a good reason to do nothing
