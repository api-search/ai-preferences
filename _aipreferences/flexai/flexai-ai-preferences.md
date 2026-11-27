---
api_specs:
- filename: flexai-completions-api-openapi.yml
  format: yaml
  label: FlexAI Completions API
  slug: flexai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-completions-api-openapi.yml
- filename: flexai-embeddings-api-openapi.yml
  format: yaml
  label: FlexAI Embeddings API
  slug: flexai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-embeddings-api-openapi.yml
- filename: flexai-models-api-openapi.yml
  format: yaml
  label: FlexAI Models API
  slug: flexai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-models-api-openapi.yml
- filename: flexai-usage-api-openapi.yml
  format: yaml
  label: FlexAI Usage API
  slug: flexai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-usage-api-openapi.yml
- filename: flexai-chat-completions-api-openapi.yml
  format: yaml
  label: FlexAI Chat Completions API
  slug: flexai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexai/openapi/flexai-chat-completions-api-openapi.yml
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
    content_signals: false
    llms_txt_url: https://flex.ai/llms.txt
    x-probed: https://www.flex.ai
  train_ai:
    stance: prohibited
    text: FlexAI does not use customer data, including prompts, inputs and outputs, to train, fine-tune, evaluate or otherwise improve any machine learning model, whether owned by FlexAI or by any third party.
  train_genai:
    stance: prohibited
    text: FlexAI does not use customer data, including prompts, inputs and outputs, to train, fine-tune, evaluate or otherwise improve any machine learning model, whether owned by FlexAI or by any third party.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: FlexAI
provenance_date: '2026-11-09'
provider_name: FlexAI
provider_slug: flexai
slug: flexai-ai-preferences
source_date: '2026-11-09'
source_filename: flexai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://flex.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FlexAI\naid: flexai\nurl: https://flex.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: FlexAI does not use customer data, including prompts, inputs and outputs, to train, fine-tune, evaluate\n    or otherwise improve any machine learning model, whether owned by FlexAI or by any third party.\ntrain_genai:\n  stance: prohibited\n  text: FlexAI does not use customer data, including prompts, inputs and outputs, to train, fine-tune, evaluate\n    or otherwise improve any machine learning model, whether owned by FlexAI or by any third party.\nai_use:\n  stance: unstated\n\
  \  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://flex.ai/llms.txt\n  x-probed: https://www.flex.ai\n"
source_yaml_url: https://artifacts.apis.io/flexai/ai-preferences/flexai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from FlexAI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- LLM
- OpenAI-Compatible
- GPU Compute
- Embeddings
- Fine-Tuning
- Agents
---
