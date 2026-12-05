---
title: "Verifiable acceleration"
date: "2026-12-05"
description: "Our ability to verify discoveries should keep pace with our ability to make them."
---

Suppose an AI finds a proof in a month. It might take mathematicians ten years to explain the argument. If they can check the proof in a day, they can already use the theorem in their own work. What would it take to do the same outside mathematics?

I want our ability to verify discoveries to keep pace with our ability to make them. That's what I mean by verifiable acceleration. I share with e/acc the concern about what we give up when technological progress slows. d/acc is closer to what I'm proposing. It calls for building up defenses without concentrating power. Here the power I want to distribute is the ability to check a claim. A few labs may have the compute to make a discovery. If they share the evidence and the check is cheap enough, many more groups can judge the claim for themselves.

## When discovery outpaces understanding

Imagine tracking what our best AI systems have discovered and how much of it people understand well enough to explain, even with AI's help. These are the AI frontier and the human frontier. Suppose it takes people a year to understand each new result. If discoveries come at a steady pace, the number we have left to explain stays the same. If the total number of discoveries doubles every year, so does the number we've yet to explain. In both cases we're a year behind. In practice, we don't know how fast discoveries will come or how long we'll take to understand them.

<figure style="margin: 2rem auto; width: 100%; max-width: 1120px;">
  <img src="/draft-assets/6f6bdfb4-6823-4fbd-ad68-8a7c12e24797/discovery-growth.png" alt="Steady growth and annual doubling with the same one-year lag" width="1728" height="759" loading="lazy" style="display: block; width: 100%; height: auto;" />
  <figcaption style="margin: 0.75rem auto 0; max-width: 85ch; font-size: 0.875rem; line-height: 1.5; text-align: center;">Figure 1. Two illustrative cases with the same one-year delay. The gap stays fixed under steady growth and widens under annual doubling.</figcaption>
</figure>

Waiting for a full explanation can mean passing up a discovery people could use in their lifetimes. Acting on claims we can't check has a cost too. If the people who run the most capable systems say a decision is good for us, what can the rest of us look at to decide for ourselves? And who's responsible if it goes wrong?

## The knowledge and responsibility gaps

I see two gaps when we rely on AI. The knowledge gap is between what AI can produce and what people can understand well enough to explain. The responsibility gap is between the power we give an AI to act and the accountability we put in place for its actions. It opens when the system can make decisions that affect people before we've established who has the duty and authority to intervene and address any harm.

A company already has a frontier of its own. It can design, finance and manufacture a product that no one employee could make alone. In that sense it's smarter than any one person in it. The company's frontier comes from its members combining what they know and building on the work of others.

The people building early corporations had to work out who could enter a contract on the company's behalf and who would owe money when things went wrong. The Dutch East India Company is an early example of how arrangements like transferable shares and limits on liability took shape. Today a company can borrow in its own name. If it fails, bankruptcy gives creditors a process for making claims.

We can often reconstruct how a company reached a decision by asking the people involved and reading their records. An AI system could hand us a result before anyone can explain the work that led to it. Whoever is responsible for using the result still needs a way to check it.

## How verifiability helps mathematics advance

On November 20, 2026, Levent Alpöge released a proof of the Riemann hypothesis developed with Claude. The Lean library had about 17 million lines. The next day the Lean FRO and the Mathlib Initiative endorsed the statement and the proof. Two tools compared the theorem with the vetted Mathlib statement. Lean's kernel and independent checkers accepted the exported proof. People are still working on how to explain the mathematics. There's already a reader's guide that links the argument to the corresponding Lean declarations.

When I say "Lean checked it," there's something specific I can point to. The kernel checked that the proof establishes a formal statement under given rules and axioms. People checked that the statement says what mathematicians mean by the Riemann hypothesis. I can understand what the checker does and have another team check the same proof. That gives me a reason to use the theorem before I can explain the proof myself.

Even a small checker can take a lot of compute to run. With a SNARK, a prover could run it and give other people a short cryptographic proof that it accepted a particular artifact. They could verify the proof without repeating the run. They'd still need to know which checker and artifact the proof refers to.

Software is another place to do this. Agents already write code, and review still sets the pace when people have to check every change by hand. If an agent rewrites a sorting routine to run in parallel, I'd want a checkable proof that the output is ordered and contains the same items, including duplicates. If other code relies on items with equal keys keeping their original order, the proof should cover that too. We have more work to do to make checks like these practical for the code agents produce. I think the teams that get ahead will be the ones that can verify what their generated software does.

## Verifying inference and checking results

The first thing I'd want to check is which model ran. If a company says it evaluated a model before giving it a job, can I check that it used the same model for a decision I care about? A proof of inference can show that the reported output matches what the committed weights and inputs yield under a specified inference procedure. A proof of the benchmark run can tie those weights to a score under a stated test protocol. The benchmark tells us how the model did on those tests. Mechanistic interpretability asks how it produced the behavior. People still decide whether that evidence justifies giving it the job.

The second thing I'd want to check is whether the result holds. Say an AI gives us a new theorem and a Lean proof. Anyone with the proof and a checker can ask whether the theorem follows from the agreed axioms. The check works the same way if someone found the proof by hand. An agent could also give us a candidate result and leave it to a different tool or team to work out how to verify it.

<figure style="margin: 2rem auto; width: 100%; max-width: 1120px;">
  <img src="/draft-assets/6f6bdfb4-6823-4fbd-ad68-8a7c12e24797/verification-paths.png" alt="The evidence for checking model inference and for checking the theorem" width="1728" height="624" loading="lazy" style="display: block; width: 100%; height: auto;" />
  <figcaption style="margin: 0.75rem auto 0; max-width: 85ch; font-size: 0.875rem; line-height: 1.5; text-align: center;">Figure 2. Each path shows what its check establishes if it passes. The Lean checker applies the same rules whoever supplied the proof.</figcaption>
</figure>

## Verification in experimental science

Imagine an AI proposes a treatment. I'd want researchers to say ahead of time which outcome they'll measure and make it possible for an independent group to check the origin of the measurements and reproduce the analysis. A proof could show that the reported statistic came from the stated procedure and the committed data. Finding out whether the treatment helps patients takes evidence from patients.

The question I'd ask in physics or biology is the same. What observation would convince someone who didn't make the claim? If AI can propose discoveries faster than we can do the experiments, deciding which observations would settle a question is where I'd put more of our effort.

## The case for verifiable acceleration

I want us to put human effort into verification procedures we can understand and audit. The work of finding a result can stay at the AI frontier. The procedure belongs within the human frontier, where we can explain what it checks and what a pass means. If the evidence passes that check, we can use the result before we can explain how the AI arrived at it.

<figure style="margin: 2rem auto; width: 100%; max-width: 700px;">
  <img src="/draft-assets/6f6bdfb4-6823-4fbd-ad68-8a7c12e24797/frontiers.png" alt="Claim and evidence pass from the AI frontier to a verification procedure within the human frontier" width="1188" height="1188" loading="lazy" style="display: block; width: 100%; height: auto;" />
  <figcaption style="margin: 0.75rem auto 0; max-width: 85ch; font-size: 0.875rem; line-height: 1.5; text-align: center;">Figure 3. A result from the AI frontier becomes usable after it passes a check within the human frontier.</figcaption>
</figure>

In science, I'd want another lab to be able to inspect the evidence and try to reproduce the result. If people act on that evidence, there also has to be someone with the authority to revisit the decision.

I want us to use discoveries sooner because people could benefit from them now. If the gap keeps growing, independent verification is the only way I see to keep doing that while giving people a way to contest the claims they're asked to act on.
