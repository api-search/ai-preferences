---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (c) engage in web scraping or data scraping on or related to the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: artificial-intelligence-assisted features operating solely for Customer’s benefit
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.onfrontiers.com/llms.txt
    x-probed: https://onfrontiers.com
  train_ai:
    stance: conditional
    text: including to develop, train and evaluate machine-learning and artificial-intelligence models and systems
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: OnFrontiers
provenance_date: '2026-11-10'
provider_name: OnFrontiers
provider_slug: onfrontiers
slug: onfrontiers-ai-preferences
source_date: '2026-11-10'
source_filename: onfrontiers-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.onfrontiers.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: OnFrontiers\naid: onfrontiers\nurl: https://www.onfrontiers.com/policies/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: including to develop, train and evaluate machine-learning and artificial-intelligence models and systems\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: artificial-intelligence-assisted features operating solely for Customer’s benefit\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (c) engage in web scraping or data scraping on or related\
  \ to the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.onfrontiers.com/llms.txt\n  x-probed: https://onfrontiers.com\n"
source_yaml_url: https://artifacts.apis.io/onfrontiers/ai-preferences/onfrontiers-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from OnFrontiers's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Expert Network
- Federal Contracting
- GovCon
- Government
- Consulting
- Marketplace
- Knowledge
---
