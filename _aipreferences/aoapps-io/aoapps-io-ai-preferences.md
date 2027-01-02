---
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
    llms_txt_url: https://aoapps.io/llms.txt
    x-probed: https://aoapps.io
  train_ai:
    stance: conditional
    text: You let us use it only to provide and support the service, as described in the Privacy Policy.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AO
provenance_date: '2026-11-09'
provider_name: AO
provider_slug: aoapps-io
slug: aoapps-io-ai-preferences
source_date: '2026-11-09'
source_filename: aoapps-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aoapps.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AO\naid: aoapps-io\nurl: https://aoapps.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You let us use it only to provide and support the service, as described in the Privacy Policy.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aoapps.io/llms.txt\n  x-probed: https://aoapps.io\n"
source_yaml_url: https://artifacts.apis.io/aoapps-io/ai-preferences/aoapps-io-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from AO's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Estimates
- Reviews
- Trade
- Small Apps
---
