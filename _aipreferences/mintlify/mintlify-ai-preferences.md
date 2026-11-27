---
api_specs:
- filename: mintlify-agent-api-openapi.yml
  format: yaml
  label: Mintlify Agent API
  slug: mintlify-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintlify/openapi/mintlify-agent-api-openapi.yml
- filename: mintlify-analytics-api-openapi.yml
  format: yaml
  label: Mintlify Analytics API
  slug: mintlify-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintlify/openapi/mintlify-analytics-api-openapi.yml
- filename: mintlify-assistant-api-openapi.yml
  format: yaml
  label: Mintlify Assistant API
  slug: mintlify-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintlify/openapi/mintlify-assistant-api-openapi.yml
- filename: mintlify-update-api-openapi.yml
  format: yaml
  label: Mintlify Update API
  slug: mintlify-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintlify/openapi/mintlify-update-api-openapi.yml
claim_count: 3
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
    stance: conditional
    text: such processing is permitted under this Agreement provided no training or model improvement occurs
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.mintlify.com/llms.txt
    x-probed: https://www.mintlify.com
  train_ai:
    stance: prohibited
    text: Mintlify will not use Customer Data to train, fine-tune, improve, or develop any large language models (LLMs), generative AI models, machine learning models, or other artificial intelligence systems
  train_genai:
    stance: prohibited
    text: Mintlify will not use Customer Data to train, fine-tune, improve, or develop any large language models (LLMs), generative AI models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mintlify
provenance_date: '2026-11-10'
provider_name: Mintlify
provider_slug: mintlify
slug: mintlify-ai-preferences
source_date: '2026-11-10'
source_filename: mintlify-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mintlify.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mintlify\naid: mintlify\nurl: https://www.mintlify.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Mintlify will not use Customer Data to train, fine-tune, improve, or develop any large language models (LLMs),\n    generative AI models, machine learning models, or other artificial intelligence systems\ntrain_genai:\n  stance: prohibited\n  text: Mintlify will not use Customer Data to train, fine-tune, improve, or develop any large language models (LLMs),\n    generative AI models\nai_use:\n  stance: conditional\n  text: such processing is permitted under this Agreement\
  \ provided no training or model improvement occurs\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.mintlify.com/llms.txt\n  x-probed: https://www.mintlify.com\n"
source_yaml_url: https://artifacts.apis.io/mintlify/ai-preferences/mintlify-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Mintlify's own page on 2026-11-10.
synthetic: false
tags:
- Documentation
- API Documentation
- Developer Portal
- MCP
- AI Assistant
- Docs as Code
---
