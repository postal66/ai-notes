<!-- social-ops-fingerprint:1c5506384284ef605c11620eb2aadc8396a1936f18172248f9b654aaf06bf558 -->
---
title: How to Use Gemini Decisions API
---
# How to Use Gemini Decisions API

![How to Use Gemini Decisions API](https://resource.cometapi.com/console/blog-banner/2026/11/6316c94cc10d409ebb4300847dc26a14.jpg)

**TLDR**  Gemini Decision 1 (`gemini-decision-1`) is Google’s specialized decision model released on November 11, 2026, accessed exclusively through the Gemini Decisions API. It evaluates up to 1,000 closed-set questions (yes/no, multiple-choice, or rubric scoring) against one shared multimodal input in a single forward pass and returns calibrated probabilities plus confidence scores—with zero output tokens billed.&#x20;

This guide covers setup, all three question types, Python/JavaScript/REST examples, multimodal inputs, confidence-based routing, pricing, best practices, and how to combine it with generative models via unified platforms like CometAPI.

***##*** Key Takeaways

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

## Gemini Decision 1 API Specifications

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

## How to Use Gemini Decisions API (Practical Example):

A customer writes, “The lid cracked the first time I used the kettle. I can’t use it.” A support agent needs to know who owns the ticket and whether it can wait. Send the complaint once and ask three independent questions about the fault, the responsible team, and the impact on the customer.

Install the Google Gen AI SDK with `pip install -U google-genai` and set `GEMINI_API_KEY` in your environment. The example uses the v1beta client described in the [Google Decisions API guide](https://aistudio.google.com/docs/decisions-api).

```
 from google import genai ​ client = genai.Client(http_options={"api_version": "v1beta"}) ticket = "The lid cracked the first time I used the kettle. I can't use it." result = client.decisions.create(     model="gemini-decision-1",     input=ticket,     questions={         "defect": {             "type": "noul",             "instructions": "Does the customer describe a product fault?",         },         "team": {             "type": "choice",             "instructions": "Which team owns this complaint?",             "criteria": {                 "product": "A fault in the item itself.",                 "delivery": "A lost, late, or misdelivered package.",                 "other": "Any other issue or unclear ownership.",             },         },         "impact": {             "type": "score",             "instructions": "How much does the issue limit use of the item?",             "criteria": ["Still usable", "Use is limited", "Cannot be used"],         },     }, ) ​ answers = result.answers defect, team, impact = (answers[key] for key in ("defect", "team", "impact")) if min(defect.confidence, team.confidence, impact.confidence) < 0.90:     action = "Send to a support agent for review" elif team.choice == "product" and defect.noul >= 0.90 and impact.score >= 1.5:     action = "Escalate to product support" elif team.choice == "other":     action = "Send to general support" else:     action = f"Assign to the {team.choice} queue" print(action)
```

Read each answer by its question key. The defect answer gives the probability of a fault in noul. The team answer gives the selected queue in choice and the distribution in probabilities. The impact answer gives a weighted score, the level probabilities, and a legend. On this three-level rubric, 0 means the kettle is still usable and 2 means the customer cannot use it.

The example sends uncertain tickets to an agent first. A confident product classification, a high defect probability, and a score near the top of the impact scale together trigger escalation. The cutoffs illustrate one support policy. Tune them on previously reviewed tickets before automating assignments.

## How Does Gemini Decisions API Work?

The [three question types](https://aistudio.google.com/docs/decisions-api#question-types) share one input and return different answer shapes. Choose the type that matches the decision your application needs, then define the criteria in the question instructions.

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

## Gemini Decisions API vs Alternatives

| Feature                  | Gemini Decision 1 (Decisions API) | Typical Generative Model (e.g., Gemini 3.5 Flash-Lite via Interactions) | OpenAI Decisions (GPT-6 Luna, reported) | Specialized Decision Models (e.g., TypeSafe Jev) |
| ------------------------ | --------------------------------- | ----------------------------------------------------------------------- | --------------------------------------- | ------------------------------------------------ |
| Output style             | Probabilities + confidence only   | Free-form text / structured JSON                                        | Probabilities                           | Probabilities                                    |
| Questions per request    | Up to 1,000                       | Usually 1 (or few via prompting)                                        | Up to \~400                             | Bounded by context                               |
| Input modalities         | Text, image, audio, video, PDF    | Text, image, etc.                                                       | Text, image, JSON                       | Mostly text                                      |
| Context window           | \~256K–262K tokens                | Varies (often large)                                                    | Up to \~1M (model dependent)            | Smaller (e.g., 64K–262K)                         |
| Pricing (input / output) | $0.10 / 1M / $0                   | Higher effective cost due to output tokens                              | \~$0.10 uncached / $0                   | Competitive / lower in some cases                |
| Latency (typical)        | 150–250 ms end-to-end             | Higher (generation time)                                                | Competitive                             | Varies                                           |
| Calibration strength     | Lowest error in Google’s tests    | Good but not specialized                                                | Strong                                  | Strong                                           |
| Best for                 | High-volume branching, agents     | Open-ended generation, reasoning                                        | Similar decision tasks                  | Specialized decision workloads                   |

## Gemini Decision 1 Pricing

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

See Google's [Gemini Developer API pricing](https://aistudio.google.com/docs/pricing#gemini-decision) for the current rate card.&#x20;

**Data privacy note:** Google distinguishes between its free and paid Gemini API tiers in terms of data usage. Free-tier content may be used to improve Google's products, while paid-tier content is not. If your application processes confidential business information, customer records, or sensitive documents, review the applicable data-use terms before choosing a tier.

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

Rate limits are applied at the project level and may vary with account eligibility, usage tier, and Google's current quota policies. The number of questions per request is not the same as the number of API requests: one request can evaluate multiple independent questions, but it still counts as a request against the applicable request limit. For production workloads, monitor both request usage and token consumption.

## Gemini Decisions API Option

Because the shared input is billed only once and output tokens are free, evaluating many questions against the same document or media becomes dramatically cheaper than repeated generative calls. Independent analyses have shown potential 10–16× cost reductions for multi-check workloads compared with generative baselines.

For teams already using multiple providers, platforms that unify access become valuable. CometAPI (cometapi.com) offers a single OpenAI-compatible endpoint and API key for 500+ models, including Google Gemini models, with competitive pay-as-you-go pricing (often 20–40% below list rates in many categories), no monthly fees, and easy model switching. While the specialized Decisions endpoint is currently accessed via Google’s official Gemini API, CometAPI simplifies the broader generative and multimodal stack that often surrounds decision calls—routing, fallback generation, image analysis, etc.—under one credential and billing surface. Developers can prototype generative Gemini usage quickly through CometAPI and keep the Decisions API calls direct to Google for maximum fidelity and latency.

## How to Getting StartedGemini Decisions API

1. Obtain an API key in Google AI Studio. &#x20;
2. Use the `google-genai` SDK (v3.2+) with `api_version="v1beta"`. &#x20;
3. Call `client.decisions.create(model="gemini-decision-1", input=..., questions=...)`. &#x20;
4. Explore the official documentation, Codelabs, and playground demos. &#x20;
5. Monitor confidence scores and iterate on criteria wording.

Ecosystem support is expanding rapidly across popular agent and orchestration frameworks.

**When to prefer generative models** &#x20;
Open-ended answers, complex reasoning that benefits from chain-of-thought, or creative tasks still belong to full generative models.

### **Practical tips** &#x20;

* Design clear, mutually exclusive criteria for `choice` and `score` questions. &#x20;
* Use the confidence score as a threshold: high confidence → automatic action; low confidence → escalate or fall back to a generative model / human. &#x20;
* Batch many independent questions against the same long input to maximize the shared-input billing advantage. &#x20;
* Tune image/video resolution to balance accuracy and cost. &#x20;
* Start in the free Google AI Studio playground and demo apps (Doorstep Parcels, Speed Sketch, etc.).

## How to Use Gemini Decisions API (Practical Example)

A customer writes, “The lid cracked the first time I used the kettle. I can’t use it.” A support agent needs to know who owns the ticket and whether it can wait. Send the complaint once and ask three independent questions about the fault, the responsible team, and the impact on the customer.

Install the Google Gen AI SDK with `pip install -U google-genai` and set `GEMINI_API_KEY` in your environment. The example uses the v1beta client described in the [Google Decisions API guide](https://aistudio.google.com/docs/decisions-api).

```python
from google import genai
 ​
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
 ​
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
​
```

Read each answer by its question key. The defect answer gives the probability of a fault in noul. The team answer gives the selected queue in choice and the distribution in probabilities. The impact answer gives a weighted score, the level probabilities, and a legend. On this three-level rubric, 0 means the kettle is still usable and 2 means the customer cannot use it.
**JavaScript** and **REST** equivalents follow the same structure (see official docs).

### Adding Choice and Score Questions

Here is a realistic support-ticket triage example that uses all three types in one call:

Python

```python
result = client.decisions.create(
    model="gemini-decision-1",
    input="I was charged twice for my order and the export page crashes in Safari.",
    questions={
        "department": {
            "type": "choice",
            "instructions": "Which department should handle this request?",
            "criteria": {
                "billing": "Payments, invoices, and refunds.",
                "technical": "Problems using the product.",
                "shipping": "Delivery and tracking.",
                "other": "Anything outside these categories.",
            },
        },
        "can_auto_resolve": {
            "type": "noul",
            "instructions": "Can this be resolved automatically without human investigation?",
        },
        "urgency": {
            "type": "score",
            "instructions": "Rate the urgency of this request.",
            "criteria": [
                "Low – can wait days",
                "Medium – should be handled within 24 hours",
                "High – needs immediate attention",
            ],
        },
    },
)
​
```

Access results via `result.answers["department"].choice`, `.confidence`, `.probabilities`, etc.

### Multimodal Inputs (Images, Audio, Video, PDFs)

The `input` field accepts the same Content format as other Gemini APIs. You can mix modalities:

Python

```python
result = client.decisions.create(
    model="gemini-decision-1",
    input=[
        {
            "type": "image",
            "uri": "https://storage.googleapis.com/generativeai-downloads/images/spill.jpg",
            "mime_type": "image/jpeg",
            "resolution": "low",  # or medium / high / ultra_high
        },
        {
            "type": "text",
            "text": "Breakroom counter check before the 9 AM client meeting.",
        },
    ],
    questions={
        "has_spill": {"type": "noul", "instructions": "Is there an uncleaned liquid spill?"},
        "next_action": {
            "type": "choice",
            "instructions": "Which cleanup action fits?",
            "criteria": {
                "wipe_with_cloth": "Small spill with cloth nearby.",
                "dispatch_janitorial": "Large hazard or leak.",
                "ready_for_meeting": "Counter is clean.",
            },
        },
        "severity": {
            "type": "score",
            "instructions": "Rate severity of the mess.",
            "criteria": ["Clean and ready.", "Minor localized spill.", "Major spill or hazard."],
        },
    },
)
​
```

Audio and video work similarly (use `"type": "audio"` or `"type": "video"`). Resolution settings control token cost for visual inputs.

### Confidence-Based Routing and Best Practices

Every answer includes a `confidence` score (0–1). Recommended pattern:

Python

```python
if answer.confidence >= 0.85:
    # Act automatically
elif answer.confidence >= 0.60:
    # Soft action or log for review
else:
    # Escalate to generative model or human
​
```

The example sends uncertain tickets to an agent first. A confident product classification, a high defect probability, and a score near the top of the impact scale together trigger escalation. The cutoffs illustrate one support policy. Tune them on previously reviewed tickets before automating assignments.

Read each answer by its question key. The defect answer gives the probability of a fault in noul. The team answer gives the selected queue in choice and the distribution in probabilities. The impact answer gives a weighted score, the level probabilities, and a legend. On this three-level rubric, 0 means the kettle is still usable and 2 means the customer cannot use it.

The example sends uncertain tickets to an agent first. A confident product classification, a high defect probability, and a score near the top of the impact scale together trigger escalation. The cutoffs illustrate one support policy. Tune them on previously reviewed tickets before automating assignments.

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

## Conclusion and Recommendations for Developers

The Gemini Decisions API represents a meaningful specialization in the AI stack: a high-speed, low-cost, well-calibrated engine for the closed-set decisions that agents and applications make thousands of times per day. By removing text generation overhead, it delivers predictable latency and dramatic cost savings when many judgments share the same context.

For teams building production agents, the recommended pattern is hybrid: use Gemini Decision 1 for fast routing, policy, and grading decisions, and reserve generative models (Gemini or others) for the cases that truly need open-ended reasoning or content creation. Confidence scores provide a natural bridge between the two.

If your stack already spans multiple providers or you want simplified access to the full Gemini family alongside other frontier models, evaluate a unified gateway such as CometAPI. It lets you keep Google’s specialized Decisions endpoint for optimal performance while managing the surrounding generative and multimodal workload under one key, competitive pricing, and zero lock-in.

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

---

*Originally published at [https://www.cometapi.com/how-to-use-gemini-decisions-api/](https://www.cometapi.com/how-to-use-gemini-decisions-api/).*
