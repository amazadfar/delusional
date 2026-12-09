# Lenses

Use each lens as a question you actually answer, not a label. Write at least one approach per lens. Crazy ideas are often stepping stones to a feasible breakthrough, so transform before you discard.

## 1. Delete

What if this problem did not need solving? What is it a symptom of? Who created the need, and can the need go away?

- Code: the nightly job is slow because it recomputes everything; make the data incremental and the job disappears.
- Business: the top support ticket becomes a product fix; the support load drops by a third.
- Writing: the section nobody reads goes; the paper gets stronger.

## 2. Invert

What does everyone do here? Do the opposite: what happens? How would you guarantee failure, and what does avoiding that suggest?

- Pricing: charge more, and change who the customer is.
- Software: instead of tests checking code, generate the code from the spec and tests.
- Hiring: instead of screening candidates, let candidates screen you on a real problem.

## 3. Re-represent

What if the unit were different (per user to per event, file to stream)? The medium (essay to tool, report to simulation)? The audience?

- Research: the paper as a runnable notebook others extend.
- Operations: logs as a database you query, not text you grep.
- Teaching: the lecture as a game where the learner discovers the rule.

## 4. Contradiction (TRIZ)

When improving A worsens B, name it "A versus B", then refuse the trade-off and separate them: in time (A now, B later), in space (A here, B there), in scale (A for the part, B for the whole), by condition (A when X, B otherwise).

- Fast and correct: a fast path, with an exact fallback checked on samples.
- Cheap and personal: personalized by a model, reviewed by a human only on the 5% that matter.
- Open and secure: open by default, sealed on the few paths that touch money.

## 5. Transplant

Who else faces the same structure? Biology (evolution, immune systems), logistics, markets, games, physics, armies, kitchens, sports. What is their mechanism, and what does it look like here?

- Code review as an immune system: cheap broad sensors, expensive targeted response.
- Matching people to jobs as a two-sided market with a clearing price.
- Caching as a restaurant's mise en place.

## 6. Effort is free

What would you do with a thousand skilled people for a day? You nearly have that. What is "too tedious" here?

- Read all 400 open issues and cluster them; the biggest cluster is the real roadmap.
- Write 30 openings and pick by blind test.
- Search the whole configuration space instead of guessing.
- Re-implement the core in a different paradigm in an afternoon, to see if it is 10x simpler.
- Build the simulator, the custom tool or the small language the problem deserves.

## 7. Extreme constraint

One hour? Zero budget? A hundredth of the people? 1000x the scale? A user with no internet? What survives?

- Cutting a six-month plan to one week shows the three things that matter.
- Designing for 1000x scale often reveals the simpler architecture.

## 8. Recombine

Which two existing things, tools, ideas or teams have never been joined? Try the most unlikely pair on your list.

- Spreadsheets and version control. Maps and reviews. Compilers and language models.

## 9. What changed

What became cheap, possible or allowed in the last two years: models, agents, hardware, APIs, data, rules, prices? Which "we tried that and it failed" is worth retrying now?

- Ideas that died because labeling was expensive, generating variants was slow, or personalization didn't scale.

## 10. Other minds

How would each attack it? One line each.

- Physicist: what is the limit, the conserved quantity, the order of magnitude?
- Speedrunner: which rule can be exploited, which sequence skipped?
- Economist: who has the incentive, where is the price signal?
- Artist: what would make it beautiful or surprising?
- Ten-year-old: why don't you just...?
- The competitor who wants to destroy you: what would they build?

## 11. The forbidden idea

What would get you laughed out of the room? What would the field call naive? Write it down, steelman it, then ask which part of it is true.

## Anti-convergence techniques

- Ban the consensus: write the average expert's answer first, then forbid it and its near neighbors as the main bet.
- Quotas: at least 12 ideas, at least a third that feel wrong.
- Isolation: generate lens by lens, or in separate subagents, before comparing. Comparing early pulls everything to the middle.
- Provocation: state the impossible as if true ("the build takes zero seconds"), then ask what principle would make it true, and which part of that is achievable.
- What would have to be true: for the boldest idea, list the conditions that would make it work, then test the least likely one first.
- Stepping stones: before discarding a crazy idea, name the feasible idea one step away from it.
