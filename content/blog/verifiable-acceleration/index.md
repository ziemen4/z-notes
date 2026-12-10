---
title: "Verifiable acceleration"
date: "2026-12-10"
description: "Our ability to verify discoveries should keep pace with our ability to make them."
---

Suppose an AI finds a proof in a month. It might take mathematicians ten years to explain the argument. If they can check the proof in a day, they can already use the theorem in their own work. What would it take to do the same outside mathematics?

I want our ability to verify discoveries to keep pace with our ability to make them. That's what I mean by verifiable acceleration. I share with [e/acc](https://effectiveaccelerationism.substack.com/p/repost-notes-on-eacc-principles-and) the concern about what we give up when technological progress slows, and with [d/acc](https://vitalik.eth.limo/general/2025/01/05/dacc2.html) the goal of building up our defenses without concentrating power. Here, the power I want to distribute is the ability to check claims. A few labs may have the compute to make a discovery, but if they share the evidence and the check is cheap enough, many more groups can judge the claim for themselves.

## When discovery outpaces understanding

Imagine tracking what our best AI systems have discovered and how much of it people understand well enough to explain, even with AI's help. These are the AI frontier and the human frontier. The gap stays constant if the two frontiers advance at the same pace. If AI keeps making discoveries faster than we can understand them, the gap widens. We could get much better at explaining AI's work and still find ourselves with more results we can't explain. In practice, we don't know how fast discoveries will come or how long it will take to understand them.

<figure style="margin: 2rem auto; width: 100%; max-width: 900px;">
  <img src="/draft-assets/6f6bdfb4-6823-4fbd-ad68-8a7c12e24797/discovery-growth.png" alt="The AI and human frontiers under a constant gap and a widening gap" width="1728" height="759" loading="lazy" style="display: block; width: 100%; height: auto;" />
  <figcaption style="margin: 0.75rem auto 0; max-width: 85ch; font-size: 0.875rem; line-height: 1.5; text-align: center;">Figure 1. The shaded band marks the gap between discovery and understanding over time.</figcaption>
</figure>

Waiting for a full explanation can mean passing up a discovery people could use in their lifetimes. Acting on claims we can't check has a cost too. If the people who run the most capable systems say a decision is good for us, what can the rest of us look at to decide for ourselves? And who's responsible if it goes wrong?

## The knowledge and responsibility gaps

I see two gaps when we rely on AI. The knowledge gap is between what AI can produce and what people can understand well enough to explain. The responsibility gap is between the power we give an AI to act and the accountability we put in place for its actions. It opens when the system can make decisions that affect people before we've established who has the duty and authority to intervene and address any harm.

A company already has a frontier of its own. It can design, finance and manufacture a product that no one employee could make alone. In that sense it's smarter than any one person in it. The company's frontier comes from its members combining what they know and building on the work of others.

The people building early corporations had to work out who could enter a contract on the company's behalf and who would owe money when things went wrong. The Dutch East India Company is an early example of how arrangements like [transferable shares and limits on liability](https://repub.eur.nl/pub/89391/) took shape. Today a company can borrow in its own name. If it fails, bankruptcy gives creditors a process for making claims.

We can often reconstruct how a company reached a decision by asking the people involved and reading their records. An AI system could hand us a result before anyone can explain the work that led to it. Whoever is responsible for using the result still needs a way to check it.

## How verifiability helps mathematics advance

On November 20, 2026, Levent Alpöge released a Lean library of about 17 million lines containing a proof of the Riemann hypothesis he'd developed with Claude. By the next day, the Lean FRO and the Mathlib Initiative had [endorsed the statement and the proof](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/). Two independent tools had matched the theorem to Mathlib's vetted statement, and Lean's kernel and other checkers had accepted the exported proof.

That gave people a reason to use the theorem while the work of explaining the argument was still under way. A [reader's guide](https://rh-lean-roadmap.github.io/rh-lean-roadmap/) now traces it through the Lean declarations. When I say "Lean checked it," I can point to a specific procedure that checked whether the proof establishes the formal statement under the given rules and axioms. Another team can repeat that check, and I can understand what it establishes before I can explain the argument myself.

Even a small checker can take a lot of compute to run. With a [SNARK](https://people.cs.georgetown.edu/jthaler/ProofsArgsAndZK.html), a prover could run it and give other people a short cryptographic proof that it accepted a particular artifact. They could verify the proof without repeating the run. They'd still need to know which checker and artifact the proof refers to.

Software is another place where something like this can happen. Agents already write code, and review still sets the pace when people have to check every change by hand. If an agent parallelizes a sorting routine, we can generate test inputs and check that the output is ordered and preserves every item, including duplicates. If other code relies on items with equal keys keeping their original order, we can test that too. Tests give us evidence for the inputs they cover. A [proof against a specification](https://softwarefoundations.cis.upenn.edu/vfa-current/Sort.html) can establish a property for all the inputs in its scope. I think the teams that get ahead will be the ones that can automate checks that give them enough confidence to use the code they generate.

Civil engineering is another place where this could be useful. Suppose an AI proposes a bridge design that is difficult for an engineer to work through by hand. We could use formally verified software to check whether the design satisfies specified limits on stress and deformation under the loads we expect it to carry. We'd still need to establish that the model represents the materials, ground conditions and loads well enough. But once those assumptions and checks are in place, we could automate more of the work of evaluating designs, with engineers deciding what must be checked and when a result needs further investigation.

## Verification in experimental science

In experimental science, the check has to reach outside the computation. If AI proposes a result we don't fully understand, what should we expect to observe if it's right? The answer should give another team a way to test the claim and tell us how much confidence the evidence warrants for the decision we want to make.

Suppose an AI proposes a treatment whose mechanism is still unclear. The inference checks in the addendum could tie the proposal to a model researchers have evaluated on similar problems and help them decide whether to investigate it. A study in people would come later, informed by [preclinical evidence](https://www.fda.gov/patients/drug-development-process/step-2-preclinical-research) and an independent review of the study's risks. If a study goes ahead, other researchers should be able to check how the outcomes were measured and reproduce the analysis.

One version of this already happens in weather forecasting. If a model repeatedly assigns heavy rain a 30% chance, forecasters can [compare those predictions with later observations](https://confluence.ecmwf.int/pages/viewpage.action?pageId=240849388) to see if heavy rain occurs roughly that often in comparable cases. They can also compare the model with existing forecasts at the lead time they care about. That gives them evidence about when the model can help people prepare for extreme weather, even if they can't explain how it arrived at a specific forecast.

If we can build a simulation or controlled environment that reproduces the conditions that matter in practice, we can test some claims there first. We'd need to compare that environment with independent observations to understand where the comparison holds. If AI can propose discoveries faster than labs can test them, that can help us decide which claims to test in the real setting and what to measure when we do.

In biology, we can also test some claims using human tissue outside the body. Sergiu Pașca and his colleagues [describe organoids](https://www.nature.com/articles/s41586-024-07310-6) grown from stem cells and assembloids that combine them to study how different tissues interact. If an AI proposes a treatment, researchers could use these systems to test whether it changes a particular cellular defect or restores a function they can measure, without first giving it to a person. That would give us evidence for a specific claim before a human trial. We'd still need further evidence to know whether the treatment is safe and helps patients, but we could test more ideas and learn which ones are worth taking further.

## The case for verifiable acceleration

I want us to put human effort into verification procedures we can understand and audit. The work of finding a result can stay at the AI frontier. The procedure belongs within the human frontier, where we can explain what it checks and what a pass means. If the evidence passes that check, we can use the result before we can explain how the AI arrived at it.

<figure style="margin: 2rem auto; width: 100%; max-width: 560px;">
  <img src="/draft-assets/6f6bdfb4-6823-4fbd-ad68-8a7c12e24797/frontiers.png" alt="Claim and evidence pass from the AI frontier to a verification procedure within the human frontier" width="1188" height="1188" loading="lazy" style="display: block; width: 100%; height: auto;" />
  <figcaption style="margin: 0.75rem auto 0; max-width: 85ch; font-size: 0.875rem; line-height: 1.5; text-align: center;">Figure 2. A result from the AI frontier becomes usable after it passes a check within the human frontier.</figcaption>
</figure>

If people act on that evidence, there also has to be someone with the authority to revisit the decision.

I want us to use discoveries sooner because people could benefit from them now. If the gap keeps growing, independent verification is the only way I see to keep doing that while giving people a way to contest the claims they're asked to act on.

## Addendum on verifiable inference

Sometimes the question is about the model that produced a result. Say an AI makes a recommendation people disagree about on grounds of fairness. It would help to know whether it came from the same model that was tested on comparable cases across groups.

A [proof of inference](https://ziemann.me/ai-crypto/) can show that a reported output matches what the committed weights and inputs yield under a specified inference procedure. A [proof of the benchmark run](https://arxiv.org/abs/2402.02675) can tie those weights to a score under a stated test protocol. That connects a particular output to evidence about how the model behaved in those tests, while leaving people to decide whether the test captures the kind of fairness they care about.
