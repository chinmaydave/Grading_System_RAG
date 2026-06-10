# Evaluation Report

## 1. System Overview

The notebook implements a non-LLM grading assistance workflow for the AI, Machine Learning, and Deep Learning assignment. It loads the rubric, reference answers, evaluation mapping, validation dataset, and student submissions. Each answer is compared with the question-specific reference answer using TF-IDF cosine similarity and required concept coverage. The system exports instructor review rows with suggested scores, evidence fields, guardrail flags, and a final decision of `Human Review Required`.

## 2. Observed Weaknesses

The original scoring approach had several reliability risks:

- A score could be produced even when similarity was below the per-question threshold.
- Very short answers could receive partial credit if they contained one keyword.
- Repeated keywords could inflate concept coverage without demonstrating understanding.
- Known misconceptions were not penalized in the final score.

## 3. Implemented Guardrails

The modified notebook implements these guardrails:

1. **Similarity Threshold Enforcement**  
   Answers below the per-question mapping threshold, or below the global minimum similarity of `0.25`, are flagged with `similarity_threshold`.

2. **Minimum Concept Coverage**  
   Answers below `40%` required concept coverage are flagged with `minimum_concept_coverage` and their score is capped.

3. **Answer Length Validation**  
   Answers with fewer than `10` words or more than `300` words are flagged with `answer_length` and their score is capped.

4. **Keyword Stuffing Detection**  
   Answers with excessive required-keyword density and repeated keywords are flagged with `keyword_stuffing` and receive a score reduction.

5. **Misconception Penalty**  
   Known misconceptions and conservative aliases are detected. If present, the score is reduced and the answer is flagged with `misconception_penalty`.

6. **Outlier Detection**  
   Inconsistent scoring patterns, such as high concept coverage with very low similarity or high similarity with low concept coverage, are flagged with `outlier_pattern`.

7. **Confidence Scoring and Human Review Trigger**  
   Each answer receives `confidence_score`, `confidence_label`, `guardrail_flags`, and `human_review_required`. Low or medium confidence answers require review.

## 4. Results

The modified notebook was executed successfully and generated:

- `outputs/grading_review_output.csv`
- `outputs/validation_guardrail_results.csv`
- `outputs/guardrail_evidence.csv`

The validation benchmark passed all included checks: `6/6` validation rows matched the expected high/low behavior.

Sample grading output now includes guardrail columns such as `word_count`, `length_flag`, `below_similarity_threshold`, `below_min_concept_coverage`, `keyword_stuffing_flag`, `misconception_count`, `outlier_flag`, `confidence_label`, and `guardrail_flags`.

Evidence examples from `outputs/guardrail_evidence.csv`:

| Case | Triggered Guardrails | Raw Score | Guarded Score |
|---|---|---:|---:|
| `too_short` | `answer_length`, `minimum_concept_coverage`, `outlier_pattern` | 1.51 | 1.51 |
| `low_similarity` | `answer_length`, `similarity_threshold`, `minimum_concept_coverage` | 0.00 | 0.00 |
| `keyword_stuffing` | `similarity_threshold`, `keyword_stuffing`, `outlier_pattern` | 3.67 | 1.50 |
| `misconception` | `similarity_threshold`, `misconception_penalty` | 1.57 | 1.26 |
| `outlier_high_similarity_low_coverage` | `answer_length`, `minimum_concept_coverage`, `outlier_pattern` | 1.35 | 1.35 |

The sample student submission also shows guardrail behavior. For example:

- `Q1` is flagged with `similarity_threshold|outlier_pattern`.
- `Q7`, `Q11`, and `Q14` are flagged with `similarity_threshold`.
- `Q10` is flagged with `answer_length`.
- `Q12` is flagged with `minimum_concept_coverage|outlier_pattern`.

## 5. Conclusions

The added guardrails improve reliability by preventing the system from treating weak, short, unrelated, repetitive, or misconception-heavy answers as straightforward grading cases. The system remains deterministic and explainable, and all risky cases are surfaced for instructor review instead of being silently accepted.

To verify that the guardrails worked, I created a separate guardrail evidence file with intentionally risky test answers. Each test case was designed to trigger a specific guardrail, such as answer length validation, low similarity, keyword stuffing, misconception detection, or outlier detection.

The results showed that the guardrails activated as expected. For example, the answer “Deep learning” was flagged for answer length and minimum concept coverage because it was too short to grade reliably. An unrelated database answer received a TF-IDF similarity score of 0.0 and concept coverage of 0.0, causing it to be flagged for low similarity and low concept coverage. A keyword-stuffed answer about supervised learning triggered the keyword stuffing guardrail and had its score reduced from 3.67 to 1.5. The misconception test case, which claimed that “AI is only robots,” triggered the misconception penalty and was marked for human review.

In all test cases, the system assigned a Low confidence label and set human_review_required to True. This shows that the guardrails are working because risky or unreliable answers are not automatically trusted. Instead, they are flagged for instructor review, making the grading system safer and more reliable.

