---
api_specs:
- filename: chinaapi-ai-openapi-generated.yml
  format: yaml
  label: ChinaAPI API
  slug: chinaapi-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaapi-ai/openapi/_ae-authored/chinaapi-ai-openapi-generated.yml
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
    stance: allowed
    text: Your Input is transmitted to the relevant upstream provider to fulfill your request.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://chinaapi.ai/llms.txt
    x-probed: https://chinaapi.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ChinaAPI
provenance_date: '2026-11-09'
provider_name: ChinaAPI
provider_slug: chinaapi-ai
slug: chinaapi-ai-ai-preferences
source_date: '2026-11-09'
source_filename: chinaapi-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chinaapi.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ChinaAPI\naid: chinaapi-ai\nurl: https://chinaapi.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Your Input is transmitted to the relevant upstream provider to fulfill your request.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chinaapi.ai/llms.txt\n  x-probed: https://chinaapi.ai\n"
source_yaml_url: https://artifacts.apis.io/chinaapi-ai/ai-preferences/chinaapi-ai-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from ChinaAPI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- API Gateway
- OpenAI-Compatible
- Video Generation
- Image Generation
- Speech
- MCP
- China
---
