# AI Fluency: Framework and foundations

**Course by:** Anthropic · **Lessons:** 14 · **Type:** concepts and reflection

[← Back to the index](README.md)

## In one paragraph

AI fluency is the ability to work with AI in a way that is effective, efficient, ethical and safe. It isn't about collecting prompts. The course organizes it into four skills, the **4Ds**, which don't depend on a specific tool and so stay useful as models change.

## Three ways of working with AI

| Mode | Who does what | Good for |
|---|---|---|
| **Automation** | I define the task and the AI executes it | Clear outcomes, such as a summary or a draft |
| **Augmentation** | We work on it together | Open problems, such as an architecture decision |
| **Agency** | I set up the AI to act on its own, within the behavior I defined | Ongoing work, such as sorting incoming messages |

None is better than the others, and one project can use all three.

## How generative AI works, in short

- It **creates** content, while traditional AI mostly classifies or predicts.
- Three things made it possible: the transformer architecture, huge amounts of data, and computing power.
- **Pre-training** teaches the model patterns by predicting what comes next. **Fine-tuning** teaches it to follow instructions.
- The **context window** is its working memory. What isn't there doesn't exist for the model, unless it has a tool to fetch it.
- Main limits: knowledge cutoff, hallucinations, context size and complex reasoning.

## The 4Ds

### 1. Delegation: what should AI do?

- **Problem awareness:** know the goal and the work involved before opening a chat.
- **Platform awareness:** know what each AI system does well and badly.
- **Task delegation:** split the work so each side does what it is best at.

The goal is not to automate everything. It's to find the best split.

### 2. Description: how do I ask?

- **Product:** what I want, including format, audience and level of detail.
- **Process:** how the AI should approach it.
- **Performance:** how it should behave with me, for example brief or detailed, supportive or critical.

Six prompting techniques support this:

1. Give context.
2. Show examples.
3. Set constraints.
4. Break complex work into steps.
5. Ask it to think before answering.
6. Define a role or tone.

One extra: ask the AI to improve the prompt itself.

### 3. Discernment: is the result good?

- **Product:** is it accurate, coherent and relevant?
- **Process:** does the reasoning hold, or did it skip something?
- **Performance:** is the way it's working with me helping?

Discernment depends on knowing the subject. The less I know about a topic, the more I need outside sources to check the answer.

### 4. Diligence: can I stand behind it?

- **Creation:** choose the system carefully, and think about which data I share with it.
- **Transparency:** be honest about AI's role with the people who need to know.
- **Deployment:** verify what I publish and take responsibility for it.

## The loop that matters most

```
describe  ->  evaluate  ->  refine  ->  describe again
```

Description and Discernment are two halves of the same cycle. A weak first answer is usually a sign to improve the description, not to give up.

## Quick checklist

- [ ] Do I know what a good result looks like?
- [ ] Should AI do this, help with this, or stay out of it?
- [ ] Did I give context, format and constraints?
- [ ] Did I check facts and reasoning, not only the writing?
- [ ] Is there sensitive data in what I shared?
- [ ] Would I sign my name under this?
