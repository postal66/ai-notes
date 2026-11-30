<!-- social-ops-fingerprint:6113134a2b286d678919dffdfaa005965c9518f77c7e356cbdd441737840e6cc -->
---
title: What Is Gemini Decisions API? All You need to know
---
# What Is Gemini Decisions API? All You need to know

![What Is Gemini Decisions API? All You need to know](https://resource.cometapi.com/console/blog-banner/2026/11/50d1a8cfcc7441f2ae7b9e64fb30b744.jpg)

## TL;DR

Gemini Decisions API gives developers a fast way to turn shared evidence into labels, choices, and rubric scores. Powered by Gemini Decision 1, it evaluates predefined questions across text, images, audio, video, and PDFs without generating a written response.

For applications that need classification, routing, or validation, the main benefit is a response that code can use directly. This guide explains the API's capabilities, Google's reported benchmark results, pricing, and the constraints that matter when choosing it for a workflow.

## Key Takeaways

* **Purpose-built decisions:** Gemini Decision 1 returns typed answers and probabilities for yes/no, multiple-choice, and rubric-scoring questions.
* **Shared multimodal evidence:** Gemini Decisions API supports up to 1,000 independent questions within a 262,144-token context window.
* **Published performance:** Google reports 150–250 ms end-to-end latency under its stated test conditions; actual application latency depends on the workload.
* **Input-based billing:** Standard paid usage costs $0.10 per million input tokens. Shared evidence is billed once per request, and no output tokens are generated.
* **Application-controlled execution:** Use the returned decisions to select actions in your code, with a fallback for uncertain cases.

## What Is the Gemini Decisions API?

The Gemini Decisions API is Google's dedicated interface for **closed-set AI decision-making**, powered by the Gemini Decision 1 model.

A generative model can produce a classification label or a structured object, but it still generates output tokens. For applications that only need a bounded judgment, that generation step adds work before the application can act on the result.

Gemini Decision 1 takes a more direct route. Developers provide shared evidence and a set of predefined questions. The model evaluates each question in one forward pass and returns structured judgments, probabilities, and confidence values.

For example, a customer-support system can submit a complaint once and ask whether it reports a product defect, which department should handle it, and how severe the issue is. The application can then route the ticket using the returned fields rather than parsing a paragraph.

Google [announced Gemini Decisions API on November 11, 2026](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/), with access through the Gemini API in Google AI Studio.

Google's architecture pairs shared evidence with independent questions and returns a typed answer for each.

![](https://ucnozuqvdmo4.feishu.cn/space/api/box/stream/download/asynccode/?code=ZWQxZTJmNjNiZWJlOTc3ZDk5NzEwNDc3YTQxNzA1NmNfNnFMU1I3QXhNeWZzbXVQMVBHYWpnMWlOMWRUWDZlQlpfVG9rZW46WTBzTmJUZGJxb2xxN2x4VmtpYmN3R05xbnliXzE3OTU1MDU5MjI6MTc5NTUwOTUyMl9WNA\&add_watermark=true\&scene_type=CCM)

### Gemini Decision 1 Specifications

| Specification                    | Details                                                         |
| -------------------------------- | --------------------------------------------------------------- |
| Developer                        | Google DeepMind                                                 |
| Announcement date                | November 11, 2026                                               |
| Model ID                         | gemini-decision-1                                               |
| API                              | Gemini Decisions API                                            |
| API version                      | Gemini Developer API v1beta                                     |
| Endpoint                         | POST https://generativelanguage.googleapis.com/v1beta/decisions |
| Primary function                 | Closed-set decisions, classification, routing, and scoring      |
| Input modalities                 | Text, images, audio, video, and PDF documents                   |
| Context window                   | 262,144 tokens across shared input and all questions            |
| Questions per request            | 1–1,000                                                         |
| Choices per choice question      | 2–255                                                           |
| Rubric levels per score question | 2–255; 2–10 recommended for most rubrics                        |
| Output                           | Typed answers, probabilities, confidence scores                 |
| Generated output tokens          | 0                                                               |
| Median model computation         | 50–100 ms                                                       |
| End-to-end latency               | 150–250 ms                                                      |
| Standard paid input price        | $0.10 per 1M tokens                                             |
| Free tier                        | Available in Google AI Studio                                   |
| Context caching                  | Not supported                                                   |
| Batch API                        | Not supported                                                   |

The context-window limit applies to the shared input and all question instructions and criteria combined. The 150–250 ms latency figure is Google's reported end-to-end range; its near-flat question-scaling observation covers requests with up to 100 questions and contexts up to 16K tokens.

## How Does Gemini Decisions API Work?

The [three question types](https://aistudio.google.com/docs/decisions-api#question-types) share one input and return different answer shapes. Choose the type that matches the decision your application needs, then define the criteria in the question instructions.

### Shared Multimodal Input

Developers can send text or structured content blocks containing images, audio, video, and PDF documents. Different modalities can be combined in one request, such as a call recording with account metadata or a scanned insurance form with photographs of damaged property.

For images and videos, developers can select a resolution setting—low, medium, high, or ultra\_high for images—to balance visual detail and token cost. The API accepts public or signed HTTPS URLs, Files API URIs, or inline base64 data, subject to the documented media limits.

### Independent Question Evaluation

Each question is evaluated against the shared input. Questions do not see one another's answers, and the model does not use the question key as part of the instruction. Write the full question in the instructions field.

Gemini Decisions API supports three question types.

| Question type | Purpose                                      | Example                               | Main returned fields                     |
| ------------- | -------------------------------------------- | ------------------------------------- | ---------------------------------------- |
| noul          | Estimate whether a statement is true         | Did the item arrive damaged?          | noul, confidence                         |
| choice        | Select one option from a fixed set           | Which team should handle this ticket? | choice, probabilities, confidence        |
| score         | Evaluate input against ordered rubric levels | How severe is the issue?              | score, probabilities, legend, confidence |

### Yes/No Decisions: noul

The noul question estimates the probability that a yes/no condition holds. Its returned value ranges from 0.01 to 0.99, and the answer also includes a confidence score.

For example, a result of 0.94 means the model estimates a 94% probability that the condition is true. Developers can define optional true and false descriptions when the distinction needs clarification.

This format is suitable for defect checks, policy screening, relevance checks, and eligibility conditions.

### Multiple-Choice Decisions: choice

The choice type selects one option from a fixed list of 2 to 255 choices. It returns the selected option and a normalized probability distribution across all candidates.

For a customer complaint, the available options might be billing, technical, shipping, and other. Include a catch-all option when the categories may not cover every possible input, and use confidence thresholds to detect uncertain results.

### Rubric-Based Decisions: score

The score type evaluates input against an ordered list of 2 to 255 rubric levels. Google recommends 2 to 10 levels for most rubrics.

The returned score is the probability-weighted average of the level indices, starting at zero. It can therefore fall between two levels. The response also includes probabilities for each level and a legend that maps each index to its description.

For example, a three-level severity rubric can return a score of 1.4, indicating a weighted assessment between level 1 and level 2. If the application needs a discrete level, select the level with the highest returned probability rather than rounding the weighted score automatically.

### Confidence-Based Execution

Every answer includes a confidence score from 0 to 1. The application can use this value to decide whether to execute an action automatically or send the case to a fallback process or human reviewer.

For example, a support platform might route a ticket automatically when confidence exceeds 0.90 and send lower-confidence cases to manual review. The threshold should be calibrated against labeled examples from the application's own traffic.

## How Accurate and Fast Is Gemini Decision 1?

[Google's launch post ](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)includes a benchmark comparison spanning agent routing, reasoning, ranking, and multimodal understanding. The comparison includes Gemini Decision 1, TypeSafe Jev 1.14, GPT-6 Luna through OpenAI's Decisions API, and Gemini 3.5 Flash-Lite through the Interactions API.



### Gemini Decision 1 Benchmark Results

Scores below are top-1 accuracy unless noted. Gemini 3.5 Flash-Lite uses the Interactions API with the minimal setting. Refusals, safety blocks, and requests a model cannot accept count as incorrect; each score uses the full benchmark as its denominator.

| Benchmark                                         | Gemini Decision 1 | Jev 1.14 | GPT-6 Luna | Gemini 3.5 Flash-Lite |
| ------------------------------------------------- | ----------------- | -------- | ---------- | --------------------- |
| JevBench (public split)                           | 92.2%             | 90.0%    | 90.9%      | 86.6%                 |
| Amazon ESCI (Macro-F1)                            | 58.7%             | 56.7%    | 54.7%      | 47.2%                 |
| New Yorker Caption (text-only)                    | 79.7%             | 72.0%    | 68.4%      | 73.7%                 |
| Mind2Web Multimodal                               | 86.2%             | 86.8%    | 81.8%      | 78.0%                 |
| PubMedQA                                          | 79.8%             | 78.2%    | 74.4%      | 77.6%                 |
| Global-MMLU-Lite (non-English)                    | 86.0%             | 85.0%    | 79.6%      | 78.8%                 |
| When2Call                                         | 79.9%             | 82.0%    | 70.4%      | 60.9%                 |
| MMAU (audio)                                      | 71.8%             | —        | —          | 67.7%                 |
| Video-MME (no subtitles)                          | 69.1%             | —        | —          | 63.3%                 |
| Top-1 ECE (7 shared evaluations; lower is better) | 0.0250            | 0.0494   | 0.0721     | 0.2104                |
| Total cost of seven shared evaluations            | $0.88             | $0.68    | $0.93      | $4.14                 |

The comparison shows that Gemini Decision 1 leads on seven of the nine task rows shown, while Jev 1.14 leads on Mind2Web Multimodal and When2Call. The audio and video rows compare Gemini Decision 1 with Gemini 3.5 Flash-Lite; the other two decision models do not have reported scores for those tests in Google's chart.

### Probability Calibration

Accuracy measures whether a model selects the correct answer. Calibration measures how closely its confidence values match the frequency of correct outcomes.

A lower ECE indicates that confidence estimates are better aligned with observed correctness in the evaluated set. This is useful when an application uses confidence thresholds to decide which cases can be automated and which need human review.

### Latency and Throughput

The launch material does not provide a complete reproducible serving configuration, including hardware, region, concurrency, and network conditions. Treat the reported timings as reference measurements rather than a latency guarantee.

Google reports median model-computation latency of 50–100 milliseconds and end-to-end latency of 150–250 milliseconds. For multimodal inputs and contexts up to 16K tokens, latency remains nearly flat as the number of questions increases from one to 100.

The API supports up to 1,000 questions per request, but the published near-flat latency observation specifically covers the one-to-100-question range.

Google also reports that Gemini Decision 1 with the Decisions API is nearly five times cheaper across the shared benchmark suite than Gemini 3.5 Flash-Lite with the Interactions API. In the same chart, the seven-evaluation total is $0.88 for Gemini Decision 1 and $4.14 for Gemini 3.5 Flash-Lite.

## **How to Use Gemini Decisions API (Practical Example):~~Classify a Customer Suppor Ticket~~**

A customer writes, “The lid cracked the first time I used the kettle. I can’t use it.” A support agent needs to know who owns the ticket and whether it can wait. Send the complaint once and ask three independent questions about the fault, the responsible team, and the impact on the customer.

Install the Google Gen AI SDK with `pip install -U google-genai` and set `GEMINI_API_KEY` in your environment. The example uses the v1beta client described in the [Google Decisions API guide](https://aistudio.google.com/docs/decisions-api).

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
ticket = "The lid cracked the first time I used the kettle. I can't use it."
result = client.decisions.create(
    model="gemini-decision-1",
    input=ticket,
    questions={
        "defect": {
            "type": "noul",
            "instructions": "Does the customer describe a product fault?",
        },
        "team": {
            "type": "choice",
            "instructions": "Which team owns this complaint?",
            "criteria": {
                "product": "A fault in the item itself.",
                "delivery": "A lost, late, or misdelivered package.",
                "other": "Any other issue or unclear ownership.",
            },
        },
        "impact": {
            "type": "score",
            "instructions": "How much does the issue limit use of the item?",
            "criteria": ["Still usable", "Use is limited", "Cannot be used"],
        },
    },
)

answers = result.answers
defect, team, impact = (answers[key] for key in ("defect", "team", "impact"))
if min(defect.confidence, team.confidence, impact.confidence) < 0.90:
    action = "Send to a support agent for review"
elif team.choice == "product" and defect.noul >= 0.90 and impact.score >= 1.5:
    action = "Escalate to product support"
elif team.choice == "other":
    action = "Send to general support"
else:
    action = f"Assign to the {team.choice} queue"
print(action)
```

Read each answer by its question key. The defect answer gives the probability of a fault in noul. The team answer gives the selected queue in choice and the distribution in probabilities. The impact answer gives a weighted score, the level probabilities, and a legend. On this three-level rubric, 0 means the kettle is still usable and 2 means the customer cannot use it.

The example sends uncertain tickets to an agent first. A confident product classification, a high defect probability, and a score near the top of the impact scale together trigger escalation. The cutoffs illustrate one support policy. Tune them on previously reviewed tickets before automating assignments.

## Gemini Decisions API vs OpenAI Decisions API vs Jev 1.14

Gemini Decisions API enters a growing category of specialized decision models. The closest comparisons include OpenAI's Decisions API, powered by GPT-6 Luna, and TypeSafe's Jev 1.14.

### Feature Comparison

The table compares the documented input and output capabilities of the three services. Jev pricing refers to the Cloudflare listing; Google and OpenAI prices refer to their direct APIs.

| Feature              | Gemini Decision 1                               | OpenAI Decisions API                         | TypeSafe Jev 1.14                                                 |
| -------------------- | ----------------------------------------------- | -------------------------------------------- | ----------------------------------------------------------------- |
| Provider             | Google DeepMind                                 | OpenAI                                       | TypeSafe AI                                                       |
| Primary purpose      | Multimodal decisions                            | Structured decisions                         | Structured evaluation                                             |
| Text input           | Yes                                             | Yes                                          | Yes                                                               |
| Image input          | Yes                                             | Yes                                          | Beta; not recommended for production in the Cloudflare model card |
| Audio input          | Yes                                             | Not listed as supported                      | Not listed as supported                                           |
| Video input          | Yes                                             | Not listed as supported                      | Not listed as supported                                           |
| PDF input            | Yes                                             | Not listed as a native input modality        | Not listed as supported                                           |
| JSON input           | Serialize as text                               | Native JSON input supported                  | Structured state supported                                        |
| Decision formats     | noul, choice, score                             | predicate, choice, score                     | Noul, Choice, Score; Box (beta)                                   |
| Standard input price | $0.10 / 1M tokens                               | $0.10 / 1M tokens                            | $0.042 / 1M tokens                                                |
| Output-token charge  | $0                                              | $0                                           | Free                                                              |
| Main advantage       | Native multimodal input and high question count | Caching, JSON, conversation and tool context | Lower base input price                                            |

### Where Gemini Decision 1 Wins

Gemini Decision 1 has the broadest documented native input coverage among these three options. It accepts text, images, audio, video, and PDFs in a shared request, and its 262,144-token context window accommodates large evidence sets and many question instructions.

Its maximum of 1,000 questions per request is also higher than OpenAI's documented limit of 400. These capabilities make it attractive for multimodal inspection, document review, and large batches of independent checks against the same evidence.

### Where OpenAI Decisions API Wins

OpenAI's [Decisions API supports text, images, and structured JSON](https://developers.openai.com/api/docs/guides/decisions). It also accepts conversation history and tool-call context, allows images in question instructions, and supports up to 400 questions per request.

OpenAI lists [standard GPT-6 Luna cache reads at $0.01 per million tokens](https://developers.openai.com/api/docs/pricing). Cache writes also incur charges, so savings depend on how often shared input is reused. The Decisions endpoint has its own input-only billing rules; regional premiums and long-context multipliers can apply.

### Where Jev 1.14 Wins

The [Cloudflare Jev 1.14 model card](https://developers.cloudflare.com/ai/models/typesafe/jev-1.14.0/) lists a 32,000-token context window, a $0.042-per-million input rate, and Noul, Choice, Score, and Box question types. Image inputs and Box questions are beta and not recommended for production. This makes text-oriented evaluation the more conservative starting point for Jev.

Choose by workload: native audio or video favors Gemini Decision 1; reusable conversational evidence favors OpenAI's caching and input structure; text-focused evaluation may favor Jev's lower listed input rate. Confirm the trade-off on representative inputs before switching providers.

## How Much Does Gemini Decisions API Cost?

Google uses an input-only pricing structure for Gemini Decision 1. Standard paid usage costs **$0.10 per million input tokens**, and output-token usage is always zero.

The shared input is billed once per request, regardless of how many questions evaluate it. Each question adds its own instruction, criteria, and formatting tokens. The API does not support context caching or the Batch API.

### Gemini Decision 1 Pricing

| Pricing component | Free tier       | Paid tier         |
| ----------------- | --------------- | ----------------- |
| Text input        | Free of charge  | $0.10 / 1M tokens |
| Image input       | Free of charge  | $0.10 / 1M tokens |
| Audio input       | Free of charge  | $0.10 / 1M tokens |
| Video input       | Free of charge  | $0.10 / 1M tokens |
| PDF input         | Free of charge  | $0.10 / 1M tokens |
| Output tokens     | 0 output tokens | 0 output tokens   |
| Context caching   | Not available   | Not available     |
| Batch API         | Not supported   | Not supported     |

See Google's [Gemini Developer API pricing](https://aistudio.google.com/docs/pricing#gemini-decision) for the current rate card.

### Example Cost Calculation

Consider a customer-support request with 2,000 shared input tokens and 20 questions. Assume each question contributes approximately 40 tokens for its instructions and criteria.

Total input tokens:

2,000 + (20 × 40) \= 2,800 tokens

Estimated paid-tier cost:

2,800 / 1,000,000 × $0.10 \= $0.00028

The estimated input-processing cost is **$0.00028 per request**. Actual usage depends on tokenization, the modality, question instructions, criteria, and formatting. Use the API's returned usage fields for production cost accounting.

### Gemini Decisions API Rate Limits

Google publishes the following standard interactive limits for Gemini Decision 1. Actual limits are applied per project and can change with the project's usage tier and account status.

| Usage tier | Requests per minute | Input tokens per minute | Requests per day |
| ---------- | ------------------- | ----------------------- | ---------------- |
| Free       | 200                 | 50,000                  | 10,000           |
| Tier 1     | 1,500               | 1,000,000               | 50,000           |
| Tier 2     | 5,000               | 4,000,000               | Unlimited        |
| Tier 3     | 15,000              | 10,000,000              | Unlimited        |

Check the [official Gemini Decision rate limits](https://aistudio.google.com/docs/rate-limits#gemini-decision) in Google AI Studio before deploying a high-volume application.

## What Can You Build With Gemini Decisions API?

Gemini Decision 1 is most useful when an application needs repeatable judgments over predefined outcomes.

### Intelligent Model Routing

**Use case.** A help desk receives both order lookups and requests to reconcile conflicting invoices. The router classifies each request, selects a model suited to the work, and calls that model’s API with the customer’s question.

**Questions evaluated.** Does the request need a lookup, or must the model reason across records?

**Application action.** Map the selected category to a model ID and call that model with the original request. Send ambiguous requests to the more capable model.

Google describes [model routing in Gemini Notebook](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) that reduces latency on everyday queries by up to 40%. The same launch post describes a safety layer for MCP tools in Search. These examples show how a small decision can guide a larger workflow without generating the final user-facing answer.

### Customer Support Classification

**Use case.** A customer reports that a new kettle has a cracked lid. The support desk classifies the complaint, assigns it to the team that handles product faults, and escalates the ticket if the damage prevents the customer from using the kettle.

**Questions evaluated.** Does the message describe a fault? Who owns the ticket? Can the customer still use the item?

**Application action.** Assign a clear product fault to product support. Escalate a high-impact fault and send uncertain cases to an agent for triage.

### Multimodal Inspection and Quality Control

**Use case.** A warehouse receives a pallet with a torn carton. An inspector photographs the carton and films the exposed product. The quality team checks the photos and video for defects before deciding whether to release the pallet, hold it, or request a closer inspection.

**Questions evaluated.** Is the seal broken? Is the product visibly damaged? Is the label legible?

**Application action.** Hold the pallet when damage is visible. If the image is inconclusive, request another view before releasing the shipment.

### Policy and Safety Evaluation

**Use case.** A marketplace screens a listing before publication. It checks each listing against several policies and uses a confidence threshold for each rule to decide which cases need a moderator’s review.

**Questions evaluated.** Does the listing reveal personal information? Does it offer a prohibited item? Evaluate each rule separately.

**Application action.** Apply the review threshold for each rule. Hold a confidently flagged listing, send uncertain cases to a moderator, and publish when all checks meet the clearance criteria.

### Search Ranking and Content Evaluation

**Use case.** A help center retrieves several pages for “How do I replace a cracked kettle lid?” To rank those pages, the search service evaluates each candidate against the same relevance rubric and puts the highest-scoring instructions first.

**Questions evaluated.** For each candidate, does it give replacement instructions, mention the topic in passing, or address a different problem?

**Application action.** Score every candidate against the same ordered rubric, sort by score, and retrieve more pages if none gives usable instructions.

## What Are the Limitations of Gemini Decisions API?

The [documented API limitations](https://aistudio.google.com/docs/decisions-api#limitations) determine how you package evidence and connect decisions to the rest of your application.

**No natural-language generation:** The API returns typed decisions rather than essays, summaries, explanations, or conversational responses. Use a generative model when the application needs written content.

**Independent questions only:** Each question is evaluated against the shared input. Questions cannot read one another's answers. For dependent decisions, combine results in application code or send a follow-up request after reading the first response.

**Question instructions are text-only:** Shared input can contain media, but media cannot be placed inside question instructions. Each question must express its criteria through text.

**No native conversation or tool-call blocks:** Conversation history, thought blocks, and tool-call blocks are not accepted as input blocks. Serialize relevant context into text when it is needed for a decision.

**No context caching or Batch API:** Repeated shared input across separate requests is billed again. Gemini Decision 1 does not support context caching, Batch API, Flex inference, or Priority inference.

**Developer API v1beta only:** The documented endpoint is available through the Gemini Developer API v1beta with Gemini Decision 1. Google says Gemini in Google Cloud support is coming soon.

**Media URL constraints:** The API does not support YouTube URLs or direct gs:// Cloud Storage URIs. Use a Files API URI, a public or signed HTTPS URL, or inline base64 data, and provide the correct MIME type.

## Conclusion

The strongest reason to adopt a decision API is a workflow that can express its next step as a small set of explicit outcomes. Start with one measurable task, such as choosing a support queue, and compare the decision against labeled examples from real traffic.

Choose the service by the evidence it must process, the context you can reuse, and the cost of an incorrect action. Track successful decisions, fallback volume, end-to-end latency, and total cost together. Expand automation only when those results meet the needs of the workflow.

## FAQ

### What is Gemini Decisions API?

It lets you ask predefined questions about a shared input and receive answers your software can act on. A support system can use one complaint to choose a queue and assess urgency.

### **How is Gemini Decisions API different from a generative AI API?**

Gemini Decisions API evaluates predefined questions against shared input and returns structured decisions, probabilities, and confidence scores instead of generating natural-language responses. A generative AI API is better suited to open-ended tasks such as writing, summarization, and conversational reasoning. Gemini Decisions API is designed for classification, routing, scoring, and validation workflows where applications need predictable decision outputs.

### How many questions can one request include?

A request can contain 1 to 1,000 independent questions. The shared input and all question instructions and criteria must fit within 262,144 tokens.

### Does Gemini Decision 1 support images, audio, video, and PDFs?

Yes. You can combine those inputs with text. For example, a returns team can evaluate a customer’s written complaint alongside a photo of the item.

### Does Gemini Decisions API generate text or explanations?

It returns structured answers and confidence values. If a customer needs a written explanation, your application can use those fields to select a message or supply context to a generative model.

### Can Gemini Decisions API evaluate dependent questions?

Questions in one request all see the same evidence. If a second question depends on the first answer, branch in your code after the response arrives. Send a follow-up request if the new branch requires another judgment.

### How does Gemini Decisions API confidence scoring work?

Each answer includes a confidence value between 0 and 1. A severity score describes the estimated impact of a complaint, while confidence helps you decide whether to act on that estimate. Compare confidence values with outcomes on labeled tickets to choose a threshold for human review.

## SEO Metadata

**Meta title:** What Is Gemini Decisions API? Features, Benchmarks & Pricing

**Meta description:** Explore Gemini Decisions API features, official benchmarks, pricing, and limits, with practical comparisons to OpenAI Decisions API and Jev.

**Keywords:** Gemini Decisions API, Gemini Decision 1, gemini-decision-1, Gemini Decisions API pricing, Gemini Decision 1 benchmarks, OpenAI Decisions API, Jev 1.14, multimodal decision API, AI classification API

**URL slug:** what-is-gemini-decisions-api

---

*Originally published at [https://www.cometapi.com/what-is-gemini-decisions-api/](https://www.cometapi.com/what-is-gemini-decisions-api/).*
