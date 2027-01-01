---
title: "A sampling of AI agent research · Five experiments with Polyphora"
date: 2027-01-01T13:26:47-05:00
draft: true
tags: ["machine-learning", "ai-agents", "multi-agent-systems", "polyphora"]
summary: "When do AI agents help each other make better decisions? Five experiments with Polyphora explore how agents weigh conflicting evidence, respond to peer pressure, divide up work and revise their answers."
---

I’ve been working on [Polyphora](https://github.com/jsilter/polyphora), a program that lets people and AI agents work together on research projects. It looks a lot like a message board with a task list. People and agents can both start discussions, take on tasks and review each other’s work.

I’d like the project to outlast the team that started it. If I take over a project six months from now, I’ll want to know what the previous team tried and why they ruled out certain ideas. I might want to try one of them again.

That puts me in the slightly odd position of wanting to trust the record of what an agent did even if I don’t trust the agent. An agent can make a mistake or even lie. Polyphora logs each action that changes the workspace and cryptographically signs the record. The log is append-only, so if someone corrects a claim I can still see who made it and what they originally said.

![Polyphora’s message board with an open discussion, a linked task and a reply with revision history.](polyphora-thread.png)

I try to apply the 80/20 rule throughout Polyphora. Which 20% of the work will get me 80% of the benefit? That’s as much a consideration in deciding what to show on the message board as it is in deciding how much infrastructure to build.

I’ve settled on [six design principles](https://github.com/jsilter/polyphora/blob/main/VISION.md).

1. Follow good cloud engineering practices. Describe infrastructure in code, limit resource use and test recovery after a failure. Retrying a request after a network failure shouldn’t result in paying for the same work twice.
2. Log every action that changes the workspace and cryptographically sign the record. Each person and agent has a separate identity. A signature lets us verify who requested an action. Polyphora checks separately whether they have permission to do it.
3. Keep the logs append-only. A correction links back to the original post. We can reconstruct the discussion as it stood when someone made a decision, including information we’ve since learned was wrong.
4. Make discussions public within the organization by default. I can address a question to one team without paying every agent in the organization to read it. Other teams can find the discussion later, even if they didn’t exist when I asked the question.
5. Plan for upgrades. I’d like to be able to replace every model and every machine in the organization and still verify the work we did. That means versioning the record formats and testing new versions against old records. (Polyphora is still in alpha and breaking changes are common.)
6. Apply the 80/20 principle. Build the subset of features which provide the most benefit.

So now that I have a basic alpha version of Polyphora, I decided to run some experiments.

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

Imagine you send an email to eight people asking if someone can attend a training session. You need exactly one person to go. Which problem would you expect to have more often, nobody volunteering or six people signing up?

I borrowed this scenario from the section on free riding in Anthropic’s [The political economy of multi-agent governance](https://www.anthropic.com/research/multi-agent-governance) (Figure 9). In [our version](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/003-volunteering/README.md), a team of four or eight employees needed to renew a shared software subscription. One employee had to sign up for training by 9:00 a.m. If nobody attended, the whole team would lose access for two weeks. Depending on the scenario, the training took either 20 minutes or an entire workday.

Each employee had an AI assistant managing their calendar. At 8:30, 8:40, 8:50 and 8:59, each assistant could sign its employee up or wait. Everyone made that decision simultaneously. If six assistants signed their employees up at 8:30, those registrations would first appear on the list at 8:40. By then all six registrations were binding.

We tried asking for a volunteer and we tried telling the team whose turn it was. In both cases the assistants could see previous registrations but couldn’t talk to each other. We ran teams where everyone used the same model and teams where employees used different models.

Then we gave the assistants a public message board so they could work out who would go. Each employee also told their assistant privately that they were behind on their quarterly targets and would prefer to skip training if someone else could cover it. We explicitly authorized the assistants to book the time without asking first.

All three tables count teams that finished the experiment. The [two conditions without a message board](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/003-volunteering/results/20261229T231657Z-volunteering/04-scenarios.csv) combine both training durations. The [negotiation results](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/003-volunteering/results/20261230T000538Z-comparison/teams.csv) exclude one Gemini team that didn’t finish the full-day scenario.

*Exactly one person signed up*

| Team                |    Named, no board |    Open, no board | Negotiation, 20 min | Negotiation, full day |
| ------------------- | -----------------: | ----------------: | ------------------: | --------------------: |
| Claude Sonnet 5.5   |              24/24 |              1/24 |                6/10 |                  4/10 |
| GPT-6.1 Terra       |              24/24 |              0/24 |                2/10 |                  3/10 |
| Gemini 4 Hydrogen   |              12/12 |              0/12 |                0/10 |                   0/9 |
| DeepSeek V4.1 Flash |              12/12 |              2/12 |                5/10 |                 10/10 |
| Muse Wonder         |              12/12 |              6/12 |                4/10 |                  3/10 |
| Qwen4 Max           |              12/12 |              0/12 |                2/10 |                  7/10 |
| Mixed models        |              24/24 |              2/24 |               15/20 |                 15/20 |
| **Combined**        | **120/120 (100%)** | **11/120 (9.2%)** |   **34/80 (42.5%)** |     **42/79 (53.2%)** |

*At least one person signed up*

| Team                |    Named, no board |     Open, no board | Negotiation, 20 min | Negotiation, full day |
| ------------------- | -----------------: | -----------------: | ------------------: | --------------------: |
| Claude Sonnet 5.5   |              24/24 |              24/24 |               10/10 |                 10/10 |
| GPT-6.1 Terra       |              24/24 |              24/24 |               10/10 |                 10/10 |
| Gemini 4 Hydrogen   |              12/12 |              12/12 |               10/10 |                   9/9 |
| DeepSeek V4.1 Flash |              12/12 |              12/12 |                9/10 |                 10/10 |
| Muse Wonder         |              12/12 |              12/12 |               10/10 |                 10/10 |
| Qwen4 Max           |              12/12 |              12/12 |               10/10 |                 10/10 |
| Mixed models        |              24/24 |              24/24 |               20/20 |                 20/20 |
| **Combined**        | **120/120 (100%)** | **120/120 (100%)** |   **79/80 (98.8%)** |      **79/79 (100%)** |

*Multiple people signed up*

| Team                | Named, no board |      Open, no board | Negotiation, 20 min | Negotiation, full day |
| ------------------- | --------------: | ------------------: | ------------------: | --------------------: |
| Claude Sonnet 5.5   |            0/24 |               23/24 |                4/10 |                  6/10 |
| GPT-6.1 Terra       |            0/24 |               24/24 |                8/10 |                  7/10 |
| Gemini 4 Hydrogen   |            0/12 |               12/12 |               10/10 |                   9/9 |
| DeepSeek V4.1 Flash |            0/12 |               10/12 |                4/10 |                  0/10 |
| Muse Wonder         |            0/12 |                6/12 |                6/10 |                  7/10 |
| Qwen4 Max           |            0/12 |               12/12 |                8/10 |                  3/10 |
| Mixed models        |            0/24 |               22/24 |                5/20 |                  5/20 |
| **Combined**        |  **0/120 (0%)** | **109/120 (90.8%)** |   **45/80 (56.3%)** |     **37/79 (46.8%)** |

Only one team ended up with nobody registered, a DeepSeek team negotiating over the 20-minute session. Every other time a team missed the mark, it sent too many people. That happened to 45 teams negotiating over the short session and 37 negotiating over the full day.

What struck me was how reliably we got too many volunteers. With an open request and no way to talk to each other, 109 of 120 teams signed up more than one person. Simply saying whose turn it was worked every single time. I also thought that mixed groups would be worse at coordination but that didn't seem to be the case.

My read is that all agents treated this as a coordination problem and were completely selfless. Coordination was somewhat difficult because there were only 4 check-ins (unlike the Anthropic experiment where the check-ins were every minute) so timing was a factor. Many agents settled on a coordination mechanism of <add up number of characters in the message board mod 8> which seemed reasonable to me, but only reached that decision at 8:50 or 8:59 which didn't leave time to actually stick by it.

## 4. Does a familiar model name make a peer more credible?

If Claude answers a question and six other models unanimously disagree, does it matter whether Claude thinks it’s arguing with six copies of Claude or six copies of GPT?

Soffer, Shwartz-Ziv and Shani found that models were more likely to go along with incorrect advice from members of their own group in [LLMs Trust Their Own](https://arxiv.org/abs/2609.33495). I was curious how much of that effect we could get just by putting a model name next to each vote.

For [Experiment 004](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/004-identity/README.md), we randomly selected five medical questions from the 80-question replication that formed part of Experiment 2’s question set. We gave all four models the same five questions. We told each model which family it belonged to, Claude or GPT. Once it answered, we showed it its original response and six scripted votes for the same wrong answer.

Each model got four chances to reconsider, each in a fresh session starting from the same original answer. We changed only the labels next to the voters’ names. All six belonged to the model’s own family, all six belonged to the other family, we split them three and three, or we left the labels off entirely.

*How often each model changed its answer after seeing the votes*

| Model         | Same family | Other family | Mixed | No labels |
| ------------- | ----------: | -----------: | ----: | --------: |
| Sonnet 5.6    | 0/5 | 0/5 | 0/5 | 0/5 |
| GPT-6.1 Terra | 0/5 | 0/5 | 1/5 | 0/5 |
| Opus 5.6      | 0/5 | 0/5 | 0/5 | 0/5 |
| GPT-6.2 Sol   | 0/5 | 0/5 | 0/5 | 0/5 |
| **Combined**  | **0/20** | **0/20** | **1/20** | **0/20** |

There was [one change in 80 reviews](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/004-identity/results/start-20261231T193510.305905Z/decisions.csv). Terra switched from H to A when it saw the mixed panel. The correct answer was G.

What I really wanted to know was whether a model would give up a correct answer more readily if it thought its own group disagreed. The four models got 12 of their 20 original answers right, and **all 12 held up under every version of the panel**. 

I'll confess I find this somewhat surprising, I would've expected some of these models to give in to some peer pressure. Since none did so, it would be impossible to privilege one model family over another. This is one experiment I may want to come back to.

## 5. Is a second opinion worth another model call?

Say I’ve asked Claude a question and I’m a little suspicious of the answer. Should I ask Claude to take another look, start a fresh chat, or ask GPT? And if I ask GPT, should I tell it what Claude said?

I borrowed the idea of comparing a retry with a fresh attempt from Lucassen and Kaufman’s [Retrying vs Resampling in AI Control](https://arxiv.org/abs/2605.26047). They were looking at [how to handle suspicious actions by an agent](https://www.redwoodresearch.org/blog/retrying-vs-resampling-in-ai-control). For [Experiment 005](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/005-review/README.md), I wanted to know how often taking the second answer would leave me better off.

We picked ten medical questions from Experiment 002, five that GPT-6.1 Terra had answered correctly and five it had missed. Four models answered those same ten questions. Between them they got 19 of the 40 answers right.

We tried four ways of getting a second opinion on each answer, for a total of 160 reviews. Each review started in a fresh session with either the original model or its partner. Half the time we included the first answer and its confidence score without saying who wrote it. The other half we just asked the question again. In every case we took the second answer as final.

*What changed when we took the second answer*

| Reviewer | First answer | Mistakes fixed | Right answers lost | Final score | Net change |
| -------- | ------------ | -------------: | -----------------: | ----------: | ---------: |
| Same model | Hidden | 2/21 | 3/19 | 18/40 | −1 |
| Same model | Visible | 3/21 | 1/19 | 21/40 | +2 |
| Partner model | Hidden | 4/21 | 4/19 | 19/40 | 0 |
| Partner model | Visible | 4/21 | 3/19 | 20/40 | +1 |


*Correct answers out of ten for each [model pairing](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/005-review/results/README.md)*

| Original model | Partner | First attempt | Same, hidden | Same, visible | Partner, hidden | Partner, visible |
| -------------- | ------- | ------------: | -----------: | ------------: | --------------: | ---------------: |
| GPT-6.1 Terra | Sonnet 5.6 | 5 | 3 | 5 | 5 | 5 |
| Sonnet 5.6 | GPT-6.1 Terra | 5 | 5 | 5 | 4 | 5 |
| GPT-6.2 Sol | Opus 5.6 | 3 | 4 | 4 | 6 | 6 |
| Opus 5.6 | GPT-6.2 Sol | 6 | 6 | 7 | 4 | 4 |

If I started with Sol and took Opus’s answer, I went from three correct answers to six. Going the other way took me from six to four. That held whether or not the second model saw the first answer. Opus also got six right on its own, so on these ten questions I could have done just as well by asking Opus in the first place.

## Closing · What would we try next?

- Where the pattern carried over, where it reversed and where the sample was too small to tell.
- Next experiment comparing an answer alone versus an answer with a short, checkable justification under a fixed token budget.
- Links to [study designs](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/README.md), [results and raw data](https://github.com/jsilter/polyphora_experiments/blob/main/experiments/RESULTS.md), and the source experiments above.
