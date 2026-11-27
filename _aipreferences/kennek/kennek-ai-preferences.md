---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not use or attempt to use any automated program (including, without limitation, any spider or other web crawler) to access our system or this Site.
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
    llms_txt_url: https://kennek.ai/llms.txt
    x-probed: https://kennek.io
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
name: Kennek
provenance_date: '2026-11-09'
provider_name: Kennek
provider_slug: kennek
slug: kennek-ai-preferences
source_date: '2026-11-09'
source_filename: kennek-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kennek.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kennek\naid: kennek\nurl: https://kennek.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You must not use or attempt to use any automated program (including, without limitation, any spider or other\n    web crawler) to access our system or this Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://kennek.ai/llms.txt\n  x-probed: https://kennek.io\n"
source_yaml_url: https://artifacts.apis.io/kennek/ai-preferences/kennek-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Kennek's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Lending
- Loan Management
- Loan Servicing
- Loan Origination
- Financial Services
- Software-as-a-Service
---
