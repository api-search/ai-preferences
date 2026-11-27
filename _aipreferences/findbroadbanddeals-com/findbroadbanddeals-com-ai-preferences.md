---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: query them automatically in bulk, for example by stepping through postcodes or addresses
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'For personal, non-commercial use: a person asking their own AI assistant about their own broadband.'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.findbroadbanddeals.com/llms.txt
    x-probed: https://findbroadbanddeals.com
  train_ai:
    stance: prohibited
    text: or use it to train or improve an AI model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: findbroadbanddeals-com
provenance_date: '2026-11-09'
provider_name: findbroadbanddeals-com
provider_slug: findbroadbanddeals-com
slug: findbroadbanddeals-com-ai-preferences
source_date: '2026-11-09'
source_filename: findbroadbanddeals-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.findbroadbanddeals.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: findbroadbanddeals-com\naid: findbroadbanddeals-com\nurl: https://www.findbroadbanddeals.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or use it to train or improve an AI model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'For personal, non-commercial use: a person asking their own AI assistant about their own broadband.'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: query them automatically in bulk, for example by stepping through postcodes or addresses\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.findbroadbanddeals.com/llms.txt\n  x-probed: https://findbroadbanddeals.com\n"
source_yaml_url: https://artifacts.apis.io/findbroadbanddeals-com/ai-preferences/findbroadbanddeals-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from findbroadbanddeals-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Broadband
- United Kingdom
- Comparison
- Consumer
---
