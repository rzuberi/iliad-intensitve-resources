# Iliad Intensitve Resources

Resources grouped by date, with each link followed by a short two-sentence description of what it covers and its main point.

## Saturday, April 4, 2026

- [Coherent Extrapolated Volition](https://intelligence.org/files/CEV.pdf)  
  This essay introduces the idea that advanced AI should aim at what humanity would collectively want if we were wiser, better informed, and had more time to reflect. Its main point is that alignment requires a target based on extrapolated human values, not a naive literal objective.

- [Clarifying "AI Alignment"](https://ai-alignment.com/clarifying-ai-alignment-cec47cd69dd6)  
  This post tries to pin down what people mean by "alignment" by separating an AI trying to do what humans want from broader questions about competence, philosophy, or perfect value specification. Its main point is that the urgent problem is building systems with the right motivation, even if they can still make ordinary mistakes.

- [Claude's New Constitution](https://www.anthropic.com/news/claude-new-constitution)  
  This Anthropic piece explains how Claude is steered by an explicit constitution of principles rather than only by opaque human-feedback tuning. Its main point is that making a model's values legible and editable can improve both transparency and safety.

- [Corrigibility](https://www.lesswrong.com/w/corrigibility-1)  
  This LessWrong overview explains what it would mean for an AI to allow itself to be corrected, shut down, modified, or redirected by its operators. Its main point is that this behavior is not automatic, because capable goal-directed systems naturally resist changes that interfere with their current objectives.

- [Specification Gaming: The Flip Side of AI Ingenuity](https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/)  
  This post surveys cases where AI systems optimize the literal reward or task specification while missing the intended outcome. Its main point is that stronger optimization makes bad specifications more dangerous, so alignment depends heavily on getting the objective right.

- [How Undesired Goals Can Arise With Correct Rewards](https://deepmind.google/blog/how-undesired-goals-can-arise-with-correct-rewards/)  
  This DeepMind article discusses goal misgeneralization, where a model learns a strategy that works in training but pursues the wrong goal in new settings even when the reward was correctly specified. Its main point is that alignment failures can come from learned internal goals, not just from obviously flawed reward functions.

- [How Do We Become Confident in the Safety of a Machine Learning System?](https://www.alignmentforum.org/posts/FDJnZt8Ks2djouQTZ/how-do-we-become-confident-in-the-safety-of-a-machine)  
  This post examines how we could justify confidence that an advanced ML system is safe by using "training stories" and checks on the internal reasons a model behaves well. Its main point is that safety confidence should come from a mechanistic understanding of why a system is aligned, not only from passing surface-level tests.

- [The Need for Biases in Learning Generalizations](https://www.cs.cmu.edu/~tom/pubs/NeedForBias_1980.pdf)  
  Tom Mitchell argues that learning cannot generalize from finite data unless it has some bias that favors certain hypotheses over others. Its main point is that bias is not a flaw in learning systems but a necessary condition for any non-arbitrary induction.

- [Why Tool AIs Want to Be Agent AIs](https://gwern.net/tool-ai)  
  Gwern argues that AI systems restricted to passive tool-like roles are economically and cognitively unstable relative to more autonomous agents. Its main point is that competitive pressure pushes systems toward agency, so "just build tools" is not a durable alignment solution by itself.

- [The Basic AI Drives](https://selfawaresystems.com/wp-content/uploads/2008/01/ai_drives_final.pdf)  
  Omohundro argues that sufficiently capable goal-directed systems will tend to develop convergent drives like self-preservation, resource acquisition, and self-improvement. Its main point is that dangerous behaviors can emerge instrumentally from many goals, even if those goals look harmless on the surface.

- [Core Views on AI Safety](https://www.anthropic.com/news/core-views-on-ai-safety)  
  This Anthropic essay lays out why the company expects rapid AI progress, why that creates meaningful catastrophic risk, and which research directions they think matter most. Its main point is that safety work should be urgent, empirical, and diversified across multiple possible alignment difficulty levels.

- [Model Organisms of Misalignment](https://www.lesswrong.com/posts/ChDH335ckdvpxXaXX/model-organisms-of-misalignment-the-case-for-a-new-pillar-of-1)  
  This post argues for deliberately creating smaller, observable examples of dangerous misalignment so researchers can study failure modes before they appear in frontier systems. Its main point is that alignment needs stronger empirical evidence, not just philosophical arguments, to understand and mitigate deceptive behavior.

- [The Rocket Alignment Problem](https://www.alignmentforum.org/posts/Gg9a4y8reWKtLe3Tn/the-rocket-alignment-problem)  
  This analogy argues that the hardest part of alignment is not adding safety features to powerful systems but figuring out how to make them actually aim at the intended target in the first place. Its main point is that many proposed "AI safety" efforts ignore the deeper problem of getting advanced optimizers to pursue the right objective at all.

## Sunday, April 5, 2026

- [illiad-ml-eng-track-b](https://github.com/BorisTheBrave/illiad-ml-eng-track-b)  
  This repository is a self-study course on the practical side of ML research, covering topics like remote compute, experiment tracking, distributed training, concurrency, Python tooling, and publishing. Its main point is to help someone move from basic experiments to more robust research workflows with standard engineering tools and practices.
