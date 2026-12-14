# Engineering philosophy

[Home](../README.md) · [Русский](philosophy.ru.md)

## Make every improvement earn its place

Your time is valuable. A new feature is only useful if it makes your work better. We look for the few changes that remove the most friction, measure their effect and stop when the outcome is sufficient.

## Engineering principles

| Principle | Engineering practice |
|---|---|
| Pareto | Prioritize the few changes likely to deliver most of the benefit. The 80/20 ratio is a heuristic, not a guaranteed outcome. |
| Goldratt's Theory of Constraints | Identify the constraint, exploit it, subordinate other work to it, elevate it when necessary, then reassess. |
| Evidence-driven engineering | Establish a baseline, distinguish observations from hypotheses, test changes and report limitations. |
| Minimal intervention | Prefer small, compatible, reversible changes. |
| Reuse first | Search for existing solutions and verified operations before creating new ones. |
| Upstream first | Contribute broadly useful fixes to the original project where appropriate. |
| Human–AI engineering | Humans set goals and approve consequential decisions; agents investigate, implement, test and independently review. |

## Decision loop

1. Define the user outcome and measure the baseline.
2. Identify the current constraint.
3. Select the smallest promising intervention.
4. Test against the baseline, including regressions.
5. Document evidence, limitations and rollback.
6. Reassess the constraint or stop when the outcome is sufficient.

Avoid optimizing a local metric at the expense of the overall workflow.
