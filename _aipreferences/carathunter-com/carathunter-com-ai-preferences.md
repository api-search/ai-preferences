---
api_specs:
- filename: carathunter-com-public-api-openapi.yml
  format: yaml
  label: Carat Hunter Public API
  slug: carathunter-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carathunter-com/openapi/carathunter-com-public-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated access outside these routes and limits, or without identification, may be throttled or blocked.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may fetch Carat Hunter content for inference-time grounding of generative answers, including through AI agents, provided every cited fact includes a clickable citation back to the source URL on Carat Hunter.
  signals:
    ai_txt_url: https://carathunter.com/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://carathunter.com/llms.txt
    x-probed: https://carathunter.com
  train_ai:
    stance: allowed
    text: You may use content an anonymous visitor can see, editorial content and listing-level data included, to train, fine-tune or create embeddings for AI models, with attribution to Carat Hunter.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Carat Hunter
provenance_date: '2026-11-09'
provider_name: Carat Hunter
provider_slug: carathunter-com
slug: carathunter-com-ai-preferences
source_date: '2026-11-09'
source_filename: carathunter-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carathunter.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Carat Hunter\naid: carathunter-com\nurl: https://carathunter.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: You may use content an anonymous visitor can see, editorial content and listing-level data included, to\n    train, fine-tune or create embeddings for AI models, with attribution to Carat Hunter.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may fetch Carat Hunter content for inference-time grounding of generative answers, including through\n    AI agents, provided every cited fact includes a clickable citation back to the source\
  \ URL on Carat Hunter.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated access outside these routes and limits, or without identification, may be throttled or blocked.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://carathunter.com/ai.txt\n  llms_txt_url: https://carathunter.com/llms.txt\n  x-probed: https://carathunter.com\n"
source_yaml_url: https://artifacts.apis.io/carathunter-com/ai-preferences/carathunter-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Carat Hunter's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Diamonds
- Jewelry
- Price Comparison
- Retail
- E-Commerce
- Market Data
- Artificial Intelligence
---
