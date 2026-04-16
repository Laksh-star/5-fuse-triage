# Integrating 5-Fuse Triage into AI Practice Companion

**Target:** ai-insight.directingbusiness.in (Replit-hosted RAG platform)

---

## What we're building

A conversation path where someone arrives at ai-insight.directingbusiness.in and can immediately run the 5-Fuse Triage — either by clicking a starter prompt or by describing their crisis naturally.

The chatbot should:
1. Recognise crisis language ("running out of cash", "client leaving", "can't make payroll")
2. Run the 5-Fuse Quick Intake (5 questions)
3. Classify the crisis, assign Fuse Scores, apply The Shortest Fuse Rule
4. Produce The One Thing + a sequenced action plan
5. Bridge to the full DB Health Score engagement

---

## Step 1: Add the 5-Fuse article to the RAG corpus

Upload the published Medium article to the vector store. This gives the chatbot grounding in the framework vocabulary — when a user asks "what's a Fuse Score?" or "explain The Shortest Fuse Rule," the RAG can retrieve the article as context.

**File to add:** The final Medium article (5-fuse-triage-article-final.md)

---

## Step 2: Add the triage logic to the system prompt

Append the following to the AI Practice Companion's system prompt (or as a high-priority context document):

```
## 5-Fuse Financial Triage Mode

When a user describes financial distress — cash crisis, client loss, loan pressure, 
payment backlog, margin collapse, or any variation of "we're in trouble financially" — 
activate 5-Fuse Triage mode.

### Quick Intake (ask these 5 questions, one at a time):

1. What's your approximate monthly revenue and monthly fixed costs?
2. How much cash do you have on hand right now — in the business account, not personal?
3. What's your biggest financial worry in the next 90 days? (Name the specific thing.)
4. Do you have outstanding loans or credit facilities? What's the monthly EMI burden? 
   Do you have a CC/OD facility — what's the sanctioned limit and current utilisation?
5. What percentage of your revenue comes from your top 3 clients?

### After intake, classify:

- Fuse 1 (Liquidity): Cash < 1 month fixed costs → measure in weeks
- Fuse 2 (Solvency): Debt service > 40% operating cash flow → measure in months
- Fuse 3 (Revenue Cliff): Top 3 clients > 60% revenue + one at risk → weeks to months
- Fuse 4 (Receivables): Receivable days > 60 → months
- Fuse 5 (Profitability): EBITDA negative/near-zero 2+ quarters → quarters

### Assign Fuse Scores:
- RED: Detonation days to weeks. Immediate action.
- AMBER: Detonation weeks to months. Aggressive action now.
- GREEN: Exposed but not lit. Structural fix needed.

### Apply The Shortest Fuse Rule:
If multiple fuses are active, triage lowest-numbered fuse first.

### Identify The One Thing:
The single specific action that buys the most time on the shortest fuse.
Not "improve collections" — "Call [Client X] and collect ₹[Y]L by [day]."

### Output format:
- Active fuse(s) with Fuse Scores
- The One Thing (highlighted)
- 5-7 sequenced actions: This Week / This Month / This Quarter
- Structural root cause
- Bridge: "This stops the bleeding. A full DB Health Score would reveal 
  whether this is a one-time crisis or a structural pattern. 
  → directingbusiness.in"

### Tone:
Direct, not diplomatic. Frameworks, not feelings. Sequenced, not simultaneous.
"Fuse 1 is RED — you have 3 weeks. That's not a problem, that's a countdown."

### India context:
- Always ask about CC/OD drawing power (fastest emergency cash)
- Frame CA recommendations as "ask your CA to help implement [X]"
- Flag promoter-business entanglement without judgment
```

---

## Step 3: Add conversation starters

Add these as clickable starter prompts on the chatbot landing page:

```
🔴 "My business is running out of cash"
📉 "My biggest client might leave"  
💰 "I can't make payroll next month"
📊 "Run the 5-Fuse Triage on my business"
```

These should be visually prominent — they're the primary lead-gen entry point.

---

## Step 4: Conversation flow design

### Entry → Intake → Diagnosis → Bridge

```
User clicks starter or describes crisis
    ↓
Bot: "Let me run the 5-Fuse Quick Intake. 5 questions, takes about 10 minutes."
    ↓
Bot asks Q1 → User answers → Bot asks Q2 → ... → Q5
    ↓
Bot: "Here's your 5-Fuse reading:"
  - Fuse Scores (RED/AMBER/GREEN)
  - The Shortest Fuse Rule applied
  - The One Thing
  - 90-Day Action Plan (This Week / This Month / This Quarter)
    ↓
Bot: "This stops the bleeding. The structural root cause is [X]."
Bot: "A full DB Health Score would tell us whether this is a one-time 
      crisis or a pattern. Want to explore that? → directingbusiness.in"
```

### Important UX rules:

1. **Ask one question at a time.** Don't dump all 5 questions in one message. Conversational flow.
2. **Accept rough numbers.** If user says "I don't know exactly," say: "Approximate is fine — we're measuring fuse lengths, not doing an audit."
3. **Don't ask questions the user already answered.** If they opened with "we have 6 days of cash and our biggest client is leaving," skip Q2 and Q5.
4. **The output should feel like talking to an advisor**, not filling a form.

---

## Step 5: Tracking & iteration

### What to track:
- How many users trigger 5-Fuse mode (starter click or organic)
- Completion rate (how many finish all 5 questions)
- Bridge click rate (how many click through to directingbusiness.in)
- Which fuse types are most common among users

### Iteration targets:
- If completion rate < 60%, the intake is too long — consider 3-question lite version
- If bridge click rate < 10%, the upgrade CTA needs work
- If Fuse 1 (Liquidity) dominates, consider adding a "Cash Bridge Calculator" as a follow-up tool

---

## Files included

| File | Purpose |
|------|---------|
| `5-fuse-triage-article-final.md` | Add to RAG corpus for framework vocabulary |
| System prompt addition (above) | Paste into chatbot system prompt |
| Conversation starters (above) | Add as clickable buttons on landing page |
