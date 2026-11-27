---
api_specs:
- filename: heymarvin-openapi-generated.yml
  format: yaml
  label: HeyMarvin API
  slug: heymarvin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heymarvin/openapi/_ae-authored/heymarvin-openapi-generated.yml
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
    content_signals: true
    llms_txt_url: https://heymarvin.com/llms.txt
    x-probed: https://heymarvin.com
  train_ai:
    stance: allowed
    text: Customer agrees that Marvin is hereby granted the right to retain and use (during and after the term hereof) Customer Data to train its algorithms internally through machine learning techniques for such purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HeyMarvin
provenance_date: '2026-11-09'
provider_name: HeyMarvin
provider_slug: heymarvin
slug: heymarvin-ai-preferences
source_date: '2026-11-09'
source_filename: heymarvin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://heymarvin.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HeyMarvin\naid: heymarvin\nurl: https://heymarvin.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Customer agrees that Marvin is hereby granted the right to retain and use (during and after the term hereof)\n    Customer Data to train its algorithms internally through machine learning techniques for such purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n \
  \ aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://heymarvin.com/llms.txt\n  x-probed: https://heymarvin.com\n"
source_yaml_url: https://artifacts.apis.io/heymarvin/ai-preferences/heymarvin-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from HeyMarvin's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Customer Insights
- Analytics
- Software-as-a-Service
- Platform
---
