# Client SDK Integration Guide

Aegis AI Gateway is strictly wire-compatible with the official OpenAI Chat Completions REST API specification (`/v1/chat/completions`). 

Any application, framework, or agent stack built for OpenAI can route through Aegis by simply updating the API base URL.

---

## 1. Official OpenAI Python SDK

Install the official OpenAI package:

```bash
pip install openai
```

Configure `base_url` to point to your Aegis instance:

```python
from openai import OpenAI

# Initialize client pointing to Aegis gateway
client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed"  # Handled upstream by Aegis
)

# Standard chat completion call
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "You are a DevOps assistant."},
        {"role": "user", "content": "How do I configure bridge networking in Docker?"}
    ],
    temperature=0.7
)

print(response.choices[0].message.content)
```

---

## 2. LangChain & LangGraph Integration

Aegis functions as a drop-in replacement for `ChatOpenAI` in LangChain pipelines:

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

# Configure ChatOpenAI with Aegis base_url
llm = ChatOpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed",
    model="gpt-4o-mini",
    temperature=0.0
)

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are an expert software engineer."),
    ("user", "{question}")
])

chain = prompt | llm

# First invocation: Cache MISS
result1 = chain.invoke({"question": "Explain Python decorators"})
print(result1.content)

# Second invocation with rephrase: Cache HIT (<1ms)!
result2 = chain.invoke({"question": "How do decorators work in Python?"})
print(result2.content)
```

---

## 3. LlamaIndex Integration

Incorporate Aegis into your RAG retrieval and synthesis pipelines:

```python
from llama_index.llms.openai import OpenAI
from llama_index.core import Settings

# Set Aegis as the default LLM
Settings.llm = OpenAI(
    api_base="http://localhost:8000/v1",
    api_key="not-needed",
    model="gpt-4o-mini"
)

# Any query engine or agent will now leverage Aegis semantic caching automatically
```

---

## 4. TypeScript & Node.js (OpenAI SDK)

Install the Node.js package:

```bash
npm install openai
```

```typescript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "http://localhost:8000/v1",
  apiKey: "not-needed",
});

async function run() {
  const completion = await client.chat.completions.create({
    model: "gpt-4o-mini",
    messages: [
      { role: "user", content: "How to configure Docker bridge networking?" }
    ],
  });

  console.log(completion.choices[0].message.content);
}

run();
```

---

## 5. Go (Official `sashabaranov/go-openai`)

```go
package main

import (
	"context"
	"fmt"
	openai "github.com/sashabaranov/go-openai"
)

func main() {
	config := openai.DefaultConfig("not-needed")
	config.BaseURL = "http://localhost:8000/v1"

	client := openai.NewClientWithConfig(config)
	resp, err := client.CreateChatCompletion(
		context.Background(),
		openai.ChatCompletionRequest{
			Model: "gpt-4o-mini",
			Messages: []openai.ChatCompletionMessage{
				{
					Role:    openai.ChatMessageRoleUser,
					Content: "Explain Python decorators with examples",
				},
			},
		},
	)

	if err != nil {
		panic(err)
	}

	fmt.Println(resp.Choices[0].Message.Content)
}
```

---

## 6. Raw cURL & HTTP Clients

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer aegis-sk-live-1234" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "user", "content": "How do I reset my password?"}
    ]
  }' -i
```
