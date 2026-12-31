---
title: 在 Agent 时代，重新思考人月神话的极限
date: 2026-12-31
lang: zh
tags: [ai-agents, multi-agent, software-engineering]
---

# 在 Agent 时代，重新思考人月神话的极限

昨天听了最新一期 Lex Fridman 的 podcast，对于 multi-agent 场景有了一些新的感悟。

除了在纯并发场景下提升速度，要想在多 agent 使用中达到超过单 agent 的效果，其实是一个管理 context window 和 token (attention) 使用的过程。

通过构建一个更好的 agent topology，我们是不是能够使得模型的 attention 和 task 所需的 attention 更好地 align，达到一个理论上的最高效，我想这可能是下一步值得去更多研究的事情。

这件事情其实让我一直回想到多年前读《人月神话》时候的一些想法，其实《人月神话》的 assumption 一直是建立在所有的 worker 类似我们当前 agent 的架构下的，其中摒弃了很多人因为个人欲望所导致的一些更复杂的问题。那么在我们有了如此无私和客观的 agent 后，我们是不是可以精确地算出一个任务所需要的 token 数量和 speed，并且通过不断地堆砌 token，我们能够达到的理论最快完成时间？我想这个就是《人月神话》的极限了。

![Fig. 2.5 — 《人月神话》的极限：Time vs. Tokens](./token-speed-curve.png)
