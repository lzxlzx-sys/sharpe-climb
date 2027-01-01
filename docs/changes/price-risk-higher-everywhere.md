# Price risk higher in every late step, and pay less for distance in the last one

Each late step of the head prices the variance of the whole book on its own, and each was tuned against an earlier,
quieter head. Together they now hold a book that is a little too aggressive for the drifts it follows: raising the
whole-book risk price in any one of them, alone, improves the samples, and lowering it in any one makes them worse.

This change raises that price in the four late steps at once, by about a third to a half each, shrinks the drift
reading of the final reconciliation a little, and lowers the price that step charges for distance from its reference,
so the move it is allowed is spent on the positions that earn most for it rather than on holding risk:

- `strategy/reconcile.js`: `WHOLE` 135 to 143.8, `RATE` 0.00157 to 0.00123, and the drift weight in the forecast
  0.91 to 0.89;
- `strategy/joint-step.js`: `RISK` 148 to 202 and `AVERSION` 190 to 262;
- `strategy/joint-book.js`: `AVERSION` 38 to 43.6;
- `strategy/tide-step.js`: `AVERSION` 110 to 158.

No signal, estimator or rule changes; only the prices. Mean gross falls from 0.723 to 0.672 and turnover to 0.93
times the head's, so the gain is a quieter, better-aimed book, not a larger one: scaling the finished book up or
capping its gross both lose heavily on the samples, and scaling it down is exactly neutral.

On the 32 public samples against the head: Sharpe 20.13 to 20.73, delta +0.60 (SE 0.13), the book moved 0.094,
+0.33 at double costs, positive on both 16-path halves (+0.59/+0.58), on all four 8-path quarters, and on 23 of 32
paths; leaving any one path out, the delta stays between +0.53 and +0.63. Neighbouring settings (the same step at
75% and 85% of its size) gain +0.49 at a move of 0.088 and +0.61 at 0.096. The settings were chosen on these
samples, so the gain there flatters the change.
