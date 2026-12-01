---
layout: post
title: "Who Decides What We Think About?"
date: 2026-11-30
description: "Some thoughts on human–AI collaboration."
eyebrow: "Research Stories"
---

<figure>
  <img src="{{ '/assets/research-stories-who-decides.webp' | relative_url }}"
       alt="A four-panel strip under the masthead &quot;RESEARCH COMICS&quot; and the headline &quot;WHO DECIDES WHAT WE THINK ABOUT?&quot;: a schoolgirl writing at a desk beside a smiling tin robot, the blackboard behind them reading &quot;algebra practice&quot; and &quot;2x + 4 = 12&quot; and two papers lying in front of her marked &quot;PRACTICE WORKSHEET&quot; with a green &quot;+48%&quot; over rows of ticks and &quot;EXAM - NO ROBOT&quot; with a red &quot;-17%&quot; over rows of crosses, captioned &quot;Practice: 48% better. Exam without AI: 17% worse.&quot;; three writers at typewriter desks each holding up a near-identical sheet headed &quot;SHORT STORY&quot;, small robots seated at the keyboards beside them, captioned &quot;Everyone more creative. Everyone more alike.&quot;; a tall robot standing over an office desk heaped with pages stamped &quot;APPROVED&quot; in red while a tired man rests his chin on his hand next to the rubber stamp, a wall calendar reading &quot;1955&quot; behind him, captioned &quot;The human stayed in the loop. The loop did the thinking.&quot;; and a woman in glasses gazing up at a glowing question mark she holds aloft, beside a machine labelled &quot;ANSWER-DISPENSER &middot; MODEL 9&quot; extruding a thick stack of pages headed &quot;READY-MADE ANSWERS&quot;, captioned &quot;Don't just solve my problems. Help me imagine new ones.&quot;"
       width="1920" height="1280" loading="eager">
  <figcaption>The four findings behind this essay. In the first panel, the 48% and 17% figures come from a conventional chatbot interface; a more carefully designed tutoring interface largely removed the negative effect. Illustration for Research Stories.</figcaption>
</figure>

This essay grew out of a discussion about AI detection. The original question was whether we could distinguish human intellectual contributions from those of AI. If two people produce equally impressive work with AI assistance, what can we infer about what either of them actually understands?

But separating their contributions assumes that the intellectual value of collaboration can be attributed to one participant or the other. What about ideas that emerge through interaction, which neither might have reached independently?

The discussion itself had shifted from how we measure human intelligence to how interacting with AI changes human thinking.

## Work is also training

In language model research, identical outputs can arise from different underlying computational processes. There is a parallel in human–AI collaboration: two researchers might produce equally good papers with AI assistance, but one comes away with a substantially different understanding of the subject while the other does not.

Bastani et al. (2025) observed something similar in a high school mathematics experiment. Students using a conventional GPT-4 interface performed 48% better during practice but scored 17% lower than the control group when AI assistance was removed. A more carefully designed tutoring interface largely mitigated the negative effect.

The implications extend beyond education. We tend to think of work as a means of production, but it is also how people develop expertise. A programmer learns through debugging. A researcher develops judgment through failed experiments.

To borrow an analogy from machine learning: AI is changing the training distribution of human intelligence.

If junior employees can produce work at the level of experienced professionals by delegating difficult cognitive tasks to AI, how will they eventually acquire the judgment of those professionals? We need to distinguish between the activities worth automating and the experiences worth having.

## When different ways of thinking meet

Sometimes the most valuable response from AI is not the best answer to a question, but an answer that leads to a new question.

Human thinking is shaped by experience, culture, and disciplinary training. Language models have different constraints. An unexpected analogy or even a flawed explanation can trigger a productive line of reasoning. The intellectual value of an AI response lies partly in the thinking it provokes.

The influence also runs in the other direction. Gupta et al. (2026) found that changes in how information is presented can substantially affect language models' reasoning performance, even when the underlying problem remains unchanged. This suggests that human–AI collaboration is not simply a combination of two fixed sets of capabilities. How we interact with AI affects its performance, just as its responses can affect how we think. The interaction itself deserves to be studied.

But there is a catch. Doshi and Hauser (2024) found that AI assistance improved the evaluated creativity of individual short stories while making stories more similar across writers.

Padmakumar and He (2024) found a more specific effect: writing with InstructGPT significantly reduced content diversity, whereas writing with the base GPT-3 model did not produce a statistically significant reduction. The increased similarity came primarily from the model's contributions.

This raises a question about how model training shapes the intellectual diversity of human–AI collaboration.

More homogeneous writing does not necessarily mean more homogeneous thinking. What remains unclear is whether prolonged interaction with similar models eventually changes the ideas people generate independently.

Differences between human and machine thinking could be a valuable source of creativity. If interacting with AI gradually reduces those differences, we might lose some of the very qualities that make collaboration valuable.

## Who decides what is worth thinking about?

I find it useful to distinguish three activities in intellectual work:

- **Problem solving:** finding an answer to a question.
- **Problem framing:** deciding what kind of problem we are facing.
- **Problem formation:** deciding which questions deserve attention in the first place.

Most AI benchmarks begin with a predefined problem. Much of scientific discovery, however, consists of realizing that the original problem was incorrectly formulated. The ability to identify a worthwhile question can be more valuable than the ability to answer it.

As AI becomes involved in open-ended intellectual work, it also becomes involved in shaping which questions receive attention. A researcher can evaluate the hypotheses an AI presents, but what about the hypotheses they never thought to consider?

This is where decision authority differs from epistemic agency: the ability to direct one's own inquiry and judgment.

In a creative writing experiment, Hosanagar and Ahn (2026) examined a collaboration design called Human Confirmation. AI led the creative process, while humans primarily approved or rejected its work. Despite retaining final approval, these participants produced lower-quality stories than those in arrangements preserving greater human creative involvement.

Keeping a human in the loop tells us relatively little about what that human is actually doing within the loop.

## Rethinking successful collaboration

Most AI evaluations treat the problem as an input and the solution as an output. In open-ended collaboration, the problem itself can be an outcome of the interaction.

I would like to see more attention paid to how questions evolve during human–AI conversations, how assumptions are challenged, and what understanding remains when the interaction ends. Output quality, intellectual exploration, and human cognitive development need not improve together.

This has implications for the future of work. Designing an AI system increasingly means designing part of the environment in which people develop their knowledge, judgment, and imagination.

A model optimized to anticipate what I want is not necessarily the model that will help me discover something I did not know to ask for.

Rather than asking only how intelligent AI systems can become, we should also ask how the interaction between humans and AI shapes the cognitive capabilities of both.

* * *

### Selected reading

- Bastani et al. (2025). [Generative AI without guardrails can harm learning](https://doi.org/10.1073/pnas.2422633122). *PNAS*.
- Gupta, A., Liu, S., &amp; Zou, J. (2026). [Extraneous Cognitive Load in Large Language Models](https://arxiv.org/abs/2611.33197). *NeurIPS 2026*.
- Doshi &amp; Hauser (2024). [Generative AI enhances individual creativity but reduces the collective diversity of novel content](https://doi.org/10.1126/sciadv.adn5290). *Science Advances*.
- Padmakumar &amp; He (2024). [Does Writing with Language Models Reduce Content Diversity?](https://arxiv.org/abs/2309.05196). *ICLR*.
- Hosanagar &amp; Ahn (2026). [Designing human and generative AI collaboration: Trade-offs in productivity, satisfaction, and creative diversity](https://academic.oup.com/pnasnexus/article/5/11/pgag353/9025436). *PNAS Nexus*.
