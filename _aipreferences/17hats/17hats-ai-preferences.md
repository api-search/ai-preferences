---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: You must be a human being older than 13 years of age, not a “bot” or anything similar.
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
    x-probed: https://www.17hats.com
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
name: 17hats
provenance_date: '2026-11-09'
provider_name: 17hats
provider_slug: 17hats
slug: 17hats-ai-preferences
source_date: '2026-11-09'
source_filename: 17hats-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.17hats.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 17hats\naid: 17hats\nurl: https://www.17hats.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You must be a human being older than 13 years of age, not a “bot” or anything similar.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.17hats.com\n"
source_yaml_url: https://artifacts.apis.io/17hats/ai-preferences/17hats-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from 17hats's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CRM
- Small Business
- Invoicing
- Scheduling
- Bookkeeping
- Workflow Automation
- Payments
- Software-as-a-Service
---
