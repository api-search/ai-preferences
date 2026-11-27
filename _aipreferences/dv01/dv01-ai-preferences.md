---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are prohibited from automatically or programmatically extracting data or output from the AI Features.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: features allowing Users’ AI agents to interact with dv01 data and Content within certain defined boundaries and permissions
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.dv01.co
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
name: dv01
provenance_date: '2026-11-09'
provider_name: dv01
provider_slug: dv01
slug: dv01-ai-preferences
source_date: '2026-11-09'
source_filename: dv01-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dv01.co/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: dv01\naid: dv01\nurl: https://www.dv01.co/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: features allowing Users’ AI agents to interact with dv01 data and Content within certain defined boundaries\n    and permissions\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are prohibited from automatically or programmatically extracting data or output from the AI Features.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dv01.co\n"
source_yaml_url: https://artifacts.apis.io/dv01/ai-preferences/dv01-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from dv01's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Structured Finance
- Consumer Lending
- Loan-Level Data
- Data Analytics
- Securitization
- Portfolio Surveillance
---
