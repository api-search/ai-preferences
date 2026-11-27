---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may pause or revoke keys and connections that are misused or put the service at risk.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Use through AI apps and the API is limited to the monthly allowance of your plan and to reasonable request rates.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://solarscope.io/llms.txt
    x-probed: https://solarscope.io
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
name: solarscope-io
provenance_date: '2026-11-10'
provider_name: solarscope-io
provider_slug: solarscope-io
slug: solarscope-io-ai-preferences
source_date: '2026-11-10'
source_filename: solarscope-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://solarscope.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: solarscope-io\naid: solarscope-io\nurl: https://solarscope.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Use through AI apps and the API is limited to the monthly allowance of your plan and to reasonable request\n    rates.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may pause or revoke keys and connections that are misused or put the service at risk.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://solarscope.io/llms.txt\n  x-probed: https://solarscope.io\n"
source_yaml_url: https://artifacts.apis.io/solarscope-io/ai-preferences/solarscope-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from solarscope-io's own page on 2026-11-10.
synthetic: false
tags:
- Solar
- Artificial Intelligence
- Renewable Energy
- Site-Screening
- Mapping
---
