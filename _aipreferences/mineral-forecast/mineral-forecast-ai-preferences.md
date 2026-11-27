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
    llms_txt_url: null
    x-probed: https://en.mineralforecast.com
  train_ai:
    stance: allowed
    text: The Client grants Mineral Forecast a limited, free, and non-exclusive license to use and store, in whole or in part, the content and data provided by the Client for the purpose of providing the Services and improving the models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mineral Forecast
provenance_date: '2026-11-10'
provider_name: Mineral Forecast
provider_slug: mineral-forecast
slug: mineral-forecast-ai-preferences
source_date: '2026-11-10'
source_filename: mineral-forecast-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mineralforecast.com/terms-and-conditions-2025-03-30-gs9p7a/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mineral Forecast\naid: mineral-forecast\nurl: https://www.mineralforecast.com/terms-and-conditions-2025-03-30-gs9p7a/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: The Client grants Mineral Forecast a limited, free, and non-exclusive license to use and store, in whole\n    or in part, the content and data provided by the Client for the purpose of providing the Services and improving\n    the models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://en.mineralforecast.com\n"
source_yaml_url: https://artifacts.apis.io/mineral-forecast/ai-preferences/mineral-forecast-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Mineral Forecast's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mining
- Geosciences
- Artificial Intelligence
- Mineral Exploration
- Geology
- Explainable AI
- Software-as-a-Service
---
