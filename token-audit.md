# Token Audit Report

## Pre-Fix Audit

### System prompt

- Original system prompt: **2240 characters / 357 whitespace-separated words**.
- **OpenAI Tokenizer count: to be recorded from the interactive Tokenizer.**
- The assignment requires the exact count from `https://platform.openai.com/tokenizer`; this report does not invent a token count when the interactive tokenizer cannot be executed in this environment.

### Sample user message

The sample request is the application-generated user message:

`Analyze the following code for bugs and improvements:` followed by `sample-inputs/sample-code.js`.

- **Tokenizer count: to be recorded from the interactive Tokenizer.**
- The exact production `prompt_tokens` should ultimately come from the API response's `usage.prompt_tokens`, which includes the system prompt, user message, and provider/chat formatting.

### API response

- **Completion tokens: to be recorded from a real API request.**
- The new `src/callAI.js` prints the provider-reported `completion_tokens` and `total_tokens` for every request.

### Monthly assumption

`200 users × 15 calls/day × 30 days = 90,000 calls/month`

Using the assignment's pricing formula:

`cost per call = (prompt_tokens × $0.0000025) + (completion_tokens × $0.00001)`

`monthly cost = cost per call × 90,000`

## Waste Sources

### 1. Over-verbose role/purpose description

**Location:** Opening paragraph.

> "Greetings! I am your helpful and dedicated AI assistant, specifically designed to assist developers and engineers with their programming tasks. My general purpose is to be an asset to your development workflow by providing guidance and support wherever it is needed in your projects. I aim to be as helpful and informative as possible in every response I generate for you today, ensuring that your experience is seamless and productive."

This describes the assistant's role and helpfulness at excessive length. The actual required role can be expressed directly as "You are a senior engineer and professional code reviewer." Every extra sentence is sent with every request.

### 2. Repeated scope restriction

**Location:** Second and fourth paragraphs.

> "you must only respond to code review requests and you are instructed to not answer any questions or provide information that is unrelated to the specific task of code analysis."

and:

> "your outputs must be focused entirely on code review; please refrain from answering any user questions that do not directly involve the review or analysis of code."

Both paragraphs impose the same restriction. One concise scope instruction preserves the behavior without transmitting the same rule twice.

### 3. Repeated closing instruction

**Location:** Final paragraph.

> "please ensure that you stay on the topic of code review only and do not provide answers to any queries that are not related to the code review process."

This repeats the same scope restriction already given earlier. It adds no new behavior, so it can be folded into the single scope instruction.

## Rewritten Prompt

### Original vs rewritten

- Original: **2240 characters / 357 words**
- Rewritten: **865 characters / 121 words**
- Character reduction: **61.4%**
- Word reduction: **66.1%**
- Exact token reduction: **must be calculated with the OpenAI Tokenizer before submission**.

The rewrite is substantially more than the required 40% shorter by both character and word count, while retaining the original behavioral requirements.

### Full rewritten prompt

```text
You are a senior engineer and professional code reviewer. Review only code-review/code-analysis requests; do not answer unrelated questions or provide unrelated information.

Audit submitted code for critical bugs, potential security vulnerabilities, and meaningful improvements. Keep feedback constructive and professional so the student learns from mistakes rather than only seeing them.

Structure every review with these headings, in this order:
1. Issues Found
2. Suggested Improvements
3. Overall Assessment

Write each section in clear, complete sentences with enough context for the student to understand the logic behind your suggestions and recommendations. Keep the entire response at or below 300 words. Use consistent, readable formatting and clear headings.

Stay strictly on code review and do not answer queries unrelated to the code-review process.
```

### Instruction preservation mapping

| Original Instruction | Location in Rewrite |
|---|---|
| Only respond to code-review requests | Paragraph 1 |
| Do not answer unrelated questions/information | Paragraph 1 and final sentence |
| Act as a senior engineer/professional code reviewer | Paragraph 1 |
| Identify critical bugs | Paragraph 2 |
| Identify potential security vulnerabilities | Paragraph 2 |
| Provide meaningful improvement suggestions | Paragraph 2 |
| Be constructive and professional | Paragraph 2 |
| Help the student learn rather than only point out mistakes | Paragraph 2 |
| Use `Issues Found` first | Heading list, item 1 |
| Use `Suggested Improvements` second | Heading list, item 2 |
| Use `Overall Assessment` third | Heading list, item 3 |
| Clear, complete sentences | Paragraph 4 |
| Give enough context for the student to understand the logic | Paragraph 4 |
| Maximum 300 words | Paragraph 4 |
| Consistent/readable formatting | Paragraph 4 |
| Use headings | Paragraph 4 |
| Stay on code review only | Final sentence |

## Token Logging

`src/callAI.js` now reads `response.data.usage` after the API response and logs:

- prompt tokens
- completion tokens
- total tokens
- estimated USD cost

The calculation is:

```text
(prompt_tokens × 0.0000025) + (completion_tokens × 0.00001)
```

The application also handles a provider response without a `usage` object instead of crashing.

## Cost Comparison Table

The assignment requires **real completion-token values from three live requests**. Because no OpenRouter API key was supplied to this workspace, those values cannot truthfully be fabricated.

| Version | Prompt Tokens | Completion Tokens | Cost Per Call | Monthly Cost |
|---|---:|---:|---:|---:|
| Original | Record from OpenAI Tokenizer | Record from live request | `(P₁ × 0.0000025) + (C₁ × 0.00001)` | `cost₁ × 90,000` |
| After Rewrite | Record from OpenAI Tokenizer | Record from live request | `(P₂ × 0.0000025) + (C₂ × 0.00001)` | `cost₂ × 90,000` |

### Savings arithmetic

Once the real counts are entered:

`Savings per call = Original cost - Rewritten cost`

`Monthly savings = Original monthly cost - Rewritten monthly cost`

`Percentage savings = ((Original monthly cost - Rewritten monthly cost) / Original monthly cost) × 100`

## Verification Checklist

- [x] System prompt compressed while preserving instructions.
- [x] Prompt is more than 40% shorter by characters and words.
- [x] Token logging added after the API response.
- [x] Cost formula matches the assignment.
- [ ] Paste original prompt into the OpenAI Tokenizer and record exact token count.
- [ ] Paste rewritten prompt into the OpenAI Tokenizer and record exact token count.
- [ ] Run three live requests and capture `[TOKEN LOG]` lines.
- [ ] Replace the table placeholders with those real values.
- [ ] Create branch `token-fix`.
- [ ] Commit with `Optimised system prompt and added token logging`.
- [ ] Push branch and open the PR.
