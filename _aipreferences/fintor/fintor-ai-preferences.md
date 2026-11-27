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
    x-probed: https://fintor.com
  train_ai:
    stance: prohibited
    text: Fintor will not train any AI models using Your Content or Customer Data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fintor
provenance_date: '2026-11-09'
provider_name: Fintor
provider_slug: fintor
slug: fintor-ai-preferences
source_date: '2026-11-09'
source_filename: fintor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fintor.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fintor\naid: fintor\nurl: https://www.fintor.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Fintor will not train any AI models using Your Content or Customer Data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fintor.com\n"
source_yaml_url: https://artifacts.apis.io/fintor/ai-preferences/fintor-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Fintor's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Mortgage
- Lending
- Financial Services
- Artificial Intelligence
- AI Agents
- Automation
- Loan Origination
- Fintech
---
