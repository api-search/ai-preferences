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
    llms_txt_url: https://www.brainiall.com/llms.txt
    x-probed: https://brainiall.com
  train_ai:
    stance: conditional
    text: You grant Brainiall a limited, non-exclusive license to use, process, and analyze Customer Data solely for the purpose of providing and improving the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: brainiall-com
provenance_date: '2026-11-09'
provider_name: brainiall-com
provider_slug: brainiall-com
slug: brainiall-com-ai-preferences
source_date: '2026-11-09'
source_filename: brainiall-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.brainiall.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: brainiall-com\naid: brainiall-com\nurl: https://www.brainiall.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You grant Brainiall a limited, non-exclusive license to use, process, and analyze Customer Data solely for\n    the purpose of providing and improving the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.brainiall.com/llms.txt\n  x-probed: https://brainiall.com\n"
source_yaml_url: https://artifacts.apis.io/brainiall-com/ai-preferences/brainiall-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from brainiall-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Industrial
- Energy
- Automation
- Machine Learning
---
