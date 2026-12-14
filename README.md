<p align="center">
    <img alt="LLM Internals" src="https://github.com/amitshekhariitbhu/llm-internals/blob/main/assets/banner.png">
</p>

# LLM Internals

**Learn LLM internals step by step - from tokenization to attention to inference optimization.**

---

Prepared and maintained by the **Founder** of Outcome School: [Amit Shekhar](https://x.com/amitiitbhu)

---

**Note: This series will continue to grow as I write more blogs and create more videos on new topics. Keep learning.**

---

## Large Language Models (LLMs)

Before diving into the internals of an LLM, it’s a good idea to first understand what an LLM actually is.

In this video, we will cover the following:

* LLM
* RAG
* MCP
* Agent
* Fine-tuning
* Quantization

Let's get started: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

---

## How does an LLM work?

In this blog, we will learn about how an LLM works. We will also see how text is turned into tokens and embeddings, how the Transformer and attention work, how an LLM generates an answer word by word, how it is trained, what the context window and hallucination are, and where it is used in the real world.

We will cover the following:

* What is an LLM?
* What does it really do? (Predicting the next word)
* How a computer turns words into numbers (Tokens)
* How a token becomes meaning (Embeddings)
* The Transformer
* Attention
* How an LLM generates a full answer, word by word
* How an LLM is trained
* Pretraining and Fine-tuning
* The Context Window
* Why an LLM sometimes makes things up (Hallucination)
* Real-World Applications

Let's get started: [How does an LLM work?](https://outcomeschool.com/blog/large-language-model-llm)

---

## Tokenization in Large Language Models (LLMs)

In this video, we will learn about Tokenization and why they are essential for Large Language Models.

Let's get started: [Tokenization in Large Language Models (LLMs)](https://www.youtube.com/watch?v=sK2s9I84EVI)

---

## Tokenization in LLMs

In this blog, we will learn about Tokenization in LLMs, the very first step that turns our text into numbers before a Large Language Model can process it. We will also see what a token is, the three approaches to break text into tokens, how BPE works, how tokens are decoded back to text, and how tokenization affects LLMs in practice.

We will cover the following:

* What is Tokenization?
* Why do we need Tokenization?
* What is a Token?
* Approach 1: Character-level Tokenization
* Approach 2: Word-level Tokenization
* Approach 3: Subword-level Tokenization
* How does Byte Pair Encoding (BPE) work?
* Vocabulary and Token IDs
* Decoding: From Tokens back to Text
* Tokenization in action with code
* Special Tokens
* How Tokenization affects LLMs in practice
* Where it works well and where it fails

Let's get started: [Tokenization in LLMs](https://outcomeschool.com/blog/tokenization-in-llms)

---


## Byte Pair Encoding in LLMs

In this blog, we will learn about BPE (Byte Pair Encoding) - the tokenization algorithm used by most modern Large Language Models (LLMs) to break text into smaller pieces before processing it.

We will understand what BPE is, why it is needed, and how it works step by step with a simple example.

We will cover the following:

* What is Tokenization?
* The Problem: How to Break Text into Tokens?
* What is BPE (Byte Pair Encoding)?
* How BPE Works: Step by Step
* How BPE Tokenizes New Text
* Why BPE is Used in Modern LLMs

Let's get started: [Byte Pair Encoding in LLMs](https://outcomeschool.com/blog/bpe-in-llms)

---

## Stop Tokens in LLMs

In this blog, we will learn about Stop Tokens in LLMs, the special tokens that tell a Large Language Model when to stop generating text. We will also see how an LLM generates text one token at a time, why it needs to stop, how the model learns to produce a Stop Token, how a Stop Token differs from a Stop Sequence, and how chat models use Stop Tokens to end their turn.

We will cover the following:

* What is a Token?
* How does an LLM generate text?
* Why does an LLM need to stop?
* What is a Stop Token?
* How does the model learn to produce a Stop Token?
* Stop Token vs Stop Sequence
* What happens if the model never stops?
* Stop Tokens in Chat Models
* Common mistakes with Stop Tokens

Let's get started: [Stop Tokens in LLMs](https://outcomeschool.com/blog/stop-tokens-in-llms)

---

## Math behind Attention - Q, K, and V

In this blog, we will learn about the math behind Attention: Query(Q), Key(K), and Value(V) with a step-by-step numeric example.

We will cover the following:

* The Attention Formula
* Setting Up: From Words to Vectors
* Creating Q, K, and V Matrices
* Computing Attention Scores (Q x K^T)
* Scaling the Scores
* Applying Softmax
* Computing the Final Output (Attention Weights x V)
* Putting It All Together

Let's get started: [Math behind Attention - Q, K, and V](https://outcomeschool.com/blog/math-behind-attention-qkv)

---

## Math behind √dₖ Scaling Factor in Attention

In this blog, we will learn about why we scale the dot product attention by √dₖ in the Transformer architecture with a step-by-step numeric example.

We will cover the following:

* The Attention Formula (Quick Recap)
* What Happens Without Scaling?
* Why Do Dot Products Grow with dₖ?
* Understanding Variance of the Dot Product
* Proving It Step by Step: Variance of the Dot Product is dₖ
* What Large Dot Products Do to Softmax
* Why √dₖ is the Right Scaling Factor
* Seeing It with Real Numbers
* Putting It All Together

Let's get started: [Math behind √dₖ Scaling Factor in Attention](https://outcomeschool.com/blog/scaling-dot-product-attention)

---

## Causal Masking in Attention

In this blog, we will learn about causal masking in attention.

We will start with the introduction of causal masking, understand the problem of seeing future tokens through an example, and then walk through its implementation to see how masked attention prevents the model from accessing future tokens.

We will cover the following:

* Without Causal Masking
* With Causal Masking
* Implementation of Causal Masking
* The Causal Mask Matrix

Let's get started: [Causal Masking in Attention](https://outcomeschool.com/blog/causal-masking-in-attention)

---

## Math Behind Backpropagation

In this blog, we will learn about the math behind backpropagation in neural networks.

Backpropagation is the core algorithm that allows neural networks to learn from their mistakes. Without it, training neural networks efficiently would not be possible. Understanding the math behind it gives us a deeper understanding of how neural networks actually learn. Do not worry, we will learn about each concept step by step so that everything is clear.

We will cover the following:

* What is backpropagation?
* The chain rule of calculus
* Forward pass
* Loss calculation
* Backward pass (backpropagation)
* Step-by-step numeric example
* Weight update using gradient descent
* Backpropagation in Python

Let's get started: [Math Behind Backpropagation](https://outcomeschool.com/blog/math-behind-backpropagation)

---

## Math Behind Cross-Entropy Loss

In this blog, we will learn about the math behind Cross-Entropy Loss with a step-by-step numeric example.

When we train a classification model in machine learning, the model predicts probabilities for each class. For example, given an image, the model outputs something like: "I am 70% sure this is a cat, 20% sure it is a dog, and 10% sure it is a rabbit." To train the model, we need a way to measure how wrong these predictions are compared to the true answer. This is exactly what Cross-Entropy Loss does. It is the most widely used loss function in classification tasks, and it powers the training of almost every modern AI model, including GPT, BERT, and image classifiers.

We will cover the following:

* The Big Picture
* What is Cross-Entropy
* The Cross-Entropy Loss Formula
* Why We Take the Negative Log
* Binary Cross-Entropy Loss
* Categorical Cross-Entropy Loss
* Step-by-Step Numeric Example
* Cross-Entropy Loss for Language Models
* The Gradient of Cross-Entropy Loss
* Quick Summary

Let's get started: [Math Behind Cross-Entropy Loss](https://outcomeschool.com/blog/math-behind-cross-entropy-loss)

---

## What are Log Probabilities (Logprobs) in LLMs?

In this blog, we will learn about Log Probabilities (Logprobs) in LLMs, the log of the probability that the model gives to each token it can write next. They tell us how sure the LLM was about every token it picked.

We will cover the following:

* How an LLM picks the next token
* What is a log?
* What are Log Probabilities (Logprobs)?
* Why do we use logprobs?
* Probability of a full sentence
* Top logprobs
* Where are logprobs used?

Let's get started: [What are Log Probabilities (Logprobs) in LLMs?](https://outcomeschool.com/blog/logprobs-in-llms)

---

## How does Constrained Decoding work?

In this blog, we will learn about how Constrained Decoding works, a way of forcing an LLM to only pick tokens that follow a fixed set of rules, like a valid JSON format. We will also see how a mask blocks the wrong tokens at every step and how rules like JSON and regex are turned into a small state machine.

We will cover the following:

* What is decoding in an LLM?
* The problem: LLMs do not always follow the format
* What is Constrained Decoding?
* The core idea: masking the wrong tokens
* A step-by-step example
* How do the rules become a state machine?
* Constrained Decoding for JSON
* The tricky part: tokens are not characters
* Constrained Decoding in code
* Constrained Decoding vs asking in the prompt
* Where it works well and where it fails

Let's get started: [How does Constrained Decoding work?](https://outcomeschool.com/blog/constrained-decoding)

---

## Decoding Transformer Architecture

In this blog, we will learn about the Transformer architecture by decoding it piece by piece - understanding what each component does, how they work together, and why this architecture powers every modern Large Language Model (LLM).

We will cover the following:

* Why the Transformer was needed
* The two halves of the architecture
* Tokenization, Embedding, and Positional Encoding
* The Attention Mechanism and Multi-Head Attention
* Feed-Forward Networks, Residual Connections, and Layer Normalization
* How the Encoder and Decoder work
* How data flows through the entire architecture
* The three variants of the Transformer
* Why the Transformer is so powerful

Let's get started: [Decoding Transformer Architecture](https://outcomeschool.com/blog/decoding-transformer-architecture)

---

## Feed-Forward Networks in LLMs

In this blog, we will learn about Feed-Forward Networks in LLMs - understanding what they are, how they work inside the Transformer architecture, why every Transformer layer needs one, and what role they play in making Large Language Models so powerful.

We will cover the following:

* What is a Feed-Forward Network?
* Understanding Feed-Forward Networks with a Real-World Analogy
* Where Does the Feed-Forward Network Sit in a Transformer?
* How Does a Feed-Forward Network Work - Step by Step
* The Expand-then-Contract Pattern
* Why Does the FFN Expand and Then Contract?
* ReLU and Activation Functions
* What Does the Feed-Forward Network Actually Learn?
* How Much of the Model is the Feed-Forward Network?
* Feed-Forward Networks in Mixture of Experts
* Why Feed-Forward Networks Are So Important

Let's get started: [Feed-Forward Networks in LLMs](https://outcomeschool.com/blog/feed-forward-networks-in-llms)

---

## How does SwiGLU work?

In this blog, we will learn about how SwiGLU works. We will also see where it sits inside a Transformer, what an activation function is, how ReLU, Sigmoid, and Swish work, what a gate and a Gated Linear Unit are, how they join together to make SwiGLU, and why models like LLaMA use it.

We will cover the following:

* Where does SwiGLU live inside an LLM?
* What is a feed-forward network?
* What is an activation function?
* What is ReLU?
* What is Sigmoid?
* What is Swish?
* What is a gate?
* What is a Gated Linear Unit (GLU)?
* Putting it together: SwiGLU = Swish + GLU
* A step-by-step example with numbers
* SwiGLU in code
* Why does SwiGLU work better?
* ReLU vs GELU vs SwiGLU

Let's get started: [How does SwiGLU work?](https://outcomeschool.com/blog/swiglu)

---

## Batch Normalization vs Layer Normalization

In this blog, we are going to learn about Batch Normalization vs Layer Normalization. We will also see how Batch Normalization and Layer Normalization differ from each other and when to use which one.

We will cover the following:

- What is Normalization?
- Why do we need Normalization?
- What is Batch Normalization?
- What is Layer Normalization?
- Batch Normalization vs Layer Normalization
- When to use which one?

Let's get started: [Batch Normalization vs Layer Normalization](https://outcomeschool.com/blog/batch-normalization-vs-layer-normalization)

---

## KV Cache in LLMs

In this blog, we will learn about KV Cache - where K stands for Key and V stands for Value - and why it is used in Large Language Models (LLMs) to speed up text generation.

We will start with how LLMs generate text one token at a time, understand the role of Key, Value, and Query inside the model, see the problem of repeated computation through an example, and then walk through how KV Cache solves this problem by storing and reusing past results.

We will cover the following:

* How LLMs Generate Text
* What Happens Inside the Model
* The Problem: Repeated Computation
* The Solution: KV Cache
* Why Only Key and Value Are Cached, Not Query
* How Much Faster Does It Get
* The Trade-Off: Speed vs Memory

Let's get started: [KV Cache in LLMs](https://outcomeschool.com/blog/kv-cache-in-llms)

---

## Paged Attention in LLMs

In this blog, we will learn about Paged Attention, a technique that solves the memory waste problem of KV Cache, allowing LLMs to serve many more users at the same time.

We will start with a quick recap of KV Cache, understand the memory problem it creates, see how traditional memory allocation wastes space through an example, and then walk through how Paged Attention solves this problem by borrowing an idea from how computers manage memory.

We will cover the following:

* Quick Recap: KV Cache
* The Problem: Memory Waste in KV Cache
* What is Paged Attention?
* How Paged Attention Works
* Why Paged Attention Is So Effective
* Memory Sharing Across Requests

Let's get started: [Paged Attention in LLMs](https://outcomeschool.com/blog/paged-attention-in-llms)

---

## Decoding Flash Attention in LLMs

In this blog, we will learn about Flash Attention by decoding it piece by piece - understanding why standard attention is slow, what makes Flash Attention fast, how it uses GPU memory cleverly, and why it is used in almost every modern Large Language Model (LLM).

We will cover the following:

* A quick recap of standard attention
* Why standard attention is slow
* How GPU memory actually works (HBM vs SRAM)
* The core idea behind Flash Attention
* Tiling: breaking the work into small blocks
* Online softmax: computing softmax without the full matrix
* Recomputation in the backward pass
* Flash Attention 2
* Flash Attention 3
* Advantages and impact of Flash Attention

Let's get started: [Decoding Flash Attention in LLMs](https://outcomeschool.com/blog/decoding-flash-attention)

---

## Speculative Decoding

In this blog, we will learn about Speculative Decoding - what it is, why LLM generation is slow without it, how a small draft model and a big target model work together to produce tokens faster, the rejection sampling math that guarantees no quality loss, real numbers showing the 2x to 3x speedup, where it is used in production, and the trade-offs to watch out for.

We will cover the following:

* What problem does Speculative Decoding solve?
* The Big Picture
* Why is LLM generation slow?
* The core idea behind Speculative Decoding
* Step-by-step walkthrough
* The verification step
* Real numbers and speedup
* Where it is used
* Trade-offs
* Quick Summary

Let's get started: [Speculative Decoding](https://outcomeschool.com/blog/speculative-decoding)

---

## Decoding Medusa

In this blog, we will learn about Medusa, a simple way to make a language model generate text 2 to 3 times faster by giving it several extra heads that guess multiple future tokens at once.

We will cover the following:

* What is Medusa
* Why text generation is slow
* A quick recap of speculative decoding
* The problem with needing a draft model
* The big idea: many heads on one model
* How tree attention checks many guesses at once
* The math behind the speedup with small numbers
* The results
* How Medusa lives on today
* Quick Summary

Let's get started: [Decoding Medusa](https://outcomeschool.com/blog/decoding-medusa)

---

## Decoding EAGLE

In this blog, we will learn about EAGLE, a state-of-the-art way to speed up language model generation by drafting tokens at the feature level instead of the token level.

We will cover the following:

* What is EAGLE
* A quick recap of speculative decoding
* The problem with token-level drafting
* The big idea: draft at the feature level
* Resolving the uncertainty by feeding back the token
* The math behind the speedup with small numbers
* EAGLE-2 and dynamic draft trees
* How EAGLE lives on today
* Quick Summary

Let's get started: [Decoding EAGLE](https://outcomeschool.com/blog/decoding-eagle)

---

## Multi-Token Prediction (MTP)

In this blog, we will learn about Multi-Token Prediction (MTP), a way of training an LLM to guess several upcoming tokens at each position instead of only the very next token. This gives the model a richer learning signal during training, and the extra guesses can also be used to generate text faster.

We will cover the following:

* How does a normal LLM learn?
* The problem with predicting only the next token
* What is Multi-Token Prediction?
* How does MTP work during training?
* Design 1: Parallel heads (Meta)
* Design 2: Sequential modules (DeepSeek-V3)
* How does MTP make generation faster?
* MTP in code
* Next-Token Prediction vs Multi-Token Prediction
* Where MTP works well and where it fails

Let's get started: [Multi-Token Prediction (MTP)](https://outcomeschool.com/blog/multi-token-prediction-mtp)

---

## Continuous Batching in LLMs

In this blog, we will learn about Continuous Batching, a technique that lets LLM servers handle many more users at the same time by keeping the GPU busy at every single step of generation.

We will cover the following:

* The Big Picture
* Quick Recap: How an LLM Generates Tokens
* Why Batching Matters for LLMs
* The Old Way: Static Batching
* The Problem with Static Batching
* What is Continuous Batching?
* The Ride-Share Analogy
* How Continuous Batching Works Step by Step
* A Numeric Example
* Real Numbers and Speedup
* Benefits of Continuous Batching
* A Few Important Notes
* Quick Summary

Let's get started: [Continuous Batching in LLMs](https://outcomeschool.com/blog/continuous-batching-in-llms)

---

## Prompt Caching

In this blog, we will learn about how Prompt Caching works. We will also see why we need it, how it actually works inside a large language model, and where it is used in real systems like AI assistants and agents.

We will cover the following:

* What is a prompt
* A quick recap of how an LLM reads a prompt
* What is Prompt Caching
* Why we need Prompt Caching
* The core idea behind Prompt Caching
* The exact-prefix rule
* Cache write vs cache read and TTL
* What we should put in the cache
* The benefits of Prompt Caching
* Prompt Caching in the real world

Let's get started: [How does Prompt Caching work?](https://outcomeschool.com/blog/how-does-prompt-caching-work)

---

## Prefill vs Decode: LLM Inference Optimization

In this blog, we will learn about Prefill vs Decode, the two phases of LLM inference, and how understanding them helps us optimize the speed of an LLM. We will also see how the prefill and decode phases work, how the KV cache connects them, how they differ and when to use which one based on our use case, and how we optimize each phase to make an LLM faster.

We will cover the following:

* What is LLM inference
* The two phases: Prefill and Decode
* Prefill explained in simple words
* Decode explained in simple words
* A diagram of the two phases and the KV cache flow
* The KV cache as the bridge between the two phases
* A step-by-step walkthrough of a few decode steps
* Prefill vs Decode comparison table
* Why this split matters: compute-bound vs memory-bound
* The key metrics: TTFT, TPOT, throughput, and end-to-end latency
* Optimization techniques mapped to each phase
* Conclusion

Let's get started: [Prefill vs Decode: LLM Inference Optimization](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization)

---

## Mixture of Experts Explained

In this blog, we will learn about the Mixture of Experts (MoE) architecture - understanding what experts are, how the router picks them, why MoE makes large models faster and cheaper, and why it powers many of today's most powerful Large Language Models (LLMs).

We will cover the following:

* Why Mixture of Experts was needed
* What an "expert" really means
* The router and how it picks experts
* Where MoE sits inside a Transformer
* Sparse activation and why it saves compute
* Load balancing across experts
* Advantages and challenges of MoE
* Why MoE powers many modern LLMs

Let's get started: [Mixture of Experts Explained](https://outcomeschool.com/blog/mixture-of-experts)

---

## Grouped Query Attention

In this blog, we will learn about Grouped-Query Attention (GQA) and how it differs from Multi-Head Attention (MHA). We will also learn about Multi-Query Attention (MQA) along the way and see when to use which one.

We will cover the following:

* The Big Picture
* Quick Recap: Multi-Head Attention (MHA)
* The Problem with Multi-Head Attention
* What is Multi-Query Attention (MQA)?
* What is Grouped-Query Attention (GQA)?
* How Grouped-Query Attention Works
* GQA is a Generalization of MHA and MQA
* GQA vs MHA vs MQA
* Real-World Use Cases
* A Note on Terminology
* Uptraining: Converting MHA to GQA
* Quick Summary

Let's get started: [Grouped Query Attention](https://outcomeschool.com/blog/grouped-query-attention)

---

## How does Multi-Head Latent Attention work?

In this blog, we will learn about how Multi-Head Latent Attention works. We will also see why the KV cache becomes a big memory problem, how Multi-Query and Grouped-Query Attention tried to solve it, how MLA compresses keys and values into a small latent vector, the weight-merging trick that keeps it fast, how decoupled RoPE handles position information, and where it works well and where it has trade-offs.

We will cover the following:

* What is attention?
* What is multi-head attention?
* The problem: the KV cache becomes huge
* Earlier fixes: Multi-Query and Grouped-Query Attention
* What is Multi-Head Latent Attention?
* How does MLA work step by step?
* How much memory does MLA save?
* Merging the weights
* The position problem and decoupled RoPE
* MLA in code
* MHA vs MQA vs GQA vs MLA
* Where it works well and where it has trade-offs

Let's get started: [How does Multi-Head Latent Attention work?](https://outcomeschool.com/blog/multi-head-latent-attention-mla)

---

## How does Linear Attention work?

In this blog, we will learn about how Linear Attention works. We will also see how normal attention works with queries, keys, and values, why it becomes slow on long text, how a small change in the order of multiplication removes that slowness, how Linear Attention becomes a running memory while generating text, what we lose in the process, and how modern versions fix these problems.

We will cover the following:

* What is attention?
* Query, Key, and Value
* How does normal attention work?
* The problem: quadratic cost
* The key idea behind Linear Attention
* What is a feature map?
* How does Linear Attention work?
* Linear Attention as a running memory
* Linear Attention in code
* Normal Attention vs Linear Attention
* What do we lose?
* Modern versions of Linear Attention

Let's get started: [How does Linear Attention work?](https://outcomeschool.com/blog/linear-attention)

---

## How does Mamba work?

In this blog, we will learn about how Mamba works. We will also see the problem with Transformers on long text, what a State Space Model is and how its hidden state works as a memory, what makes Mamba "selective", how Mamba trains fast on a GPU, how the Mamba block is built, and where Mamba works well and where it fails.

We will cover the following:

* The problem with Transformers on long text
* What came before: RNNs
* What is a State Space Model?
* The hidden state
* The problem with the old State Space Models
* What is Mamba?
* How does selection work in Mamba?
* How does Mamba train fast?
* The Mamba block
* A small code example
* Transformer vs Mamba
* Where Mamba works well and where it fails

Let's get started: [How does Mamba work?](https://outcomeschool.com/blog/mamba)

---

## What is a Looped Transformer and How Does It Work?

In this blog, we will learn about what a Looped Transformer is and how it works. We will also see how a normal Transformer works and why stacking more layers is costly, how looping the same layers gives the model more thinking steps, how the model keeps the original question in mind while looping, how it decides how many times to loop, how it thinks without writing words, and where it works well and where it fails.

We will cover the following:

* A quick look at how a normal Transformer works
* The problem with stacking more and more layers
* What is a Looped Transformer?
* How does a Looped Transformer work?
* Keeping the original question in mind
* How many times should we loop?
* Thinking without writing words
* Advantages and disadvantages
* Normal Transformer vs Looped Transformer

Let's get started: [What is a Looped Transformer and How Does It Work?](https://outcomeschool.com/blog/looped-transformer)

---

## What is Positional Encoding in Transformers? Sinusoidal, Learned, RoPE, and ALiBi Explained

In this blog, we will learn about Positional Encoding in Transformers. We will also see why a Transformer cannot see word order on its own, how Sinusoidal Positional Encoding uses waves to mark each position, how Learned Positional Encoding lets the model learn positions by itself, how RoPE rotates the query and the key to capture the distance between tokens, how ALiBi adds a penalty for distance, and when to use which one.

We will cover the following:

* Why does a Transformer need position information?
* What is Positional Encoding?
* Sinusoidal Positional Encoding
* Learned Positional Encoding
* Absolute vs Relative position
* RoPE (Rotary Position Embedding)
* ALiBi (Attention with Linear Biases)
* Comparison of all four

Let's get started: [What is Positional Encoding in Transformers? Sinusoidal, Learned, RoPE, and ALiBi Explained](https://outcomeschool.com/blog/positional-encoding-in-transformers)

---

## Math Behind RoPE (Rotary Position Embedding)

In this blog, we will learn about the math behind Rotary Position Embedding (RoPE) and why it is used in modern Large Language Models.

We will cover the following:

* The Big Picture
* Why a Transformer Needs Position Information
* Older Approaches and Their Problems
* The Core Idea Behind RoPE
* The 2D Rotation Math
* How RoPE Is Applied to Q and K
* Why the Dot Product Captures Relative Position
* A Small Numeric Example
* Real-World Use Cases
* Quick Summary

Let's get started: [Math Behind RoPE (Rotary Position Embedding)](https://outcomeschool.com/blog/math-behind-rope-rotary-position-embedding)

---

## How do LLMs extend their Context Window? Position Interpolation and YaRN Explained

In this blog, we will learn about how LLMs extend their Context Window. We will also see what a Context Window is, why we cannot just give longer text to a model, how RoPE marks positions and why it breaks on long text, how Position Interpolation squeezes positions into the known range, how NTK-aware scaling and YaRN improve on it by treating fast and slow parts differently, and where each approach works well and where it fails.

We will cover the following:

* What is a Context Window?
* Why not just train on long text?
* A quick look at RoPE
* Why does a model fail on longer text?
* Approach 1: Just use bigger positions
* Approach 2: Position Interpolation
* Approach 3: NTK-aware scaling
* Approach 4: YaRN
* Comparison of all approaches

Let's get started: [How do LLMs extend their Context Window? Position Interpolation and YaRN Explained](https://outcomeschool.com/blog/context-window-extension)

---

## RMSNorm (Root Mean Square Layer Normalization)

In this blog, we will learn about RMSNorm, a faster and simpler alternative to Layer Normalization that powers most modern Large Language Models like Llama, Mistral, Gemma, Qwen, PaLM, and DeepSeek.

We will cover the following:

* Why normalization is needed in deep networks
* A quick recap of Layer Normalization (LayerNorm)
* What RMSNorm is and how it works
* The math behind RMSNorm with a concrete numeric example
* LayerNorm vs RMSNorm - the key differences
* Why modern LLMs prefer RMSNorm
* A code example
* Where RMSNorm fits in a Transformer
* Quick Summary

Let's get started: [RMSNorm (Root Mean Square Layer Normalization)](https://outcomeschool.com/blog/rmsnorm-root-mean-square-layer-normalization)

---

## LoRA: Low-Rank Adaptation of LLMs

In this blog, we will learn about LoRA - Low-Rank Adaptation of Large Language Models.

We will cover the following:

* The Big Picture
* Why Full Fine-Tuning Is Expensive
* The Core Idea Behind LoRA
* How LoRA Works Step by Step
* A Small Numeric Example
* Where LoRA Is Applied in a Transformer
* Merging LoRA Back Into the Model
* Real-World Use Cases
* Quick Summary

Let's get started: [LoRA: Low-Rank Adaptation of LLMs](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms)

---

## How does QLoRA fine-tune on one GPU?

In this blog, we will learn about how QLoRA fine-tunes a large language model on one GPU. We will also see why full fine-tuning needs so much memory, how LoRA trains only small adapters, how quantization shrinks the model to 4-bit, the three tricks that QLoRA adds on top, a short code example, and where QLoRA works well and where it fails.

We will cover the following:

* What is fine-tuning?
* Why does full fine-tuning need so much memory?
* What is LoRA?
* What is quantization?
* What is QLoRA?
* Trick 1: 4-bit NormalFloat (NF4)
* Trick 2: Double Quantization
* Trick 3: Paged Optimizers
* How one training step works in QLoRA
* The memory math: why it fits on one GPU
* A simple example of QLoRA in code
* Full fine-tuning vs LoRA vs QLoRA
* Where QLoRA works well and where it fails

Let's get started: [How does QLoRA fine-tune on one GPU?](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora)

---

## Large Reasoning Models (LRMs)

In this blog, we will learn about Large Reasoning Models (LRMs), how they are different from standard Large Language Models, how they think before they answer, how they are trained, and when we must use them.

We will cover the following:

* The Big Picture
* What is a Large Reasoning Model (LRM)?
* LLM vs LRM
* How does an LRM actually think?
* Test-time compute: thinking longer makes them smarter
* How are LRMs trained?
* Input and Output: training phase vs prediction phase
* When to use an LRM, and when to use a regular LLM
* Popular LRMs we should know
* Common Mistakes when using LRMs
* Quick Summary

Let's get started: [Large Reasoning Models (LRMs)](https://outcomeschool.com/blog/large-reasoning-models)

---

## How does Pretraining work?

In this blog, we will learn about how pretraining works. We will also see what simple game the model plays during pretraining, where the training text comes from and how it is cleaned, how the model learns from its mistakes, why it needs so much data and computing power, what we get at the end of pretraining, and how pretraining is different from the stages that come after it.

We will cover the following:

* What is Pretraining?
* Why is it called "pre" training?
* The simple game: predict the next word
* Why no human labels are needed
* Step 1: Collecting the text
* Step 2: Cleaning the text
* Step 3: Breaking text into tokens
* Step 4: The training loop
* A tiny example of learning from a mistake
* Why does pretraining need so much data and compute?
* What do we get after pretraining?
* What comes after pretraining?
* Pretraining vs Fine-tuning

Let's get started: [How does Pretraining work?](https://outcomeschool.com/blog/llm-pretraining)

---

## What are the Chinchilla scaling laws?

In this blog, we will learn about the Chinchilla scaling laws. We will also see what a scaling law is, what the older belief before Chinchilla was, how DeepMind ran the experiments, the "20 tokens per parameter" rule with a step-by-step calculation, how the smaller Chinchilla model beat much bigger models, and where teams go beyond the Chinchilla rule today.

We will cover the following:

* The three ingredients: parameters, tokens, and compute
* What is a scaling law?
* The problem: we have a fixed budget
* The belief before Chinchilla
* What did the Chinchilla paper do?
* The main finding: grow both equally
* The 20 tokens per parameter rule
* Chinchilla vs Gopher: the proof
* A step-by-step calculation
* The Chinchilla formula
* Why were the earlier models undertrained?
* What changed after Chinchilla?
* Limitations of the Chinchilla scaling laws

Let's get started: [What are the Chinchilla scaling laws?](https://outcomeschool.com/blog/chinchilla-scaling-laws)

---

## How does Instruction Tuning work?

In this blog, we will learn about how instruction tuning works. We will also see what problem a base model has, what an instruction dataset looks like and where it comes from, how the examples are formatted with a chat template, how the actual training happens step by step, why the model learns only from the answer part, and how it fits with the other training stages of an LLM.

We will cover the following:

* What is a base model?
* The problem with a base model
* What is Instruction Tuning?
* What does an instruction dataset look like?
* Where do the examples come from?
* Step 1: Formatting with a chat template
* Step 2: Training on the examples
* Step 3: Learning only from the answer
* A complete walkthrough with one example
* Why does instruction tuning work so well?
* Quality matters more than quantity
* Base model vs Instruction-tuned model
* Where instruction tuning fits in the full pipeline
* Limitations of instruction tuning

Let's get started: [How does Instruction Tuning work?](https://outcomeschool.com/blog/instruction-tuning)

---

## Reinforcement Learning from Human Feedback (RLHF)

In this blog, we will learn about Reinforcement Learning from Human Feedback (RLHF), the training technique that turns a raw pre-trained LLM into a helpful, honest, and safe assistant by teaching it from human preferences.

We will cover the following:

* What is RLHF
* Why we need RLHF
* The Big Picture
* Stage 1: Supervised Fine-Tuning (SFT)
* Stage 2: Training the Reward Model
* Stage 3: RL Fine-Tuning with PPO
* The KL Penalty
* Putting It All Together
* Reward Hacking
* Common Mistakes
* Best Practices
* Quick Summary

Let's get started: [Reinforcement Learning from Human Feedback (RLHF)](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf)

---

## Decoding DeepSeek-V4

In this blog, we will learn about DeepSeek-V4, the new family of open Mixture-of-Experts language models that natively supports a one-million-token context with dramatically lower inference cost.

DeepSeek-V4 makes one-million-token context roughly a tenth as expensive as it was in DeepSeek-V3.2. It introduces a new attention design, a new way of doing residual connections, a new optimizer, and a new post-training pipeline. We will decode each of these one by one.

We will cover the following:

* The Big Picture
* Two Models: DeepSeek-V4-Pro and DeepSeek-V4-Flash
* Hybrid Attention with CSA and HCA
* Manifold-Constrained Hyper-Connections (mHC)
* Muon Optimizer
* FP4 Quantization-Aware Training
* Pre-Training
* Post-Training: Specialist Training and On-Policy Distillation
* Reasoning Modes
* Putting It All Together
* Quick Summary

Let's get started: [Decoding DeepSeek-V4](https://outcomeschool.com/blog/decoding-deepseek-v4)

---

## How does the System Prompt work?

In this blog, we will learn about how the System Prompt works. We will also see the three roles in a chat with an LLM, how the system prompt is joined with our messages before the LLM reads them, why the LLM gives it extra importance, why it must be sent again on every request, how to write a good one, and where it works well and where it fails.

We will cover the following:

* What is a System Prompt?
* The three roles in a chat
* A simple example
* How does the System Prompt work behind the scenes?
* Why does the LLM follow the System Prompt?
* The System Prompt is sent every time
* System Prompt in code
* What do we put inside a System Prompt?
* Limitations of the System Prompt
* System Prompt vs User Prompt

Let's get started: [How does the System Prompt work?](https://outcomeschool.com/blog/system-prompt)

---

## Prompt Injection in LLMs

In this blog, we will learn about Prompt Injection in Large Language Models. We will also see why it happens, how an attacker uses it, why the obvious fixes fail, and how we can defend our AI applications against it in the real world.

We will cover the following:

* The system prompt and the user prompt
* What is Prompt Injection
* The root cause of Prompt Injection
* A simple example of Prompt Injection
* Direct Prompt Injection
* Indirect Prompt Injection
* A step-by-step walkthrough of a real attack
* A code example of how the attack sneaks in
* Prompt Injection vs Jailbreaking
* Why Prompt Injection is not like SQL Injection
* What an attacker can achieve
* The defenses, one approach at a time
* A defense checklist
* How to test our own application
* Why this problem is still not solved

Let's get started: [Prompt Injection in LLMs](https://outcomeschool.com/blog/prompt-injection-in-llms)

---

## How does the Context Window work?

In this blog, we will learn about how the Context Window works in Large Language Models. We will also see why we need it, what tokens are, how the model reads everything inside it, what happens when it gets full, how to manage it, and the common mistakes we must avoid.

We will cover the following:

* What is a Context Window?
* Why do we need a Context Window?
* What are tokens?
* How does the model read the Context Window?
* A step-by-step walkthrough of a conversation
* What happens when the Context Window gets full?
* How to manage the Context Window
* Common mistakes while using the Context Window

Let's get started: [How does the Context Window work?](https://outcomeschool.com/blog/context-window)

---

## The Lost in the Middle Problem in LLMs

In this blog, we will learn about the Lost in the Middle problem in LLMs, the strange behaviour where a model reads a very long text, uses the beginning and the end very well, and quietly ignores whatever is sitting in the middle. We will also see what a context window really means, how the accuracy forms a U-shaped curve, why the middle gets forgotten, how this silently breaks RAG systems and long conversations, how we can test our own model for it, and what we can do to fix it.

We will cover the following:

* What is a context window
* What is the Lost in the Middle problem
* Let's understand it with an example
* The U-shaped curve
* Why does this happen
* Where this hurts us in real life
* How to test for the Lost in the Middle problem
* How to solve the Lost in the Middle problem
* Key points to remember

Let's get started: [The Lost in the Middle Problem in LLMs](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms)

---

## Why Do LLMs Hallucinate? The Token-Level Explanation

In this blog, we will learn about why LLMs hallucinate, explained at the level of a single token. We will also see what a hallucination really is, how an LLM picks one token at a time with no step for checking whether something is true, why the tokens that carry facts are the risky ones, how a sharp guess differs from a flat guess, the six reasons hallucinations happen, and how we can reduce them at the token level.

We will cover the following:

* What is a hallucination?
* What is a token?
* How does an LLM pick the next token?
* Easy tokens vs fact tokens
* Sharp guess vs flat guess
* Picking a token in code
* Why hallucinations happen: six reasons
* How to reduce hallucinations at the token level
* Frequently asked questions

Let's get started: [Why Do LLMs Hallucinate? The Token-Level Explanation](https://outcomeschool.com/blog/why-do-llms-hallucinate-the-token-level-explanation)

---

## How does Mechanistic Interpretability work?

In this blog, we will learn about how Mechanistic Interpretability works. We will also see why a neural network is called a black box, what features and circuits mean, why one neuron often does many jobs, how sparse autoencoders pull ideas apart, how researchers test their guesses by changing the insides of a model, and where this field works well and where it still fails.

We will cover the following:

* What is a neural network?
* The black box problem
* What is Mechanistic Interpretability?
* Features: the ideas inside the model
* Circuits: how features connect
* The problem: one neuron, many jobs
* Superposition: why it happens
* Sparse Autoencoders: pulling ideas apart
* Testing our guesses with interventions
* A real example: induction heads
* The full workflow
* Where it works well and where it fails

Let's get started: [How does Mechanistic Interpretability work?](https://outcomeschool.com/blog/mechanistic-interpretability)

---

## What are Sparse Autoencoders (SAEs)? How They Find Features Inside LLMs

In this blog, we will learn about Sparse Autoencoders (SAEs) and how they find features inside LLMs. We will also see what the numbers inside an LLM look like, why a single neuron does not mean a single idea, how an autoencoder becomes a feature finder when we make it sparse, how we label the features it finds, how we use those features to understand and steer an LLM, and where it works well and where it fails.

We will cover the following:

* What happens inside an LLM?
* The problem: one neuron, many meanings
* What is an Autoencoder?
* What is a Sparse Autoencoder?
* How does an SAE find features?
* How do we know what a feature means?
* What can we do with these features?
* Advantages and disadvantages

Let's get started: [What are Sparse Autoencoders (SAEs)? How They Find Features Inside LLMs](https://outcomeschool.com/blog/sparse-autoencoder-sae)

---

## How Does LLM Watermarking Work?

In this blog, we will learn about how LLM watermarking works, the hidden signal that a model quietly leaves inside the text it writes. We will also see why we need it, how an LLM picks one token at a time, how a secret key silently changes those choices without touching the meaning, how a detector finds that hidden pattern later, why the quality of the text does not break, how it is different from an AI text detector, and where it works well and where it fails.

We will cover the following:

* What is a watermark?
* Why do we need a watermark in LLM-generated text?
* How does an LLM write text?
* How does an LLM choose the next word?
* The hidden freedom that makes watermarking possible
* Here comes the secret key into the picture
* Preferred tokens and other tokens
* Slightly changing the probabilities
* Why the preferred set keeps changing
* One token vs thousands of tokens
* How does the detection work?
* How is this different from an AI text detector?
* Why the quality of the text does not break
* What happens when someone edits the text?
* Where is LLM watermarking used in the real world?
* Advantages and disadvantages of LLM watermarking

Let's get started: [How Does LLM Watermarking Work?](https://outcomeschool.com/blog/how-does-llm-watermarking-work)

---

## Harness Engineering in AI

In this blog, we will learn about Harness Engineering in AI. We will understand what a harness is, why we need it, and how it is used in AI Agents and evaluation systems.

We will cover the following:

* What is a Harness in AI?
* Why do we need Harness Engineering?
* Components of an AI Harness
* Harness Engineering for AI Agents
* Harness Engineering for Evaluation
* Best Practices in Harness Engineering
* Putting It All Together

Let's get started: [Harness Engineering in AI](https://outcomeschool.com/blog/harness-engineering-in-ai)

---

## More blogs and videos coming soon!

### License
```
   Copyright (C) 2026 Outcome School

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```
