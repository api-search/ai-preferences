---
api_specs:
- filename: app-avots-ai-openapi.json
  format: json
  label: OpenAI-compatible API
  slug: openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avots-ai/openapi/app-avots-ai-openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools to access the Service without permission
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
    llms_txt_url: https://avots.ai/llms.txt
    x-probed: https://avots.ai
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
name: avots.ai
provenance_date: '2026-11-09'
provider_name: avots.ai
provider_slug: avots-ai
slug: avots-ai-ai-preferences
source_date: '2026-11-09'
source_filename: avots-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://avots.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: avots.ai\naid: avots-ai\nurl: https://avots.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools to access the Service without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://avots.ai/llms.txt\n  x-probed: https://avots.ai\n"
source_yaml_url: https://artifacts.apis.io/avots-ai/ai-preferences/avots-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from avots.ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Subscription
- Generative AI
- Platform
- Aggregator
---
