---
api_specs:
- filename: edgee-compress-api-openapi.yml
  format: yaml
  label: Edgee Compress API
  slug: edgee-compress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgee/openapi/edgee-compress-api-openapi.yml
- filename: edgee-messages-api-openapi.yml
  format: yaml
  label: Edgee Messages API
  slug: edgee-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgee/openapi/edgee-messages-api-openapi.yml
- filename: edgee-models-api-openapi.yml
  format: yaml
  label: Edgee Models API
  slug: edgee-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgee/openapi/edgee-models-api-openapi.yml
- filename: edgee-responses-api-openapi.yml
  format: yaml
  label: Edgee Responses API
  slug: edgee-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgee/openapi/edgee-responses-api-openapi.yml
- filename: edgee-tokens-api-openapi.yml
  format: yaml
  label: Edgee Tokens API
  slug: edgee-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgee/openapi/edgee-tokens-api-openapi.yml
- filename: edgee-chat-completions-api-openapi.yml
  format: yaml
  label: Edgee Chat Completions API
  slug: edgee-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgee/openapi/edgee-chat-completions-api-openapi.yml
claim_count: 1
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
    llms_txt_url: https://www.edgee.ai/llms.txt
    x-probed: https://www.edgee.ai
  train_ai:
    stance: prohibited
    text: Edgee never uses your prompts, completions, or usage metadata to train or fine-tune any model offered to third parties.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Edgee
provenance_date: '2026-11-09'
provider_name: Edgee
provider_slug: edgee
slug: edgee-ai-preferences
source_date: '2026-11-09'
source_filename: edgee-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.edgee.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Edgee\naid: edgee\nurl: https://www.edgee.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Edgee never uses your prompts, completions, or usage metadata to train or fine-tune any model offered to\n    third parties.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.edgee.ai/llms.txt\n\
  \  x-probed: https://www.edgee.ai\n"
source_yaml_url: https://artifacts.apis.io/edgee/ai-preferences/edgee-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Edgee's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- AI Gateway
- Agents
- Developer Tools
- Observability
- FinOps
- Edge Computing
- Cost Management
---
