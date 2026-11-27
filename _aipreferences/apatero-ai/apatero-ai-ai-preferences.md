---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools to scrape, harvest, or extract data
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
    llms_txt_url: https://apatero.ai/llms.txt
    x-probed: https://apatero.ai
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
name: Apatero
provenance_date: '2026-11-09'
provider_name: Apatero
provider_slug: apatero-ai
slug: apatero-ai-ai-preferences
source_date: '2026-11-09'
source_filename: apatero-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.apatero.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Apatero\naid: apatero-ai\nurl: https://app.apatero.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools to scrape, harvest, or extract data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://apatero.ai/llms.txt\n  x-probed: https://apatero.ai\n"
source_yaml_url: https://artifacts.apis.io/apatero-ai/ai-preferences/apatero-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Apatero's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Audio Generation
- 3D
- Creator Studio
---
