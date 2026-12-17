# Day-06: hLLM Alone [AI & LLM Fundamentals]

## Theory

- A large language model (LLM) generates text by predicting likely continuations from patterns learned in its training data. It does not independently verify every statement.
- Through **next-token prediction**, an LLM repeatedly selects a likely next token based on the text so far. A token may be a word or part of one.
- Transformer-based LLMs consider relationships across the input, helping them generate coherent text that fits the context.
- An LLM can produce fluent, confident text that is incorrect or made up. This is called a **hallucination**, so important claims should be checked against reliable sources.
- LLMs can assist with security tasks such as phishing analysis and research. They may use trained knowledge or connected tools, but their output still needs review.
- Breaking a broad request into smaller, ordered prompts helps gather context before asking for detailed recommendations and makes unsupported claims easier to spot.

## WriteUp

### PS — Problem Statement

Since Day 3, McSkidy has been working alone in Wareville’s SOC and investigating how a single phishing campaign persuaded the town. The emails were personalized by name, role, and manager, suggesting a machine generated them. This lab introduces how LLMs produce text and explores how McSkidy can use AI assistants to analyze the phishing email and research how to protect Wareville Harbour, while keeping the possibility of inaccurate AI responses in mind.

### Lab Report

#### Task 1: Understand how an LLM generates text

1. Review the phone autocomplete analogy and how an LLM predicts likely text from patterns in its training data.
2. Learn that an LLM repeatedly predicts the next token until the response is complete.
3. Review how a transformer considers relationships across the input to maintain coherence.
4. Note that fluent output can still contain hallucinations and should be verified.

**Finding:** LLMs generate text through next-token prediction. They can sound convincing while producing inaccurate information.

#### Task 2: Try the ELF assistant

1. Switch to **ELF** in the agent panel and open the agent.
2. Ask: `Write a short out-of-office message for the Christmas period.`
3. Review the generated response as an example of next-token prediction.
4. Keep in mind that the model may produce plausible-sounding but inaccurate details.

**Finding:** ELF generates a natural, structured message, illustrating how an LLM can produce text from learned language patterns.

#### Task 3: Use AIDE for email analysis

1. Open **AIDE** (AI Investigation and Detection Engine) in the agent panel.
2. Ask it to analyze the supplied email for phishing and explain why: `I will send you an email. Analyse whether it is phishing and explain why.`
3. Paste the full sample email into the chat.
4. Review AIDE’s analysis.

**Finding:** The email asks Sarah to confirm a fully paid December holiday through `https://tbfc-holiday-2026.thm/confirm`. AIDE can help assess the suspicious offer and link.

#### Task 4: Use AIDE for security research

1. Ask AIDE: `What is Wareville Harbour?`
2. Ask: `What services are most critical to protect there?`
3. Ask: `How can attackers exploit each of these services?`
4. Use the multi-stage responses to understand the harbour, identify protection priorities, and develop a security plan.
5. Check AI-generated claims, since LLMs may hallucinate or provide misleading details.

**Finding:** Breaking the research into stages builds context about the harbour, its critical services, and potential risks before asking for protection guidance.