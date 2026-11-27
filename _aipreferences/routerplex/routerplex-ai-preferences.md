---
api_specs:
- filename: routerplex-images-api-openapi.yml
  format: yaml
  label: RouterPlex Images API
  slug: routerplex-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routerplex/openapi/routerplex-images-api-openapi.yml
- filename: routerplex-messages-api-openapi.yml
  format: yaml
  label: RouterPlex Messages API
  slug: routerplex-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routerplex/openapi/routerplex-messages-api-openapi.yml
- filename: routerplex-models-api-openapi.yml
  format: yaml
  label: RouterPlex Models API
  slug: routerplex-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routerplex/openapi/routerplex-models-api-openapi.yml
- filename: routerplex-responses-api-openapi.yml
  format: yaml
  label: RouterPlex Responses API
  slug: routerplex-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routerplex/openapi/routerplex-responses-api-openapi.yml
- filename: routerplex-chat-completions-api-openapi.yml
  format: yaml
  label: RouterPlex Chat Completions API
  slug: routerplex-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routerplex/openapi/routerplex-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://routerplex.com/llms.txt
    x-probed: https://routerplex.com
  train_ai:
    stance: prohibited
    text: We do not use your prompts or outputs to train models.
  train_genai:
    stance: prohibited
    text: We do not use your prompts or outputs to train models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RouterPlex
provenance_date: '2026-11-10'
provider_name: RouterPlex
provider_slug: routerplex
slug: routerplex-ai-preferences
source_date: '2026-11-10'
source_filename: routerplex-ai-preferences.yml
source_heading: AI Preferences
source_page: https://routerplex.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RouterPlex\naid: routerplex\nurl: https://routerplex.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your prompts or outputs to train models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your prompts or outputs to train models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://routerplex.com/llms.txt\n\
  \  x-probed: https://routerplex.com\n"
source_yaml_url: https://artifacts.apis.io/routerplex/ai-preferences/routerplex-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from RouterPlex's own page on 2026-11-10.
synthetic: false
tags:
- LLM
- Artificial Intelligence
- AI Gateway
- Inference
- Model Router
- OpenAI-Compatible
- Anthropic Compatible
- Claude
- GPT
- Gemini
- API Gateway
- Agent Infrastructure
- Developer Tools
- MCP
- LLMOps
---
