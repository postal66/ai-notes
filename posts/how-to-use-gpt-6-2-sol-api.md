<!-- social-ops-fingerprint:3bb9affcff32481e10dd3fb80e85ba3847f384e4c5c3e22bbb214a53bdebddb1 -->
---
title: How to Use GPT-6.2 Sol API
---
# How to Use GPT-6.2 Sol API

![How to Use GPT-6.2 Sol API](https://resource.cometapi.com/console/blog-banner/2026/11/b620e194054f4bcf84ca546f0b2de5ac.png)

## TL;DR

You can call [GPT-6.2 Sol](https://www.cometapi.com/models/openai/gpt-6-2-sol/) from a Python application with a CometAPI key and the OpenAI SDK. Send a short text request first. Once you see the answer, reuse the same client to stream text, analyze an image, or let the model request data from your application.

## Key Takeaways

* Set the model ID to `gpt-6.2-sol` and point the SDK at `https://api.cometapi.com/v1`.
* Use the Responses API for tools. An existing Chat Completions client can keep its message format for text conversations.
* Start with medium reasoning effort. Compare quality, latency, and token usage on a representative task before raising it. Use the input and output counts in the response to estimate what each successful run costs.
* Send a screenshot and a question in the same message when the answer depends on what the user sees.
* Request a JSON schema when your application needs specific fields, such as an incident’s severity and description.

## What is GPT-6.2 Sol?

GPT-6.2 Sol is OpenAI’s general-purpose model for everyday professional work, coding, and agent workflows. OpenAI positions it as a more capable and token-efficient successor to GPT-6.1 Sol, with the same standard API token prices. For example, a support application can send a customer’s screenshot alongside their question and use the answer to explain the next step.

## How Do You Use GPT-6.2 Sol API with CometAPI?

### Step 1: Create a CometAPI Account and Obtain an API Key

Sign in to CometAPI, open the API key management area, and create a key. Store it in an environment variable or deployment secret manager; do not hardcode it in a source file or commit it to a repository.

In PowerShell, set the key for the current session. Replace the placeholder with your key.

```
$env:COMETAPI_KEY = "YOUR_COMETAPI_KEY"
```

In Bash, export the same variable in the shell where you will run Python.

```
export COMETAPI_KEY="YOUR_COMETAPI_KEY"
```

### Step 2: Install the OpenAI Python SDK

Run this command in your project’s Python environment.

```
python -m pip install -U openai
```

### Step 3: Send a request and read the answer

Create a file named `sol_quickstart.py`. Start with this client configuration so the SDK sends the request to CometAPI with the key you just set.

```
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["COMETAPI_KEY"],
    base_url="https://api.cometapi.com/v1",
    timeout=120.0,
    max_retries=2,
)
```

Append this request to the same file. The status check catches an unfinished response before the script prints the answer.

```
response = client.responses.create(
    model="gpt-6.2-sol",
    input="Explain how an AI agent can automate a software testing workflow.",
    reasoning={"effort": "medium"},
    max_output_tokens=2048,
)

if response.status != "completed":
    raise RuntimeError(f"Response status: {response.status}")

print(response.output_text)
```

Run `python sol_quickstart.py` in the same terminal. The examples below reuse this client; replace the request and output-handling code to try each one.

## How Can You Use GPT-6.2 Sol in an Application?

### Keep an existing Chat Completions client

If your application already sends a list of messages, [CometAPI supports Chat Completions](https://www.cometapi.com/changelog/) for this model. This example reads the assistant’s reply from the first choice.

```
completion = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[
        {"role": "developer", "content": "You are a helpful programming assistant."},
        {"role": "user", "content": "Write a Python function to calculate factorial."},
    ],
    reasoning_effort="medium",
)

print(completion.choices[0].message.content)
```

### Stream text as it arrives

Streaming lets an application display text as it arrives instead of waiting for the complete response. It is useful for interactive chat interfaces and coding assistants.

```
stream = client.responses.create(
    model="gpt-6.2-sol",
    input="Explain how transformer neural networks work.",
    reasoning={"effort": "medium"},
    stream=True,
)

parts = []
completed = False
try:
    for event in stream:
        if event.type == "response.output_text.delta":
            parts.append(event.delta)
            print(event.delta, end="", flush=True)
        elif event.type == "response.completed":
            completed = True
        elif event.type in ("response.failed", "response.incomplete"):
            raise RuntimeError(f"Response status: {event.response.status}")
        elif event.type == "error":
            raise RuntimeError(event.message)
    if not completed:
        raise RuntimeError("Stream ended before response.completed.")
except Exception:
    partial_text = "".join(parts)
    print("\nResponse interrupted; displayed text may be incomplete.")
    raise
finally:
    stream.close()

print()
```

Text arrives in small fragments, so you can display it immediately. Treat the answer as complete only after receiving response.completed. This example raises an error if the response fails, remains incomplete, or the stream ends without that event. If an exception interrupts the stream, partial\_text keeps the fragments already received; show them as an unfinished answer rather than a successful result. The connection is closed in all cases.

See the [Responses streaming events reference](https://developers.openai.com/api/reference/resources/responses/streaming-events) for the event definitions.

### Compare two images

Replace both example URLs below with direct image URLs the service can fetch. The prompt and both images belong in the same user message. The [image-input guide](https://developers.openai.com/api/docs/guides/images-vision) lists the supported formats and detail settings.

```
response = client.responses.create(
    model="gpt-6.2-sol",
    input=[
        {
            "role": "user",
            "content": [
                {
                    "type": "input_text",
                    "text": "Compare these diagrams and identify the key differences."
                },
                {
                    "type": "input_image",
                    "image_url": "https://example.com/diagram-a.png",
                    "detail": "high"
                },
                {
                    "type": "input_image",
                    "image_url": "https://example.com/diagram-b.png",
                    "detail": "high"
                }
            ]
        }
    ],
    reasoning={"effort": "medium"},
)

print(response.output_text)
```

### Look up an order with a function call

A customer asks whether order ORD-42 has shipped. Give the [Responses API](https://apidoc.cometapi.com/api/text/responses) one tool to request the order status. Your Python code looks up the order in a sample dictionary and returns the status with the same call ID. The model can then answer the customer using that result.

```
import json

orders = {"ORD-42": "shipped"}
tool = {
    "type": "function", "name": "get_order_status",
    "parameters": {
        "type": "object", "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"], "additionalProperties": False,
    },
    "strict": True,
}
model = "gpt-6.2-sol"
history = [{"role": "user", "content": "Has order ORD-42 shipped?"}]
first = client.responses.create(
    model=model, input=history, tools=[tool], tool_choice="required",
    parallel_tool_calls=False,
)
call = next(item for item in first.output if item.type == "function_call")
order_id = json.loads(call.arguments)["order_id"]
history.extend(item.model_dump(exclude={"id"}) for item in first.output)
history.append({
    "type": "function_call_output", "call_id": call.call_id,
    "output": orders.get(order_id, "Unknown order"),
})
answer = client.responses.create(model=model, input=history)
print(answer.output_text)
```

In production, verify that the customer is authorized to access the requested order.

### Return JSON that matches a schema

Structured Outputs are useful when downstream software expects a predictable schema, such as an incident record, product extraction result, or support ticket.

```
response = client.responses.create(
    model="gpt-6.2-sol",
    input=(
        "Analyze this incident: the payment service experienced "
        "intermittent failures for approximately 15 minutes."
    ),
    text={
        "format": {
            "type": "json_schema",
            "name": "incident_report",
            "strict": True,
            "schema": {
                "type": "object",
                "properties": {
                    "title": {"type": "string"},
                    "severity": {
                        "type": "string",
                        "enum": ["low", "medium", "high", "critical"]
                    },
                    "description": {"type": "string"}
                },
                "required": ["title", "severity", "description"],
                "additionalProperties": False
            }
        }
    },
    reasoning={"effort": "medium"},
)

print(response.output_text)
```

Structured Outputs enforce the requested response shape; they do not guarantee that every extracted fact is correct. Validate important values before writing them to business systems.

## What Does GPT-6.2 Sol API Cost?

The following prices are in US dollars per million tokens, as of November 18, 2026. Compare the [CometAPI base rates](https://www.cometapi.com/models/openai/gpt-6-2-sol/) with [OpenAI Standard pricing](https://developers.openai.com/api/docs/pricing) when budgeting a request.

| Token category           | OpenAI Standard | CometAPI displayed rate |
| ------------------------ | --------------- | ----------------------- |
| Input / 1M tokens        | $2.00           | $1.60                   |
| Cached input / 1M tokens | $0.10           | $0.08                   |
| Output / 1M tokens       | $10.00          | $8.00                   |

For a request with 100,000 uncached input tokens and 10,000 output tokens, the CometAPI estimate is $0.16 for input plus $0.08 for output, or **$0.24** total before any separate charges.

OpenAI lists a [long-context threshold of 272,000 input tokens](https://developers.openai.com/api/docs/models/gpt-6.2-sol). Above it, OpenAI doubles input and cache rates and charges 1.5 times the output rate for the full request. For a CometAPI deployment, check your account’s pricing before applying that multiplier.

## How Do You Migrate to GPT-6.2 Sol API?

If you already use [GPT-6.1 Sol](https://www.cometapi.com/models/openai/gpt-6-1-sol/), keep a copy of a successful request. Change its model ID to `gpt-6.2-sol` and run it again with the same input. Check the [endpoint-specific migration settings](https://developers.openai.com/api/docs/guides/latest-model) before comparing results.

### Update the request fields

For Responses, set `reasoning.effort`. For Chat Completions, set `reasoning_effort`. If the old client sends `none` or `minimal`, switch to `low`. Use Responses for workflows that call tools.

For Chat Completions, omit `temperature`, `top_p`, `logprobs`, and `top_logprobs`. For Responses, omit `temperature`, `top_p`, and `top_logprobs`, and remove `message.output_text.logprobs` from `include`.

### Keep reusable instructions at the start of the input

The following request places a stable developer message first. Append the user’s changing input after it so later requests can reuse the same prefix.

```
input_items = [
    {
        "role": "developer",
        "content": "You are an expert software engineering assistant."
    },
    {
        "role": "user",
        "content": "Review this Python function for defects."
    }
]

response = client.responses.create(
    model="gpt-6.2-sol",
    input=input_items,
    reasoning={"effort": "medium"},
)
```

For clients migrating from GPT-5.5 or earlier, replace the old `prompt_cache_retention` argument. To request a 30-minute retention window, add `prompt_cache_options={"ttl": "30m"}` to the call above. Compare cached-token usage and total request cost across repeated requests to evaluate the benefit. See [prompt-cache retention settings](https://developers.openai.com/api/docs/guides/prompt-caching).

## FAQ

### Why did GPT-6.2 Sol return an incomplete answer?

Inspect `response.status` and `response.incomplete_details`. If the reason is `max_output_tokens`, the request used its generation budget, which includes reasoning tokens. Ask for a shorter result or increase that budget, then inspect the status again.

### Why does my script report a missing COMETAPI\_KEY?

A Python `KeyError` at `os.environ["COMETAPI_KEY"]` occurs before the SDK sends a request. Start Python from the terminal where you set the variable. If you launch from an IDE or job runner, set the variable in that process’s run configuration.

### How much input can I send in one GPT-6.2 Sol request?

The [model limits](https://developers.openai.com/api/docs/models/gpt-6.2-sol) are 922,000 input tokens and 128,000 output tokens in a 1,050,000-token context window. When sizing a document request, count the instructions, conversation history, and tool definitions alongside the document itself.

## Conclusion

Before moving production traffic, test representative workflows with clear pass criteria—for example, returning the correct order status or producing an incident report with valid fields and the correct severity. Compare completion rate, end-to-end latency, and total cost per passing result before expanding usage.

##

---

*Originally published at [https://www.cometapi.com/access-gpt-6-2-sol-api/](https://www.cometapi.com/access-gpt-6-2-sol-api/).*
