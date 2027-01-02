---
api_specs:
- filename: all3d-openapi-generated.yml
  format: yaml
  label: All3D API
  slug: all3d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/all3d/openapi/_ae-authored/all3d-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in automated scraping except via approved APIs.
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
    llms_txt_url: https://all3d.ai/llms.txt
    x-probed: https://www.all3d.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: allowed
    text: To improve generative quality and performance, ALL3D uses open-source AI models which it trains on ALL3D data and/or integrates as modules .
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: All3D
provenance_date: '2026-11-09'
provider_name: All3D
provider_slug: all3d
slug: all3d-ai-preferences
source_date: '2026-11-09'
source_filename: all3d-ai-preferences.yml
source_heading: AI Preferences
source_page: https://all3d.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: All3D\naid: all3d\nurl: https://all3d.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: allowed\n  text: To improve generative quality and performance, ALL3D uses open-source AI models which it trains on ALL3D\n    data and/or integrates as modules .\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Engage in automated scraping except via approved APIs.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://all3d.ai/llms.txt\n  x-probed: https://www.all3d.ai\n"
source_yaml_url: https://artifacts.apis.io/all3d/ai-preferences/all3d-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from All3D's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- 3D
- E-Commerce
- Product Imagery
- Visualization
- Generative AI
- Augmented Reality
- Retail
- Video Generation
---
