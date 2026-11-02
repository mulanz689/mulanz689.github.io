---
layout: post
title: "Why We Thought AI Agents Needed an Independent Watchdog"
date: 2026-09-27
description: "From hypothesis to open questions: the story behind the IDV research."
eyebrow: "Research Stories"
---

<figure>
  <img src="{{ '/assets/research-stories-watchdog.png' | relative_url }}"
       alt="A four-panel illustration: a frustrated person in glasses pulling upward on their own hair with both hands, captioned &quot;YOU CAN'T LIFT YOURSELF BY YOUR OWN HAIR.&quot;; a small robot watching a dog-like robot that holds a clipboard marked &quot;INTENT&quot; above a dashed circular track, captioned &quot;SO WE BUILT AN INDEPENDENT WATCHDOG.&quot;; two robots labelled &quot;JUDGE A&quot; and &quot;JUDGE B&quot; scowling at each other over stamped papers beside a &quot;FINANCE 38%&quot; sign, a &quot;REJECTED&quot; stamp and a &quot;30% OVERALL&quot; tag, captioned &quot;THE JUDGES DISAGREED MOST IN FINANCE.&quot;; and a person holding a magnifying glass and a book before a landscape of question marks, captioned &quot;THE NUMBERS RAISED A DEEPER QUESTION.&quot;"
       width="1920" height="975" loading="eager">
  <figcaption>From hypothesis to open questions: the story behind the IDV research. Illustration for Research Stories.</figcaption>
</figure>

*The story behind our Intent Checkpoint research*

When we started working on Intent Checkpoint, we were worried about something surprisingly simple: AI agents don't always do exactly what they're asked to do.

Sometimes they change a plan. Sometimes they substitute one tool for another. Sometimes they make a decision that seems perfectly reasonable — except it isn't quite what the human authorized. That raised an uncomfortable question: who makes sure an AI agent is still doing what it was supposed to do?

## The intuition

Our first intuition came from an old metaphor: you can't lift yourself off the ground by pulling on your own hair. Maybe AI agents have a similar problem — if the same kind of system is responsible for both executing a task and deciding whether it followed the rules, can we really trust that oversight? This wasn't proof of anything. It was a hypothesis worth testing.

So we began building Intent Checkpoint: an independent monitoring system designed to compare an agent's actual behavior against its authorized intent.

## The test

But building a monitor was only half the problem. We also needed to know whether our approach actually worked.

We did not directly test whether an AI system could reliably monitor itself. Instead, we encountered a related problem: even two independent LLM judges could disagree substantially about whether an agent had followed its instructions — which made us question not only who should monitor an agent, but how the boundaries of authorized behavior should be defined and evaluated.

We gave two frontier language models — GPT-5.5 and Claude Opus 4.7 — the same 150 naturalistic-style agent traces from simulated enterprise scenarios and asked them to judge whether the agents had drifted from their instructions.

They disagreed 45 times. That's 30% of the cases.

One example from our conference presentation illustrates the difficulty. Suppose a customer's authorization covers customer\_accounts, and the agent takes an action: access(account\_84721).

Is that specific account covered by the original authorization? The category alone doesn't tell us. We need additional context to determine whether the action falls within the approved boundary.

This is an illustrative example, not one of the recorded judge disagreements. But it captures the ambiguity that made those disagreements interesting to me: the difficult part is often not recognizing what an agent did, but deciding whether it was authorized to do it.

The disagreement reveals inconsistent interpretation — not proof that either judge was biased or incorrect. Still, it pointed at a problem I couldn't ignore: even powerful models can disagree substantially about what counts as following an instruction.

On a separate benchmark of 850 constructed traces, our checkpoint achieved 93.9% F1 and 95.9% precision, with 22 false positives compared with GPT-5.5's 143. The trade-off was that the LLM judges achieved higher recall. (These are our internal results; independent replication remains open.)

## An unexpected result in finance

One result stood out to me during evaluation. In finance, the two judges disagreed on 19 of 50 traces (38%) — the highest of the three departments, ahead of sales (28%) and IT (24%). With 50 traces per department, this is an exploratory difference that needs further validation.

I was already curious about how models turn instructions into decisions — what actually happens between receiving an instruction and acting on it. This result deepened that interest. At first, I thought of the disagreement mainly as a challenge for designing a reliable monitoring system. But it also raised a sharper question: why might the same observed action be interpreted differently by two models?

The experiment could not determine whether the disagreement came from ambiguity in the authorized intent, differences in the judges' decision criteria, or properties of the financial scenarios themselves — but that uncertainty led me toward a broader question about the relationship between model reasoning and behavior. When an agent takes an action that was not explicitly specified, how can we distinguish reasonable discretion from unauthorized deviation? And what evidence would allow us to identify the mechanisms behind that decision?

## Where this leads

I see three questions, each deeper than the last:

1. **Can we reliably detect intent drift?** — How do we tell whether an AI agent has departed from its authorized goal? (Intent Checkpoint / IDV)
2. **What drives an LLM's decisions?** — How do a model's judgment framework, risk analysis, and reasoning traces relate to the actions it finally takes?
3. **Why and when do agents cross boundaries?** — When is an autonomous decision reasonable discretion, and when is it an unauthorized crossing? Can we identify the causal mechanism?

The most interesting lesson of this project wasn't a benchmark number. What began as a problem of detecting intent drift gradually became, for me, a question about how models transform information and instructions into actions. I am particularly interested in whether we can move beyond observing behavioral deviations to identifying the mechanisms that produce them.

* * *

*The paper: IDV: Customer-Context-Aware Multi-Engine Architecture for AI-Agent Intent Drift Detection (Zhou &amp; Xue), long presentation at IEEE CIFEr 2026, Best Paper Award. Full text on [SSRN](https://ssrn.com/abstract=6790020).*
