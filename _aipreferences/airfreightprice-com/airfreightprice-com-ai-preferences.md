---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Not scrape, copy, or republish our content without permission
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
    llms_txt_url: https://airfreightprice.com/llms.txt
    x-probed: https://airfreightprice.com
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
name: Air Freight Price
provenance_date: '2026-11-09'
provider_name: Air Freight Price
provider_slug: airfreightprice-com
slug: airfreightprice-com-ai-preferences
source_date: '2026-11-09'
source_filename: airfreightprice-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://airfreightprice.com/en/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Air Freight Price\naid: airfreightprice-com\nurl: https://airfreightprice.com/en/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Not scrape, copy, or republish our content without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://airfreightprice.com/llms.txt\n  x-probed: https://airfreightprice.com\n"
source_yaml_url: https://artifacts.apis.io/airfreightprice-com/ai-preferences/airfreightprice-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Air Freight Price's own page on 2026-11-09.
synthetic: false
tags:
- Logistics
- Freight
- Shipping
- Rate Calculator
- Air Cargo
---
