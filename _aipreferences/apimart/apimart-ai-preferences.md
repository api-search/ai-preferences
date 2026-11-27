---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, reverse engineer, or attempt to extract our AI models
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
    llms_txt_url: https://apimart.ai/llms.txt
    x-probed: https://apimart.ai
  train_ai:
    stance: prohibited
    text: We do not use your data to train AI models or share it with third parties except as necessary to provide the service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: APIMart
provenance_date: '2026-11-09'
provider_name: APIMart
provider_slug: apimart
slug: apimart-ai-preferences
source_date: '2026-11-09'
source_filename: apimart-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apimart.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: APIMart\naid: apimart\nurl: https://apimart.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data to train AI models or share it with third parties except as necessary to provide\n    the service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, reverse engineer, or attempt to extract our AI models\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://apimart.ai/llms.txt\n  x-probed: https://apimart.ai\n"
source_yaml_url: https://artifacts.apis.io/apimart/ai-preferences/apimart-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from APIMart's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- AI Gateway
- Image Generation
- Video Generation
- OpenAI-Compatible
- Text-to-Speech
---
