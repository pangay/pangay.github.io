---
permalink: "/publication/2024-07-08-illm-tsc-rl-llm-tsc"
category: "first-author-journal"
year: 2026
venue: "IEEE Transactions on Vehicular Technology"
short_venue: "IEEE TVT"
title: "iLLM-TSC: Integration Reinforcement Learning and Large Language Model for Traffic Signal Control Policy Improvement"
authors: "Aoyu Pang, Maonan Wang, Man-On Pun, Chung Shue Chen, Xi Xiong"
doi: "10.1109/TVT.2026.3674284"
preprint: "https://arxiv.org/abs/2407.06025"
assessment: "JCR Q1 · IF 7.5"
featured: 2
project: "iLLM-TSC"
code: "https://github.com/Traffic-Alpha/iLLM-TSC"
project_order: 1
summary: "Uses a large language model to review and revise reinforcement learning decisions when communications degrade or rare traffic events fall outside the reward function."
layout: "academic"
author_profile: false
description: "Uses a large language model to review and revise reinforcement learning decisions when communications degrade or rare traffic events fall outside the reward function."
project_description: "LLM-based decision checks for reinforcement learning traffic controllers under packet loss, observation delays, and rare events."
abstract: >
  Urban congestion remains a critical challenge, with traffic signal control (TSC) emerging as a potent solution.
  TSC is often modeled as a Markov Decision Process problem and then solved using reinforcement learning (RL), which has proven effective.
  However, existing RL-based TSC systems often overlook imperfect observations caused by degraded communication, such as packet loss, delays, and noise,
  as well as rare real-life events not included in the reward function, such as unconsidered emergency vehicles.
  To address these limitations, we introduce a novel integration framework that combines a large language model (LLM) with RL.
  This framework is designed to manage overlooked elements in the reward function and gaps in state information, thereby enhancing the policies of RL agents.
  In our approach, RL initially makes decisions based on observed data. Subsequently, LLMs evaluate these decisions to verify their reasonableness.
  If a decision is found to be unreasonable, it is adjusted accordingly.
  Additionally, this integration approach can be seamlessly integrated with existing RL-based TSC systems without necessitating modifications.
  Extensive testing confirms that our approach reduces the average waiting time in degraded communication conditions compared to traditional RL methods,
  underscoring its potential to advance practical RL applications in intelligent transportation systems.
---

{% include academic-paper-detail.html %}
