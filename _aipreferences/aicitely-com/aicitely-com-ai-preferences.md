---
api_specs:
- filename: aicitely-com-health-api-openapi.yml
  format: yaml
  label: Citely Health API
  slug: aicitely-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicitely-com/openapi/aicitely-com-health-api-openapi.yml
- filename: aicitely-com-public-api-openapi.yml
  format: yaml
  label: Citely Public API
  slug: aicitely-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicitely-com/openapi/aicitely-com-public-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not share access to paid accounts outside your organization or scrape the Service.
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
    llms_txt_url: https://aicitely.com/llms.txt
    x-probed: https://aicitely.com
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
name: Citely
provenance_date: '2026-11-09'
provider_name: Citely
provider_slug: aicitely-com
slug: aicitely-com-ai-preferences
source_date: '2026-11-09'
source_filename: aicitely-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aicitely.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Citely\naid: aicitely-com\nurl: https://aicitely.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You must not share access to paid accounts outside your organization or scrape the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aicitely.com/llms.txt\n  x-probed: https://aicitely.com\n"
source_yaml_url: https://artifacts.apis.io/aicitely-com/ai-preferences/aicitely-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Citely's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Brand Citation
- SEO
- Analytics
---
