---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: In connection with your use of the Services you will not engage in or use any data mining, robots, scraping or similar data gathering or extraction methods.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Pasito employs artificial intelligence (AI) and machine learning technologies to provide personalized benefits decision support, financial insights, and other features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://pasito.ai/llms.txt
    x-probed: https://pasito.ai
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
name: Pasito
provenance_date: '2026-11-10'
provider_name: Pasito
provider_slug: pasito
slug: pasito-ai-preferences
source_date: '2026-11-10'
source_filename: pasito-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pasito.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pasito\naid: pasito\nurl: https://pasito.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Pasito employs artificial intelligence (AI) and machine learning technologies to provide personalized benefits\n    decision support, financial insights, and other features.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: In connection with your use of the Services you will not engage in or use any data mining, robots, scraping\n    or similar\
  \ data gathering or extraction methods.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://pasito.ai/llms.txt\n  x-probed: https://pasito.ai\n"
source_yaml_url: https://artifacts.apis.io/pasito/ai-preferences/pasito-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Pasito's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Employee Benefits
- Insurance
- Artificial Intelligence
- Insurtech
- Human Resources
- Health
- AI Agents
---
