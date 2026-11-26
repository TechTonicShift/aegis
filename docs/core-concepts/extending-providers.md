# Provider Extensibility & Custom Backends

Aegis uses the **Strategy Pattern** for model providers. All upstream model adapters inherit from the abstract contract `BaseProvider` located in `aegis/providers/base.py`.

Adding support for custom LLM engines—whether self-hosted models running on **Ollama / vLLM**, or proprietary APIs like **Anthropic Claude** and **AWS Bedrock**—takes fewer than 60 lines of Python.

---

## The `BaseProvider` Contract

Every provider must implement the abstract method `generate_chat_completion`:

```python
from abc import ABC, abstractmethod
from aegis.core.models import ChatCompletionRequest, ChatCompletionResponse

class BaseProvider(ABC):
    def __init__(self, name: str, settings: Optional[Settings] = None):
        self.name = name
        self.settings = settings

    @abstractmethod
    async def generate_chat_completion(
        self, request: ChatCompletionRequest
    ) -> ChatCompletionResponse:
        """
        Executes inference against upstream model provider and transforms
        the result into standard ChatCompletionResponse schema.
        """
        pass
```

---

## Recipe 1: Self-Hosted Ollama / Local Llama 3

Deploying local open-weights models (e.g. Llama 3, Mistral, DeepSeek) through an Ollama instance:

```python
import time
import httpx
from aegis.providers.base import BaseProvider
from aegis.core.models import (
    ChatCompletionRequest,
    ChatCompletionResponse,
    ChatChoice,
    ChatMessage,
    UsageInfo,
)

class OllamaProvider(BaseProvider):
    def __init__(self, host: str = "http://localhost:11434"):
        super().__init__(name="ollama")
        self.host = host
        self.client = httpx.AsyncClient(timeout=60.0)

    async def generate_chat_completion(
        self, request: ChatCompletionRequest
    ) -> ChatCompletionResponse:
        prompt_text = request.get_prompt_text()
        
        # Dispatch to Ollama REST API
        resp = await self.client.post(
            f"{self.host}/api/generate",
            json={
                "model": request.model or "llama3",
                "prompt": prompt_text,
                "stream": False,
            },
        )
        resp.raise_for_status()
        data = resp.json()
        
        content = data.get("response", "")
        eval_count = data.get("eval_count", 0)
        prompt_eval_count = data.get("prompt_eval_count", 0)

        return ChatCompletionResponse(
            id=f"chatcmpl-ollama-{int(time.time()*1000)}",
            created=int(time.time()),
            model=request.model or "llama3",
            choices=[
                ChatChoice(
                    index=0,
                    message=ChatMessage(role="assistant", content=content),
                    finish_reason="stop",
                )
            ],
            usage=UsageInfo(
                prompt_tokens=prompt_eval_count,
                completion_tokens=eval_count,
                total_tokens=prompt_eval_count + eval_count,
            ),
        )
```

---

## Recipe 2: Anthropic Claude 3.5 Sonnet Adapter

Integrating Anthropic's Claude Messages API:

```python
import time
import httpx
from aegis.providers.base import BaseProvider
from aegis.core.models import (
    ChatCompletionRequest,
    ChatCompletionResponse,
    ChatChoice,
    ChatMessage,
    UsageInfo,
)

class AnthropicProvider(BaseProvider):
    def __init__(self, api_key: str):
        super().__init__(name="anthropic")
        self.api_key = api_key
        self.client = httpx.AsyncClient(
            headers={
                "x-api-key": self.api_key,
                "anthropic-version": "2023-06-01",
                "content-type": "application/json",
            },
            timeout=30.0,
        )

    async def generate_chat_completion(
        self, request: ChatCompletionRequest
    ) -> ChatCompletionResponse:
        # Convert OpenAI messages to Anthropic format
        messages = [
            {"role": m.role, "content": m.content}
            for m in request.messages
            if m.role in ["user", "assistant"]
        ]
        
        resp = await self.client.post(
            "https://api.anthropic.com/v1/messages",
            json={
                "model": "claude-3-5-sonnet-20241022",
                "max_tokens": request.max_tokens or 1024,
                "messages": messages,
            },
        )
        resp.raise_for_status()
        data = resp.json()

        text = data["content"][0]["text"]
        input_tokens = data["usage"]["input_tokens"]
        output_tokens = data["usage"]["output_tokens"]

        return ChatCompletionResponse(
            id=data["id"],
            created=int(time.time()),
            model="claude-3-5-sonnet-20241022",
            choices=[
                ChatChoice(
                    index=0,
                    message=ChatMessage(role="assistant", content=text),
                    finish_reason="stop",
                )
            ],
            usage=UsageInfo(
                prompt_tokens=input_tokens,
                completion_tokens=output_tokens,
                total_tokens=input_tokens + output_tokens,
            ),
        )
```

---

## Registering Custom Providers into the Gateway Engine

Register your custom provider into the gateway pipeline in `aegis/brain/gateway_engine.py`:

```python
from aegis.providers.gemini_provider import GeminiProvider
from aegis.providers.openai_provider import OpenAIProvider
from my_custom_providers import OllamaProvider, AnthropicProvider

# Configure provider instances
self.providers = {
    "gemini": GeminiProvider(settings),
    "openai": OpenAIProvider(settings),
    "anthropic": AnthropicProvider(api_key=settings.anthropic_api_key),
    "ollama": OllamaProvider(host="http://localhost:11434"),
}

# Define the ordered fallback cascade
self.cascade = ["gemini", "anthropic", "openai", "ollama"]
```

The circuit breaker automatically wraps each new provider, monitoring health and handling seamless failovers without any additional configuration.
