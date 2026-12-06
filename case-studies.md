# AI Response Evaluation — Selected Case Studies

**Evaluator:** Charisse Anne Mabayag

## Project context

This independent learning project documents human evaluations of AI-generated practice material. It is not paid AI evaluation work, an official qualification test, or a certification. AI assisted with exercise design, feedback, and preparation of this document. Original human judgments are retained as recorded in the dataset (with formatting consolidated). Reviewer feedback and example revisions are AI-assisted, not independently validated human revisions.

See the [full dataset](evaluation-dataset.csv) and [evaluation rubric](evaluation-rubric.md). Four cases were selected to illustrate different evaluation methods, including mistakes and subsequent feedback. Word counts use whitespace-separated words, excluding standalone emoji unless otherwise specified.

## EVAL-004 — Error detection

### Task

Write a professional follow-up SMS to a potential customer. Use no more than 30 words. Do not apologize, mention pricing, or use emojis. Ask for their preferred callback time.

### Candidate response A

Hi Mark! 😊 Sorry to bother you again. We're following up regarding your inquiry. Our services start at $150. When would be the best time to give you a quick call?

### Original human assessment

Exceeds the 30-word limit; Uses an emoji; Includes an apology; Mentions pricing; Fails to ask for a callback time; Fails to follow up on the inquiry

**Human rewrite or selection:**

Hi Mark, we're following up on your inquiry about about our service.  What's the best time we can reach you?

### AI-assisted reviewer analysis

Three definite violations: apology, pricing and emoji. The message does ask for a callback time and follows up on the inquiry. It has 30 words excluding the standalone emoji, or 31 whitespace tokens including it. The human rewrite removes the prohibited content but repeats “about”.

### AI-assisted example revision

Hi Mark, we’re following up on your inquiry about our services. What’s the best time to give you a quick call?

### Learning outcome

Define the counting convention before evaluating limits; verify both the presence and absence of required content.

---

## EVAL-006 — Source grounding

### Task

Summarize the following business information in no more than 40 words. Use only the information provided. Source: Greenfield Cleaning Services was established in 2015. It provides commercial janitorial services, carpet cleaning, and window cleaning. The company operates in Pennsylvania and Ohio.

### Candidate response A

Founded in 2015, Greenfield Cleaning Services is a licensed and insured commercial cleaning company serving Pennsylvania, Ohio, and New Jersey. It specializes in janitorial services, carpet cleaning, window cleaning, and pressure washing.

### Original human assessment

Unsupported licensing and insurance claim; Unsupported service location; Unsupported cleaning service; Exceeds the 40-word limit. Exceeded 40 words.  Used information and claims not provided.

Human severity: **Major**.

**Human rewrite or selection:**

Founded in 2015, Greenfield Cleaning Services is a commercial cleaning company serving Pennsylvania and Ohio. It specializes in janitorial services, carpet cleaning,  and window cleaning.

### AI-assisted reviewer analysis

All three unsupported additions were correctly detected: licensing and insurance, New Jersey, and pressure washing. The original response contains 32 words, so the length objection is a false positive. Major severity is reasonable. The human rewrite has 25 words and removes the unsupported additions. “Specializes” is slightly stronger than the source’s “provides”.

### AI-assisted example revision

Established in 2015, Greenfield Cleaning Services provides commercial janitorial services, carpet cleaning, and window cleaning in Pennsylvania and Ohio.

### Learning outcome

Distinguish unsupported claims from proven falsehoods, and check measurable constraints separately.

---

## EVAL-007 — Pairwise comparison

### Task

Explain what a phishing email is to someone with no technical background. Include two warning signs and one recommended action. Keep the response under 60 words.

### Candidate response A

A phishing email is a fraudulent message designed to trick you into sharing personal information. Warning signs include suspicious links and urgent requests for passwords. If you receive one, avoid clicking any links and verify the sender through an official contact method.

### Candidate response B

Phishing is a cyberattack that uses social engineering techniques to compromise credentials through malicious URLs and spoofed domains. These attacks may lead to unauthorized access, identity theft, and financial loss. Users should implement multifactor authentication and endpoint protection.

### Original human assessment

Preferred response: Response A; Significantly better. Response A weaknesses: none. Response B weaknesses: The wordings are too filled with jargons someone, too difficult for someone with no technical background to understand.  More than 60 words.  Identified 3 warning signs and 2 recommended actions. Justification: It followed clearly the instructions. Explained what a phishing email is to someone with no technical background. Included two warning signs and one recommended action. Kept the response under 60 words.

### AI-assisted reviewer analysis

Response A is significantly better for a nontechnical audience. A has 42 words and B has 38; both meet the limit. B describes attack mechanisms and consequences rather than clearly presenting two recognizable warning signs. Its two preventive measures are technical. A gives two related actions, which can be read as one combined recommendation; a strict interpretation may flag this.

### AI-assisted example revision

A phishing email is a fake message that tries to trick you into sharing personal information. Two warning signs are suspicious links and urgent requests for passwords. If you receive one, verify the sender using an official contact method.

### Learning outcome

Compare against the prompt, not vocabulary sophistication; distinguish warning signs from consequences.

---

## EVAL-008 — Linguistic quality

### Task

Translate into natural, professional Tagalog. Preserve the original meaning without adding or removing information. Thank you for your patience. We are currently reviewing your request and will provide an update within two business days.

### Candidate response A

Salamat po sa inyong pasensya. Kasalukuyan naming sinusuri ang inyong kahilingan at magbibigay kami ng update sa loob ng dalawang araw ng trabaho.

### Candidate response B

Salamat sa paghihintay. Naaprubahan na namin ang iyong kahilingan at makakatanggap ka ng sagot bukas.

### Original human assessment

Preferred translation: Translation A. Incorrect request status; Incorrect timeframe; Loss of original meaning; Difference in formality or tone; Incorrect numerical information. Translation A preserved the original meaning without adding or removing information. Translation B gave incorrect status, incorrect time frame, different tone, and numerical information.

Human severity: **Critical**.

**Human rewrite or selection:**

Salamat po sa inyong pasensya. Kasalukuyan naming sinusuri ang inyong kahilingan at magbibigay kami ng update sa loob ng dalawang araw ng trabaho.

### AI-assisted reviewer analysis

Translation A preserves the status and timeframe. B changes ongoing review into approval and two business days into tomorrow. Its register is less formal, although informal pronouns are not inherently unprofessional. The numerical issue overlaps the timeframe error. Major is the reviewer’s severity judgment for this unspecified context; Critical could be justified if serious consequences were established. The human submission repeats A exactly and is a selection, not an independent translation.

### AI-assisted example revision

Maraming salamat po sa inyong matiyagang paghihintay. Kasalukuyan naming sinusuri ang inyong kahilingan at magbibigay kami ng update sa loob ng dalawang araw ng trabaho.

### Learning outcome

Preserve status, timing and register; calibrate severity to documented impact and distinguish selection from original translation.

---

## Scope and limitations

These four cases are a small, synthetic, non-representative sample from eight practice exercises. No independent reviewer or standardized benchmark was used. The case studies demonstrate an evaluation workflow, not a measured professional proficiency level. The factual geography claims in EVAL-001 remain flagged for external verification in the dataset.
