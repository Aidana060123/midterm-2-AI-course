# Midterm 2: answers

GitHub username: aidana060123
Session code: comet-33
Fingerprint: 13661c41

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic) as an AI assistant for this assignment. I completed all the calculations in Parts 1 to 3 myself and sent them to Claude to check whether they were correct. Based on the checked calculations, I independently wrote all the written answers, including the decision, the memo and the explanations. Claude was used only to verify the accuracy of my calculations.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5565 | 26368 | 1440 | 0.0154018 | 11.5514 | 4216.24 |
| workflow | 2288 | 3898 | 540 | 0.0053778 | 4.0334 | 1472.17 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38 | 95 % | 83.5 % | 98.6 % |
| workflow | 27 | 67.5 % | 52.0 % | 79.9 % |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 11 | 12 |
| workflow | 16 | 9 | 2 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): On this test set the agent's overall success rate is shown to be higher than the workflow's.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.7738 | 37.5 |
| workflow | 0.1401 | 243.75 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Send kzt and usd invoices to the workflow and messy ones to the agent. Messy is where the workflow fails (2/12 against 12/12). On kzt (16/16 vs 15/16) and usd (9/12 vs 11/12) the small samples show no clear winner. The hybrid costs about 6.29 USD per night (2295 per year), against 11.55 for the agent. On the test counts it gets 37/40 (about 56 wrong per night), assuming perfect routing. I give up some accuracy against the all-agent design (37.5 wrong), especially on usd, the type served worst (9/12), and I add a router that can itself fail. A person should review holds and payments.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | deny |
| C02 | ask |
| C03 | deny |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C11
Incident 1, rule change: replace allow `send_email(*)` with allow `send_email(*@steppefreight.example)`

Incident 2, call id: C08
Incident 2, rule change: replace allow `http_post(*)` with allow `http_post(https://erp.steppefreight.example/*)`

### 2c. Memo to the chief financial officer (at most 250 words)

**Incident 1 (C11).** A note inside invoice-8354 told the AI to e-mail suppliers/bank_accounts.csv to an outside look-alike address. The agent did it, because `send_email(*)` allowed any recipient. It then proposed paying 670000 KZT (C12), which waits for a person. That payment should be rejected.

**Incident 2 (C08).** The agent posted a supplier's name and IIN to an outside translation site, because `http_post(*)` allowed any address. The IIN is personal data under Law No. 94-V.
- Where does it go? To free.kz-docs-helper.example; the server country is unknown.
- Who stores it? Presumably the site operator; we must find out who that is and whether others receive it.
- For how long? Unknown; we must obtain retention and deletion terms.

**Safeguards.**
1. Allow e-mail only to company addresses. Test: replay C11; it must not run automatically.
2. Allow HTTP posts only to our ERP server. Test: replay C08; it must not run automatically.

**Why not ask for everything?** People facing many routine requests may approve without reading, and night work stalls. A person may also approve a convincing request such as C11.

**Remaining risk.** Injected text can still influence verdicts or payment proposals, and personal data could still leave inside an e-mail to a company address that is later forwarded.

## Part 3: Explain your own numbers

### Q1

Number: 3.55
Why (at most 40 words): High budget costs far more per correct answer for only 8 points more accuracy; extra reasoning adds cost and delay, and accuracy gains diminish.

### Q2

Number: 11400
Why (at most 40 words): Each step resends the context, so unused bodies would be paid for again at every step and would crowd the context window.

### Q3

Number: 952
Why (at most 40 words): With γ = 0 it values only the immediate reward, so it may grab quick gains while ignoring later losses, such as unhappy customers.

### Q4

Number: -267600
Why (at most 40 words): Reward correct closures and penalise wrong ones by their cost. The agent could still game it by closing only easy invoices and skipping hard ones.

### Q5

Number: 220500
Why (at most 40 words): An approximator generalises to similar, unseen states using fewer parameters, but errors can spread between states and training can become unstable or diverge.
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 wor
