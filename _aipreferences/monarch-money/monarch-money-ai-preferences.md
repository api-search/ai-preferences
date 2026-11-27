---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Accesses the Services or content therein programmatically by macro or other automated means; or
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
    llms_txt_url: https://www.monarch.com/llms.txt
    x-probed: https://www.monarch.com
  train_ai:
    stance: prohibited
    text: Use the Services, any artificial intelligence models of MM, or any Output (as defined below) to develop or train any artificial intelligence or machine learning model, or related products or services, whether competitive with MM’s products and services or not;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Monarch Money
provenance_date: '2026-11-10'
provider_name: Monarch Money
provider_slug: monarch-money
slug: monarch-money-ai-preferences
source_date: '2026-11-10'
source_filename: monarch-money-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.monarch.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Monarch Money\naid: monarch-money\nurl: https://www.monarch.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Services, any artificial intelligence models of MM, or any Output (as defined below) to develop\n    or train any artificial intelligence or machine learning model, or related products or services, whether competitive\n    with MM’s products and services or not;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Accesses the\
  \ Services or content therein programmatically by macro or other automated means; or\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.monarch.com/llms.txt\n  x-probed: https://www.monarch.com\n"
source_yaml_url: https://artifacts.apis.io/monarch-money/ai-preferences/monarch-money-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Monarch Money's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Personal Finance
- Budgeting
- Money Management
- Consumer
- Trust Center
---
