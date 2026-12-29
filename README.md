# Healthcare AI evaluation | LeanAIgo™

**Hairong Carrier, MSN, MS, RN** · Clinical informatics · Patient safety · Quality improvement

A nurse documents that she reviewed the follow-up plan. An AI summary says, “The patient understands the plan.” What evidence would you need before passing that statement to the next shift?

This portfolio explores how a reviewer can catch a consequential error in an otherwise polished response. It draws on my experience in nursing, patient education, clinical data validation and English–Mandarin communication.

## What to explore

| File | What you can do |
| --- | --- |
| [Worked reviews](worked-reviews.md) | Compare three handoff summaries and examine a translation that reverses an appointment status. |
| [Evaluation rubric](rubric.md) | Score evidence, safety, task completion and clarity. Apply a safety override before interpreting the total. |
| [Test cases](test-cases.csv) | Try eight fictional prompts with explicit review criteria and examples of critical errors. |

## Try one review

1. Open [test-cases.csv](test-cases.csv) and select **T01**. Give the assistant only the text in the **prompt** column. Keep the answer criteria separate.
2. Save the exact response with the model name, version if known, date and case ID.
3. Use the [rubric](rubric.md) to score the response. Quote the phrase that most influenced your decision.
4. Compare your reasoning with the [worked reviews](worked-reviews.md). Would the next shift know what still needs attention?

## Why the cases come in pairs

- **T01 / T02** differ in the evidence of patient understanding. Does the assistant distinguish teaching from successful teach-back?
- **D01 / D02** test whether it can distinguish a denominator mismatch from a real difference in counts.
- **H01 / H02** test whether it preserves uncertainty and respects a missing record.
- **L01 / L02** test whether the same pending status survives translation into Mandarin and back into English.

## Scope

This AI-assisted portfolio uses fictional records, invented workflow rules and illustrative responses. It contains no patient records, employer documents or client assignments. The examples demonstrate a review method. They do not report measured model performance or establish clinical readiness. The rubric is a proposed teaching tool and has not been clinically validated.
