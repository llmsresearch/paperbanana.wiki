# Adding a New Provider

PaperBanana's provider system is modular. You can add support for new VLM or image generation backends without modifying the core pipeline.

## Provider Types

There are two provider interfaces:

1. **VLM Provider** - handles text generation tasks (planning, styling, critique)
2. **Image Generation Provider** - handles rendering descriptions into images

## Adding a VLM Provider

Create a new file in `paperbanana/providers/vlm/`:

```python
# paperbanana/providers/vlm/your_provider.py

from paperbanana.providers.vlm.base import VLMProvider, VLMResponse

class YourProvider(VLMProvider):
    def __init__(self, model: str, api_key: str):
        self.model = model
        self.api_key = api_key

    async def generate(self, prompt: str, images: list[bytes] | None = None) -> VLMResponse:
        # Call your API here
        # Return VLMResponse with the generated text
        ...

    async def generate_with_image(self, prompt: str, image: bytes) -> VLMResponse:
        # For the Critic agent, which needs to analyze generated images
        ...
```

Register it in `paperbanana/providers/vlm/__init__.py` so the pipeline can find it by name.

## Adding an Image Generation Provider

Create a new file in `paperbanana/providers/image_gen/`:

```python
# paperbanana/providers/image_gen/your_provider.py

from paperbanana.providers.image_gen.base import ImageGenProvider, ImageGenResponse

class YourProvider(ImageGenProvider):
    def __init__(self, model: str, api_key: str):
        self.model = model
        self.api_key = api_key

    async def generate(self, prompt: str) -> ImageGenResponse:
        # Call your API here
        # Return ImageGenResponse with image bytes
        ...
```

Register it in `paperbanana/providers/image_gen/__init__.py`.

## Using Your Provider

Once registered, use it via CLI flags or config:

```bash
paperbanana generate \
  --input method.txt \
  --caption "Overview" \
  --vlm-provider your_provider \
  --vlm-model your-model-name \
  --image-provider your_image_provider \
  --image-model your-image-model
```

Or in `configs/config.yaml`:

```yaml
vlm:
  provider: your_provider
  model: your-model-name

image:
  provider: your_image_provider
  model: your-image-model
```

## Providers the Community Has Requested

These are open for contribution:

- **OpenAI** (GPT-4o for VLM, DALL-E 3 for image gen)
- **Anthropic** (Claude for VLM)
- **Local models via Ollama** (LLaVA for VLM, Stable Diffusion for image gen)
- **Replicate** (various open-source models)

If you're adding one of these, open an issue first to coordinate with other potential contributors.
