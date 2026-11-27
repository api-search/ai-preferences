---
api_specs:
- filename: novita-ai-openai-api-openapi.yml
  format: yaml
  label: Novita AI Openai API
  slug: novita-ai-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novita-ai/openapi/novita-ai-openai-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site or the Marketplace Offerings through automated or non-human means for the purpose of scraping, harvesting, or otherwise extracting data from the Site itself.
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
    llms_txt_url: https://novita.ai/llms.txt
    x-probed: https://novita.ai
  train_ai:
    stance: prohibited
    text: By Default, Novita AI will not use your Content to train our own models or to improve the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Novita AI
provenance_date: '2026-11-10'
provider_name: Novita AI
provider_slug: novita-ai
slug: novita-ai-ai-preferences
source_date: '2026-11-10'
source_filename: novita-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://novita.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Novita AI\naid: novita-ai\nurl: https://novita.ai/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: By Default, Novita AI will not use your Content to train our own models or to improve the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site or the Marketplace Offerings through automated or non-human means for the purpose\n    of scraping, harvesting, or otherwise extracting data from the Site\
  \ itself.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://novita.ai/llms.txt\n  x-probed: https://novita.ai\n"
source_yaml_url: https://artifacts.apis.io/novita-ai/ai-preferences/novita-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Novita AI's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- LLM
- Inference
- GPU
- OpenAI-Compatible
- Image Generation
- Video Generation
- Audio
- Embeddings
- Sandbox
- MCP
- A2A
---
