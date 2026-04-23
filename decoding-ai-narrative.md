# Decoding AI
## A 3-Part Interactive Challenge Series on How LLMs Predict the Next Word

**Audience:** Grade 7–8
**Mascot:** BIT — a small, playful robot. Curious, a little cheeky. Speaks in short punchy lines.
**Entry point:** AI finishing a sentence in a way that surprises the kid

---

## THE BRIEF

**BIT says:**
> "You've used autocomplete. On your phone. In Google. In ChatGPT.
> You type half a sentence — it finishes it.
> Sometimes perfectly. Sometimes surprisingly off.
> Ever wondered how?
> It's not magic. It's not intelligence. It's math.
> Three steps. Let's take them apart."

**Visual:** Three phone screens — each mid-sentence, autocomplete suggestion appearing. One correct, one slightly off, one confidently unexpected.

---

## CHALLENGE 1 — The Number Behind the Word
*Words mean nothing to a machine. Numbers mean everything.*

**BIT says:**
> "Before I can predict anything, I have to do something strange.
> I have to forget what words mean — and turn them into numbers.
> Here's how."

---

### EXAMPLE 1 — The Number Line

Pick one quality: **Heat**. Scale from 0 (ice cold) to 100 (scorching).

| Word | Heat Score |
|---|---|
| Blizzard | 5 |
| Cold | 20 |
| Warm | 65 |
| Hot | 85 |
| Volcano | 98 |

Distance between "Cold" and "Warm" = 65 − 20 = **45**
Distance between "Cold" and "Volcano" = 98 − 20 = **78**

Smaller gap = more similar meaning on this quality.

**BIT says:**
> "I didn't read those words. I just looked at how far apart the numbers were.
> That gap is how similar two words are — at least on this one quality."

---

### PRACTICE 1

Place these three words on the same Heat scale (0–100):
**Lukewarm · Arctic · Tropical**

Then answer: which two words are closest in meaning on this scale?

*Expected answers:* Lukewarm ≈ 45, Arctic ≈ 5, Tropical ≈ 80
*Closest pair: Lukewarm and Tropical (gap = 35). Arctic is furthest from both.*

**BIT says:**
> "Good. One quality, one number line. But words have more than one quality.
> Let's add a second."

---

### EXAMPLE 2 — The 2D Grid

Two axes: **Heat** (x-axis, 0–100) and **Danger** (y-axis, 0–100).
Each word gets two numbers — a coordinate.

| Word | Heat | Danger | Position |
|---|---|---|---|
| Kitten | 45 | 10 | (45, 10) |
| Lion | 50 | 90 | (50, 90) |
| Bonfire | 85 | 60 | (85, 60) |
| Candle | 75 | 15 | (75, 15) |

Kitten vs Lion: similar heat, very different danger → gap on danger axis = 80
Candle vs Bonfire: both hot, very different danger → gap on danger axis = 45
Candle vs Kitten: similar danger, different heat → these two are actually closest

**BIT says:**
> "Two qualities, two numbers. Real LLMs use 768 qualities — 768 numbers per word.
> But the math is identical. A word is just a point in space.
> The closer two points, the more alike the words."

---

### PRACTICE 2

Place these three words on the same Heat vs Danger grid:
**Campfire · Puppy · Shark**

Then answer:
1. Which two words are closest to each other on the grid?
2. Which word is furthest from the other two?

*Expected answers:* Campfire ≈ (85, 50), Puppy ≈ (45, 5), Shark ≈ (50, 85)
*Closest pair: Puppy and Shark (similar heat, opposite danger — still closer than Campfire to either). Furthest: Campfire on the heat axis.*

**BIT says:**
> "You just did what I do before reading a single sentence.
> Every word — a number. Every number — a position.
> That's step one."

**Bridge to Challenge 2:**
> "Words are now numbers sitting in space.
> But how do I decide which word comes next?
> I count."

---

## CHALLENGE 2 — The Probability Machine
*The AI doesn't know what's right. It only knows what's likely.*

**BIT says:**
> "Here's the uncomfortable truth.
> I have never understood a single word I have ever said.
> I have only ever counted — and divided."

---

### EXAMPLE 1 — Counting Becomes Probability

During training, the AI reads millions of sentences. Here's a tiny slice — 10 sentences, all containing *"The cat sat on the ___"*:

1. The cat sat on the **mat**.
2. The cat sat on the **floor**.
3. The cat sat on the **mat**.
4. The cat sat on the **table**.
5. The cat sat on the **mat**.
6. The cat sat on the **floor**.
7. The cat sat on the **mat**.
8. The cat sat on the **table**.
9. The cat sat on the **mat**.
10. The cat sat on the **floor**.

The AI counts how often each word followed that phrase:

| Next Word | Count | Probability |
|---|---|---|
| mat | 5 | 5 ÷ 10 = **50%** |
| floor | 3 | 3 ÷ 10 = **30%** |
| table | 2 | 2 ÷ 10 = **20%** |
| **Total** | **10** | **100%** |

Model predicts: **mat** — highest probability.

**BIT says:**
> "I picked 'mat' not because I know cats like mats.
> I picked it because 50% of the time in my training, that's what came next.
> Counting. Dividing. That's the whole thing."

---

### PRACTICE 1

Here are 12 sentences from the training data, all containing *"She opened the ___"*:

1. She opened the **door**.
2. She opened the **window**.
3. She opened the **door**.
4. She opened the **letter**.
5. She opened the **door**.
6. She opened the **window**.
7. She opened the **door**.
8. She opened the **window**.
9. She opened the **door**.
10. She opened the **letter**.
11. She opened the **door**.
12. She opened the **window**.

1. Count how many times each word appeared.
2. Calculate the probability of each word.
3. Which word would the AI predict next?

*Expected answers:* door=6 (50%), window=4 (33%), letter=2 (17%) → Prediction: **door**

**BIT says:**
> "Good. But real LLMs don't count sentences.
> They produce scores. Let me show you what changes — and what doesn't."

---

### EXAMPLE 2 — Scores Become Probabilities (Softmax)

| Word | Score | Probability |
|---|---|---|
| mat | 6 | 6 ÷ 9 = **67%** |
| floor | 2 | 2 ÷ 9 = **22%** |
| table | 1 | 1 ÷ 9 = **11%** |
| **Total** | **9** | **100%** |

Same operation: divide each score by the total. Always hits 100%. That's softmax.

**BIT says:**
> "The scores changed. The operation didn't.
> Divide each number by the total. Get a percentage. Pick the highest.
> That's softmax — and now you've done it."

---

### PRACTICE 2

The model is predicting the next word in *"He kicked the ___"*
Scores: ball = 8, door = 3, bucket = 1

1. What is the total score?
2. Calculate the probability of each word.
3. Which word does the AI predict?

*Expected answers:* Total = 12, ball = 67%, door = 25%, bucket = 8% → Prediction: **ball**

**BIT says:**
> "The AI picked ball — not because it understands football.
> Because 67% of the math pointed there.
> Probability is not truth. It's just the highest number."

**Bridge to Challenge 3:**
> "But here's what we still haven't solved.
> 'The bank by the river was flooded.'
> 'The bank was closed on Monday.'
> Same word. Completely different meaning.
> How does the AI tell them apart?"

---

## CHALLENGE 3 — Not All Words Count Equally
*Context is everything. But context is just a weighted average.*

**BIT says:**
> "I don't read left to right.
> I look at every word at once — and score each one for relevance.
> You already know this kind of math."

---

### EXAMPLE 1 — Weighted Average from School

| Assessment | Score | Weight | Contribution |
|---|---|---|---|
| Homework | 60 | 0.20 | 60 × 0.20 = **12** |
| Midterm | 70 | 0.30 | 70 × 0.30 = **21** |
| Final | 80 | 0.50 | 80 × 0.50 = **40** |
| **Total** | | **1.00** | **73** |

Weights sum to 1. The final counts more — it gets a higher weight.

**BIT says:**
> "The final exam mattered more than homework — so it got a bigger weight.
> Attention works identically. Some words matter more.
> They get a bigger weight."

---

### PRACTICE 1

Calculate this student's final grade:
- Quiz: 50 marks · weight 0.10
- Project: 75 marks · weight 0.30
- Final exam: 85 marks · weight 0.60

1. Calculate each contribution.
2. What is the final grade?
3. Do the weights sum to 1?

*Expected answers:* Quiz = 5, Project = 22.5, Final = 51 → Total = **78.5**. Weights: 1.0 ✓

**BIT says:**
> "Good. Now let's apply the exact same operation to words in a sentence."

---

### EXAMPLE 2 — Attention on a Sentence ("river" version)

Sentence: *"The bank by the river was ___"*

The AI scores each word for how relevant it is to predicting the blank:

| Word | Weight | Word Number | Contribution |
|---|---|---|---|
| The | 0.05 | 10 | 0.5 |
| bank | 0.30 | 80 | 24.0 |
| by | 0.05 | 20 | 1.0 |
| the | 0.05 | 10 | 0.5 |
| river | 0.50 | 90 | 45.0 |
| was | 0.05 | 30 | 1.5 |
| **Total** | **1.00** | | **72.5** |

Word candidates and their numbers: flooded = 75, closed = 40, busy = 35

72.5 is closest to **flooded (75)** → prediction: **flooded** ✓

**BIT says:**
> "River got the biggest weight — 0.50. It pulled the average toward 'flooded'.
> Same operation as your grade. Different weights, different answer."

---

### EXAMPLE 3 — Attention on a Sentence ("market" version)

Now swap one word: *"The bank by the market was ___"*

"Market" suggests a commercial area — the AI gives it a high weight, and bank now leans toward "financial institution" rather than "riverbank". The word numbers shift:

| Word | Weight | Word Number | Contribution |
|---|---|---|---|
| The | 0.05 | 10 | 0.5 |
| bank | 0.40 | 80 | 32.0 |
| by | 0.05 | 20 | 1.0 |
| the | 0.05 | 10 | 0.5 |
| market | 0.40 | 30 | 12.0 |
| was | 0.05 | 30 | 1.5 |
| **Total** | **1.00** | | **47.5** |

Word candidates and their numbers: flooded = 75, closed = 45, busy = 50

47.5 is closest to **closed (45)** → prediction: **closed** ✓

**BIT says:**
> "One word changed. The weights shifted. The answer flipped.
> That's how context works — not magic, just which numbers get the bigger multiplier."

---

### PRACTICE 2

Sentence: *"The sky turned dark and the wind began to ___"*

Attention weights:
The = 0.05 · sky = 0.25 · turned = 0.05 · dark = 0.30 · and = 0.05 · the = 0.05 · wind = 0.20 · began = 0.05

Word numbers:
sky = 70 · dark = 85 · wind = 75 · began = 40 · (all others = 10)

1. Do the weights sum to 1?
2. Calculate the weighted average.
3. Which does the AI predict next: **howl (78) · shine (30) · stop (45)**?

*Expected:* Weights sum to 1 ✓ · Weighted average = 62 · Closest to howl (78) → prediction: **howl**

**BIT says:**
> "That's attention. Not focus. Not understanding.
> A weighted average — run across every word at once.
> Three steps. You've now done all of them."

---

## THE VERDICT

**BIT says:**
> "Every time you type a word and I finish your sentence —
> here's what happened in that fraction of a second.
>
> Your words became numbers — coordinates in space.
> The numbers became probabilities — each score divided by the total.
> The probabilities were weighted by context — a weighted average across every word.
>
> Multiply. Add. Divide. Repeat — millions of times.
>
> That's not intelligence. That's arithmetic at scale.
> Now you know what's actually happening."

---

## THE MATH THREAD

| Challenge | Operation | Example |
|---|---|---|
| 1 — Embeddings | Distance between coordinates | (45,10) vs (75,15) → gap = 30 |
| 2 — Softmax | Score ÷ total | 6 ÷ 9 = 67% |
| 3 — Attention | Weighted average | 0.50×90 + 0.30×80 + ... = 72.5 |

**The single unifying insight:** Every step divides something by a total to get a proportion. Kids have now seen it three times — in three completely different disguises. The verdict earns that line because they lived it.

---

*Reference: Understanding LLMs from Scratch Using Middle School Math — Rohit Patel*
*Series: Decoding AI · RML Challenge*
