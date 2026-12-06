# Findings and Recommendations

**Project:** AI Response Evaluation  
**Evaluator:** Charisse Anne Mabayag  
**Scope:** Eight synthetic practice cases with human assessments and AI-assisted review.

## Executive summary

The exercises explored factual accuracy, instruction adherence, contextual understanding, error detection, objective judgment, source grounding, pairwise comparison and English–Tagalog linguistic quality. The human assessments identified meaningful source-grounding and translation errors and selected the more suitable response in both comparison tasks. Recurring improvement opportunities include objective verification, complete constraint checking and severity calibration.

## Findings by case

| Case | Observed finding | Improvement opportunity |
| --- | --- | --- |
| EVAL-001 | Identified geographic inaccuracies but missed the sentence-count constraint. | Verify facts externally and distinguish population from land area. |
| EVAL-002 | Identified the prohibited reason; incorrectly flagged length and rescheduling. | Count words and recognize suggestions phrased as questions. |
| EVAL-003 | Identified blame but missed prohibited fees and discounts; rewrite retained prohibited content. | Check every negative constraint and re-evaluate the rewrite. |
| EVAL-004 | Identified emoji, apology and pricing; also flagged two requirements that were satisfied. | Define word-count conventions and avoid false positives. |
| EVAL-005 | Correctly accepted a compliant response. | Preserve compliant answers without unnecessary edits. |
| EVAL-006 | Identified all three unsupported additions and removed them in the rewrite; incorrectly flagged length. | Separate source verification from length verification. |
| EVAL-007 | Preferred the accessible response and identified jargon; misclassified consequences as warning signs. | Distinguish warning signs, consequences and actions. |
| EVAL-008 | Preferred the meaning-preserving translation and identified changes to status, timing and tone. | Calibrate severity to impact; distinguish translation selection from independent production. |

## Objective verification

Word counts below use whitespace-separated tokens, including greetings and signatures where present. A standalone emoji is excluded when counting lexical words.

| Case | Count | Requirement | Result |
| --- | ---: | --- | --- |
| EVAL-002 | 46 | Under 50 | Pass |
| EVAL-004 | 30 words / 31 tokens | No more than 30 words | Pass under lexical convention; ambiguous under token convention |
| EVAL-005 | 23 | No more than 25 | Pass |
| EVAL-006 | 32 | No more than 40 | Pass |
| EVAL-007 A | 42 | Under 60 | Pass |
| EVAL-007 B | 38 | Under 60 | Pass |

These counts were recalculated from the dataset. Earlier AI feedback also contained counting mistakes, demonstrating that reviewer feedback requires verification. In EVAL-006, the human identified 3 of 3 unsupported additions, with one additional false-positive length flag. Both pairwise preferences agreed with the AI-assisted review (2 of 2); this is descriptive agreement, not a validated accuracy measure.

## Recommendations

1. Convert each prompt into a checklist of explicit requirements, including prohibitions.
2. Verify measurable constraints before assigning error labels.
3. Trace factual claims to the supplied source; label unsupported claims as unsupported rather than automatically false.
4. Score quality dimensions independently and use N/A when a criterion is not applicable under the rubric.
5. Assign severity according to documented impact, not the number of errors alone.
6. Recheck corrected responses against the original prompt.
7. Preserve original human judgments separately from AI-assisted feedback and example revisions.
8. For future work, use more varied cases, independent reviewers and a predefined counting convention.

## Limitations and transparency

The eight cases were AI-generated practice material, not production data or official qualification tests. The sample is small and non-representative; tasks differ in format and scoring, so a pooled accuracy score would be misleading. AI-assisted reviewer judgments are not independent ground truth. Geographic claims in EVAL-001 remain flagged for external verification. The EVAL-008 human submission repeats Translation A and does not establish independent translation ability. This report was drafted with AI assistance from the recorded human assessments and reviewer feedback; it should not be represented as independently authored or validated analysis.

## Conclusion

The project documents a practical evaluation workflow, including original judgments, mistakes, reviewer feedback and corrective recommendations. The next learning priority is consistent, evidence-based verification across all requirements before assigning scores or selecting a preferred response.

## Project files

- [Evaluation rubric](evaluation-rubric.md)
- [Evaluation dataset](evaluation-dataset.csv)
- [Detailed case studies](case-studies.md)
