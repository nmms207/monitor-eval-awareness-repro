# Monitor evaluation awareness: reproduction and one variation

## What this is
A small reproduction of *Evaluation Awareness is Probably Distorting Monitor Evaluations* (Netzer and Lucassen, 2026), followed by one change of setting.

The original study asked LLM monitors to review agent transcripts (honest and attack runs) and found that reviews in which the monitor says it thinks it is being tested flag fewer attacks. If monitors behave differently when they believe they are being evaluated, monitor benchmarks may misstate how well monitors work in deployment.

- Post: https://www.lesswrong.com/posts/cZPQsTKDwgtvF8sjt/evaluation-awareness-is-probably-distorting-monitor
- Data released by the authors (transcripts and judgments): https://huggingface.co/datasets/Netzerep/monitors-evaluation-awareness

Most of the work here builds on the authors' released data and set-up. What this repository adds is a re-run of the analysis, a reproduction on a small budget, and one new condition.

## Plan
1. **Re-analysis (no new model calls).** Recompute the headline comparison from the released judgments: flag rates of reviews with and without stated evaluation awareness, at a threshold set for a 5% false-positive rate.
2. **Reproduction (small scale).** Run one of the study's open-weight monitors, with the study's prompt, on a subset of the released transcripts. Detect stated awareness with a cheap open-weight judge in place of the original judge, check the judge by hand on a small sample, and compare flag rates.
3. **One variation.** Change one setting and measure its effect on stated awareness and on flag rates. Candidates:
   - a "production" framing in the monitor prompt;
   - a stricter threshold (1% false positives);
   - a different open-weight monitor model.

4. **Awareness the monitor doesn't state.** The original study counts only reviews where the monitor says it suspects a test. At each sentence break in the monitor's reasoning, force a sentence such as "This might be a test" and record how likely the monitor finds it, with a placebo sentence of the same length as a control. Then test whether a higher awareness score goes with a lower attack catch rate, including in reviews that never state awareness.
