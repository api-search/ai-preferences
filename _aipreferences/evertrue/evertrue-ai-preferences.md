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
    llms_txt_url: https://www.evertrue.com/llms.txt
    x-probed: https://www.evertrue.com
  train_ai:
    stance: conditional
    text: Customer hereby grants Provider a license giving Provider the right to access, aggregate, compile and utilize Deidentified Data for purposes of research, development of products and services, enhancement of products and services, incorporation into Training Data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: EverTrue
provenance_date: '2026-11-09'
provider_name: EverTrue
provider_slug: evertrue
slug: evertrue-ai-preferences
source_date: '2026-11-09'
source_filename: evertrue-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.evertrue.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EverTrue\naid: evertrue\nurl: https://www.evertrue.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Customer hereby grants Provider a license giving Provider the right to access, aggregate, compile and utilize\n    Deidentified Data for purposes of research, development of products and services, enhancement of products and\n    services, incorporation into Training Data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.evertrue.com/llms.txt\n  x-probed: https://www.evertrue.com\n"
source_yaml_url: https://artifacts.apis.io/evertrue/ai-preferences/evertrue-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from EverTrue's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Ai Apps
- Fundraising
- Non-Profit
- Donor Management
- Higher Education
- Advancement
- Prospect Research
- Stewardship
---
