---
layout: post
title: 'A Brief Discussion: Is the Turing Test Really Useful for AI?'
subtitle: A Brief Chat About How AI Intelligence Is Tested Today
date: 2024-11-16T00:00:00.000Z
author: Byolio
header-img: img/post-bg-TuringTest.png
catalog: true
tags:
  - 浅谈
  - AI
  - 图灵测试
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/11/16/TuringTest/
---

> 🌐 [中文](https://www.byolio.blog/2024/11/16/TuringTest/) | [English](https://www.byolio.blog/en/2024/11/16/TuringTest/)

> This article aims to discuss some of the currently well-known AI intelligence testing approaches

## Introduction
The father of computer science `艾伦·图灵` (Alan Turing) published a landmark paper in the field of artificial intelligence in 1950: `Computing Machinery and Intelligence`, in which he raised a revolutionary question: `Can machines think?`, and also proposed a test method: the `图灵测试` (Turing test), which is what we know best. However, with the arrival of the AI wave, whether the Turing test is still effective has become a widely debated topic.
## The Turing Test
The `图灵测试` is usually set up as follows: a human evaluator converses with a human and a machine, and the evaluator's task is to determine which is the machine and which is the human. If the evaluator cannot correctly distinguish them, or the probability of misjudgment is very high, then the machine is considered to have passed the `图灵测试`. \
The advantage of this test is that it cleverly transforms the complex and difficult-to-judge question of whether a machine can possess consciousness, emotion, or thinking ability into judging whether it can successfully imitate a human; therefore, many people call it an imitation game.

## Limitations of the Turing Test
As a behavioral imitation game, the Turing test inevitably becomes a `行为主义` benchmark for judging and understanding things, but it inevitably conflicts with `认知主义`. Cognitivists believe that external `行为表现` cannot replace the more important internal `认知`; external behavioral performance alone cannot determine that a machine possesses intelligence, and they used the famous `中文房间` to refute it. \
In addition, `评审员数量`, `评审员误判的阈值`, `问题类型`, `测试时间和环境`, `评审员的背景与能力`, etc. have no precise conclusions, which affects the results of the Turing test; in particular, `评审员是否日常使用ai` has a huge impact on experimental results. \
Moreover, the Turing test focuses on how to simulate humans—in other words, how to deceive humans. Deliberately answering questions incorrectly or saying “I don't know” as a goal is itself meaningless, because the purpose of artificial intelligence should be to improve productivity and liberate people from heavy physical labor.

## The Chinese Room
Among experiments opposing the Turing test, the most famous is `约翰·希尔勒`'s `中文房间实验`. \
Searle imagined himself locked in a closed room, not understanding Chinese, but with a detailed rulebook at hand. Someone passes in a slip of paper with a question written in Chinese through a window; he only needs to combine these characters into a suitable answer according to the rules in the manual, and then pass the answer out. \
The Chinese Room experiment highlights several key limitations of the Turing test:
1. Syntax vs. semantics: The result of the Turing test depends on external behavior (grammatically correct output), while the Chinese Room experiment emphasizes the importance of semantic understanding—merely generating the correct answer is not equivalent to true understanding. 
2. Imitation rather than intelligence: If a machine's goal is only to imitate human behavior, it may be good at pretending, but it does not necessarily possess cognitive ability. For example, modern large language models can simulate conversation, but their understanding ability is questioned. 
3. Lack of consciousness and cognition: Searle pointed out that even if a system can pass the Turing test, it may still have no “consciousness” or “cognition,” because it is only executing rules rather than thinking. 

Although there are many people who agree and disagree with `约翰·希尔勒`, he did indeed provide new ideas for testing internal machine cognition. 

## LLM
Anyone who understands the principles of large language models (LLM) knows that they are essentially a `黑盒实验`, answering human questions based on pattern statistics and statistical prediction; their hallucinated outputs themselves show that they lack true knowledge understanding and reasoning ability. Therefore, in last year's `nature` article `ChatGPT broke the Turing test — the race is on for new ways to assess AI` ([link](https://www.nature.com/articles/d41586-023-02361-7)), although it showed that `chatgpt-4` successfully passed the Turing test, people still doubt whether it possesses intelligence.

## Test Set Methods
Because the Turing test has obvious limitations in the above aspects, people came up with the method of using test sets to measure `ai智能性`, that is, using different test sets containing various types of questions, testing their accuracy, and scoring to quantify the model. This method evaluates AI capabilities from different angles by constructing diverse test sets. \
But this approach still has obvious shortcomings. First, a model's ability to answer questions is not completely equal to its generalization ability. Second, a model being strong in certain specific areas does not mean it is general-purpose. In addition, a model's training data also affects its answer scores: the more it has been trained in an area, the more accurate its answers are. These reasons make the results difficult to be representative.

## ARC-AGI Test
In 2019, `François Chollet` proposed `ARC` (Abstraction and Reasoning Corpus) to evaluate the capabilities of general artificial intelligence. `ARC` is a novel testing method focused on measuring a machine's abstract reasoning and induction abilities.
An example is shown in the figure:
![ARC-AGI](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/ARC-AGI.png)
[ARC-AGI Github Link](https://github.com/fchollet/ARC-AGI?tab=readme-ov-file) \
AI must find, from the first three groups of data, the rule for which red segment it should return that is different from the other red segments, so that it can correctly return the red segment in the corresponding image. Because this requires AI to judge the internal abstract logic of images, this method requires AI to have a certain generalization ability, and therefore can be used as a representative test approach for judging whether this AI has intelligence.

## Conclusion
AI testing, from the early Turing test to modern test set evaluation and then to the `ARC-AGI` test method, has continuously explored how to scientifically measure the true capabilities of machine intelligence. In future intelligence evaluation methods, it is even more necessary to take into account the model's generalization ability, depth of cognition, and adaptability, so as to truly reveal AI's potential in complex environments and drive it toward true general intelligence.
