# Tokenwise: 60-second demo

This is the text version of the [walkthrough](../assets/tokenwise-60s-demo.mp4).
The terminal test result was checked against the bundled fixture. The Claude
routing example is illustrative, not a recording of live provider calls.

1. After [installing the skill](../README.md#install), start an agent session
   in `tokenwise/bench/fixture`. The fixture is a small Python order/pricing
   library, so you don't need to share real project data or configure optional
   provider workers to follow this example.
2. Run `python3 -m unittest` in that directory. The starting fixture runs
   eight tests and deliberately fails one:
   `test_checkout_with_percent_code` expects a discount of 5.00, but receives
   10.00. Do not edit the test or the source on this first pass.
3. Paste the [plan-only prompt](../README.md#try-it-in-60-seconds) into the
   agent. It should explain what to do inline, what it would route, and why.

| Work | Example Claude Code route | Why |
| --- | --- | --- |
| Inventory money-related functions across files | Haiku / low, or inline if quick | Mechanical search |
| Plan the CSV export and its tests | Sonnet / medium | Routine work with a few related pieces |
| Trace the discount failure | Opus / high if the cause remains unclear; otherwise keep it inline | Diagnosis needs stronger reasoning only if evidence leaves ambiguity |

These are examples, not required model choices. Tokenwise is guidance, not
an automatic switch of your main model. See the
[routing rules](../skills/tokenwise/SKILL.md) for the decision criteria.
