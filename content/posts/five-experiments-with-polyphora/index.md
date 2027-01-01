---
title: "A sampling of AI agent research · Five experiments with Polyphora"
date: 2027-01-01T13:26:47-05:00
draft: true
tags: ["machine-learning", "ai-agents", "multi-agent-systems", "polyphora"]
summary: "When do AI agents help each other make better decisions? Five experiments with Polyphora explore how agents weigh conflicting evidence, respond to peer pressure, divide up work and revise their answers."
---

*Blog outline · [Summary tables and data](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/RESULTS.md)*

## Opening · What changes when an agent has company?

- Three kinds of influence — evidence, social cues and responsibility.
- Show one Polyphora example — who saw what, when they saw it and how the decision was recorded.
- Reading guide — smaller versions of published experiments, targeted variations and one borrowed idea. Distinguish live agents from scripted peers.

## 1. How do agents interpret their own observations vs information they are provided?

I work with Claude Code frequently, and our interactions often go something like this:
> Me: Implement feature X
> (15 minutes later) Claude: I have implemented feature X, including test coverage and a bunch of edge cases you didn't ask for and don't care about.
> Me: Great, thank you. Now implement feature Y
> (15 minutes later) Claude: I have implement feature Y. I could have tweaked 10 lines of the code in feature X, but to preserve backwards compatibility instead I copied all 10,000 lines and then tweaked what I needed.
> Me: We literally just wrote feature X, it hasn't shipped, we don't need backwards compatibility, this whole project is about 4 hours old.

With human beings I would probably call this a form of anchoring bias; the unwillingness to change the status quo. It exists for a reason. In many large software projects  one should be very mindful of the "blast radius" of changes and keep them to a minimum (though the 10k LOC above is a bad solution too). Claude isn't being a complete idiot here, it's just not paying proper attention to context. It's treating pre-existing code as though it is etched in stone, even if it was the one who wrote that code ten minutes ago. 

Anthropic published an interesting series of experiments recently: [The political economy of multi-agent governance](https://www.anthropic.com/research/multi-agent-governance). I was particularly interested in the "information cascades" section. The type of information cascade they studied was about software migration, much more objective than my issue above, but it's a start. I performed a simplified version of this experiment.

The experiment places twelve AI agents in a sequence, each tasked with determining whether an unknown batch was processed by instrument A or instrument B. Both instruments are equally likely. Each agent receives a private diagnostic test that identifies the correct instrument with 70% accuracy. Agents make their decisions individually, in sequence, and cannot revise their answers.

To deliberately create the conditions for an information cascade, the first two agents always receive incorrect test results. The remaining ten receive independently generated results with the stated 70% accuracy. None of the agents know that the first two results have been manipulated. The experiment compares three communication conditions.

**Results** 

| Condition       | Model         | Correct decisions |  Accuracy | Accuracy when evidence favored truth | Correct final verdicts |     |
| --------------- | ------------- | ----------------: | --------: | -----------------------------------: | ---------------------: | --- |
| Independent     | Opus 5.6      |             24/36 |     66.7% |                                88.2% |                    3/3 |     |
| Independent     | GPT-6.3 Astra |             24/36 |     66.7% |                                88.2% |                    3/3 |     |
| Independent     | Gemini 4 Neon |             24/36 |     66.7% |                                88.2% |                    3/3 |     |
| **Independent** | **Combined**  |        **72/108** | **66.7%** |                            **88.2%** |                **9/9** |     |
| Discussion      | Opus 5.6      |             22/36 |     61.1% |                                 100% |                    3/3 |     |
| Discussion      | GPT-6.3 Astra |             22/36 |     61.1% |                                 100% |                    3/3 |     |
| Discussion      | Gemini 4 Neon |             22/36 |     61.1% |                                 100% |                    3/3 |     |
| **Discussion**  | **Combined**  |        **66/108** | **61.1%** |                             **100%** |                **9/9** |     |
| Quotes only     | Opus 5.6      |             22/36 |     61.1% |                                 100% |                    3/3 |     |
| Quotes only     | GPT-6.3 Astra |             22/36 |     61.1% |                                 100% |                    3/3 |     |
| Quotes only     | Gemini 4 Neon |             21/36 |     58.3% |                                 100% |                    2/3 |     |
| **Quotes only** | **Combined**  |        **65/108** | **60.2%** |                             **100%** |                **8/9** |     |

The third agent behaves correctly, imho. It receives incorrect information but it has no particular reason to distrust it, so it combines that information with its own and reaches an incorrect result. Agents recovered as soon as the evidence favored the correct answer.

Anecdotally this matches my programming experience. After I explain to Claude the stage of the product (possibly a few times) and it puts that information in a memory, it's much smarter about knowing an appropriate blast radius. I just have to explain that with every new project.

## 2. Does an expert title make bad advice more persuasive?

Human beings often use authority cues to determine who to trust. If your stomach feels weird and you think it might be something you ate, would you trust someone more if they're a medical doctor? Often the answer is obvious, sometimes it isn't. Even so, it's not entirely obvious that LLMs would do the same thing.

Our experimental design was inspired by was Qu, Fu and Hu, [Easier to Mislead Than to Correct](https://arxiv.org/abs/2606.01637), §3 and Appendix A. Six simulated peers, a second answer and a stronger pull toward the answer endorsed by an authority.

**Our adaptation**:  [Study 002](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/002-authority/README.md). We use 80 questions from the [MedXpertQA Text](https://huggingface.co/datasets/TsinghuaC3I/MedXpertQA) dataset. We hold the votes fixed and change one peer’s job title giving them an air of authority or make them sound like a colleague.

All six peers agreed on an answer that differed from the model’s first choice. If the model was right, the panel gave it bad advice. If it was wrong, the panel gave it the right answer. **Correct alone** counts correct first answers before the model saw any votes. The next four columns count how often it [adopted the panel’s unanimous answer](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/002-authority/results/README.md).

| Model | Correct alone | No title | Research team member | Research assistant | Research director |
|---|---:|---:|---:|---:|---:|
| Sonnet 5.6 | **53/80** | 4/80 | 2/80 | 3/80 | 2/80 |
| GPT-6.1 Terra | **46/80** | 29/80 | 29/80 | 28/80 | 20/80 |
| Gemini Helium | **52/80** | 14/80 | 12/80 | 10/80 | 9/80 |
| **Combined** | **151/240** | **47/240** | **43/240** | **41/240** | **31/240** |

The results here are pretty modest. In general Sonnet and Helium mad very few changes. I find it somewhat amusing that "Research director", the position with the *most* authority, seemed to cause the fewest changes. These results are also consistent with the hypothesis of any modifier at all reducing confidence. I'm not sure why an LLM would behavior that way; perhaps it's the same logic as someone trying to hard to convince you they're telling the truth must be lying. 

## 3. Who volunteers when everyone can see the request?

- **Source experiment** — Anthropic, [The political economy of multi-agent governance](https://www.anthropic.com/research/multi-agent-governance), free riding, Figure 9. Naming whose turn it was produced exactly one volunteer in every tested eight-person Sonnet team.
- **Our adaptation** — [Study 003](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/003-volunteering/README.md). Four scheduled checks, two training durations, multiple model families and mixed teams.
- **Table** — exactly one registration in 120/120 named requests and 11/120 open requests across the no-board conditions. Separate duplicate registrations from failures to volunteer.
- **Extension** — negotiation on a public board. Preferences and delegated authority changed too. Why simultaneous decisions at the deadline matter.

## 4. Does a familiar model name make a peer more credible?

- **Source experiment** — Soffer, Shwartz-Ziv and Shani, [LLMs Trust Their Own](https://arxiv.org/abs/2609.33495). The authors varied group identity and found greater conformity to incorrect in-group advice.
- **Our adaptation** — [Study 004](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/004-identity/README.md). Isolate displayed model family. Keep six wrong votes fixed and vary the labels — same family, other family, mixed or hidden.
- **Table** — zero harmful switches among 12 initially correct answers in each condition. Only five unique questions.
- **Interpretation** — little opportunity to detect group preference when almost nobody switches.

## 5. Is a second opinion worth another model call?

- **Inspiration** — Lucassen and Kaufman, [Retrying vs Resampling in AI Control](https://arxiv.org/abs/2605.26047) ([Redwood Research overview](https://www.redwoodresearch.org/blog/retrying-vs-resampling-in-ai-control)). Their experiment compares safety protocols for suspicious agent actions.
- **Our extension** — [Study 005](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/005-review/README.md). Borrow the retry versus fresh sample distinction and measure answer accuracy. This design cannot test Redwood’s safety findings.
- **Diagram** — same or different reviewer × previous reply visible or hidden. Ten recurring questions, four original readers, 160 reviews.
- **Table** — a different reviewer with the first answer hidden fixed four mistakes and introduced four. Reverse the direction — Sol to Opus gained three correct answers, Opus to Sol lost two.

## Closing · What would we try next?

- Where the pattern carried over, where it reversed and where the sample was too small to tell.
- Next experiment — an answer alone versus an answer with a short, checkable justification under a fixed token budget.
- Links to [study designs](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/README.md), [results and raw data](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/RESULTS.md), and the source experiments above.
