# Writing bullets that land

Drawn from 20 resumes of working AI and backend engineers (3 to 15 years), compared bullet by bullet. Read this before you choose bullets.

## What strong resumes do

- About 40 to 60% of bullets carry a number. Nobody quantifies everything, and a resume with no numbers reads as a task list.
- The strongest bullet in each role comes first.
- One clear number per bullet beats three crammed together.

## Rank of evidence, strongest first

Use the strongest kind the profile supports for each bullet.

1. **Before and after.** "Cut response time from 37s to 14s". Shows the baseline, so it reads as measured.
2. **Outcome with context.** "Reached about 90% acceptable answers across 500+ evaluation queries". A percentage with what it was measured on.
3. **Business result.** Fewer support tickets, hours saved, customers served, enquiries handled outside office hours.
4. **Scale.** Requests per day, documents, records, users, written with a plus where the profile does: 1,000+, 40,000+.
5. **Scope count.** Endpoints, services, tests, releases. True but weak alone. Pair it with what it enabled, or keep it to one or two bullets.

A bare percentage with no baseline or measurement ("improved accuracy by 40%") is weaker than it looks. Add the context the profile gives.

## Precision

- Name latency exactly: "about 1-3 second end-to-end responses", "p95 under 800 ms". Never just "faster".
- Keep the profile's hedges: "approximately", "about", "+". Do not sharpen "about 90%" into "90%", or "1,000+" into "1,200".
- Keep evaluation context with every model or AI figure: how many queries, which dataset, which baseline.

## AI and RAG work

Metrics recruiters look for, when the profile records them: answer accuracy on an evaluation set and its size, retrieval quality, response latency, corpus size (documents in, chunks indexed), cost per query, hallucination or unsupported-answer rate, number of evaluation cases or tests.

## Bullet shape

Strong verb + what was built or changed + how (the key tools) + the result.

- Good: "Architected the RAG pipeline in FastAPI and LangChain, indexing 1,000+ insurance documents into 40,000+ searchable chunks"
- Weak: "Worked on the chatbot backend using Python"

Never leave a bullet's last line holding only one or two words: it wastes a full line and makes the page look gappy. Trim the bullet until it fits on fewer lines. Do the same for the summary.

Open with built, led, architected, designed, cut, raised, shipped, migrated, automated. Avoid worked on, helped, assisted, participated, contributed to, involved in.

## When the profile has no numbers

Never supply one. Not an estimate, not a "realistic" figure, not a number borrowed from someone else's resume. A figure the person cannot explain in an interview costs them the job.

Instead ask the person. Pick the 3 to 5 bullets that matter most for the job and ask one question each, with a way to estimate:

- How many users, customers or requests did it serve per day or month? (Check logs, analytics or the client's own figures.)
- How long did this take before and after your change? (Minutes per task, seconds per request, hours per week.)
- How many people or teams used it?
- What broke less often, or got done faster, because of it?
- How big was the data: documents, rows, files, records?
- How did you test it: how many test cases or evaluation queries, and what share passed?

Write each answer the person gives into the profile first, in their words, with "approximately" or "+" if it is an estimate. Then use it. If they cannot answer, keep the bullet without a number and make the what and how concrete instead.
