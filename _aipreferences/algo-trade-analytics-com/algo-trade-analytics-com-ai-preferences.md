---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Overloading systems with excessive requests or malicious traffic.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Shared Pine Script code may be processed by third-party AI providers.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://algo-trade-analytics.com
  train_ai:
    stance: conditional
    text: Anonymous snippets may be used to improve the Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Algo Trade Analytics
provenance_date: '2026-11-09'
provider_name: Algo Trade Analytics
provider_slug: algo-trade-analytics-com
slug: algo-trade-analytics-com-ai-preferences
source_date: '2026-11-09'
source_filename: algo-trade-analytics-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://algo-trade-analytics.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Algo Trade Analytics\naid: algo-trade-analytics-com\nurl: https://algo-trade-analytics.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Anonymous snippets may be used to improve the Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Shared Pine Script code may be processed by third-party AI providers.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Overloading systems with excessive requests or malicious traffic.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://algo-trade-analytics.com\n"
source_yaml_url: https://artifacts.apis.io/algo-trade-analytics-com/ai-preferences/algo-trade-analytics-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Algo Trade Analytics's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Trading
- Artificial Intelligence
- Analytics
- Backtesting
---
