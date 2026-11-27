---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access the Service using automated systems that generate excessive requests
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
    llms_txt_url: https://skuit.ai/llms.txt
    x-probed: https://skuit.ai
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
name: skuit-ai
provenance_date: '2026-11-10'
provider_name: skuit-ai
provider_slug: skuit-ai
slug: skuit-ai-ai-preferences
source_date: '2026-11-10'
source_filename: skuit-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://skuit.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: skuit-ai\naid: skuit-ai\nurl: https://skuit.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access the Service using automated systems that generate excessive requests\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://skuit.ai/llms.txt\n  x-probed: https://skuit.ai\n"
source_yaml_url: https://artifacts.apis.io/skuit-ai/ai-preferences/skuit-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from skuit-ai's own page on 2026-11-10.
synthetic: false
tags:
- Networking
- BOM
- Artificial Intelligence
- Automation
- Cloud
---
