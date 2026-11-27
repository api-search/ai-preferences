---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any use of robots or similar data mining, gathering or extraction tools is prohibited, as is any collection of product listings, descriptions, or prices.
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
    llms_txt_url: https://www.davisinstruments.com/llms.txt
    x-probed: https://davisinstruments.com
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
name: Davis Instruments
provenance_date: '2026-11-09'
provider_name: Davis Instruments
provider_slug: davis-instruments
slug: davis-instruments-ai-preferences
source_date: '2026-11-09'
source_filename: davis-instruments-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.davisinstruments.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Davis Instruments\naid: davis-instruments\nurl: https://www.davisinstruments.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any use of robots or similar data mining, gathering or extraction tools is prohibited, as is any collection\n    of product listings, descriptions, or prices.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.davisinstruments.com/llms.txt\n  x-probed: https://davisinstruments.com\n"
source_yaml_url: https://artifacts.apis.io/davis-instruments/ai-preferences/davis-instruments-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Davis Instruments's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Weather
- Instruments
- Sensors
- Environmental
---
