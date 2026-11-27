---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not conduct, facilitate, authorize or permit any text or data mining or web scraping in relation to our Services.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: To the extent we use automation, machine learning, or artificial intelligence (including third-party AI services) in connection with processing information in connection with the Services, any such third-party AI providers are contractually prohibited by Kodex from using such information to train their models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.kodexglobal.com/llms.txt
    x-probed: https://www.kodexglobal.com
  train_ai:
    stance: prohibited
    text: You shall not conduct, facilitate, authorize or permit any text or data mining or web scraping in relation to our Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kodex
provenance_date: '2026-11-09'
provider_name: Kodex
provider_slug: kodex
slug: kodex-ai-preferences
source_date: '2026-11-09'
source_filename: kodex-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kodexglobal.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kodex\naid: kodex\nurl: https://www.kodexglobal.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorize or permit any text or data mining or web scraping in relation\n    to our Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To the extent we use automation, machine learning, or artificial intelligence (including third-party AI\n    services) in connection with processing information in connection with the Services, any such third-party AI\n    providers are contractually prohibited\
  \ by Kodex from using such information to train their models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorize or permit any text or data mining or web scraping in relation\n    to our Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.kodexglobal.com/llms.txt\n  x-probed: https://www.kodexglobal.com\n"
source_yaml_url: https://artifacts.apis.io/kodex/ai-preferences/kodex-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Kodex's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Law Enforcement
- Compliance
- Legal
- Identity Verification
- Government
- Security
- Threat Intelligence
- Data Requests
- Trust and Safety
---
