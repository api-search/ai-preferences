---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any use of data mining, robots, or similar data gathering and extraction tools is strictly prohibited.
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
    x-probed: https://mia.inc
  train_ai:
    stance: allowed
    text: (iii) train algorithms and machine learning
  train_genai:
    stance: allowed
    text: improve conversational and generative artificial intelligence
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mia
provenance_date: '2026-11-10'
provider_name: Mia
provider_slug: mia
slug: mia-ai-preferences
source_date: '2026-11-10'
source_filename: mia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mia.inc/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mia\naid: mia\nurl: https://www.mia.inc/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: (iii) train algorithms and machine learning\ntrain_genai:\n  stance: allowed\n  text: improve conversational and generative artificial intelligence\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: any use of data mining, robots, or similar data gathering and extraction tools is strictly prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mia.inc\n"
source_yaml_url: https://artifacts.apis.io/mia/ai-preferences/mia-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Mia's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Voice AI
- Conversational AI
- Automotive
- Dealership
- Phone Agent
- Customer Communication
- SMS
- Automotive Retail
---
