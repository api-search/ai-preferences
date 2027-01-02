---
api_specs:
- filename: yubhub-openapi-generated.yml
  format: yaml
  label: YubHub API
  slug: yubhub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yubhub/openapi/_ae-authored/yubhub-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use the Service to scrape or collect data in violation of any third party's terms of service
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
    llms_txt_url: https://yubhub.co/llms.txt
    x-probed: https://yubhub.co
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
name: YubHub
provenance_date: '2026-11-10'
provider_name: YubHub
provider_slug: yubhub
slug: yubhub-ai-preferences
source_date: '2026-11-10'
source_filename: yubhub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yubhub.co/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: YubHub\naid: yubhub\nurl: https://yubhub.co/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use the Service to scrape or collect data in violation of any third party's terms of service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://yubhub.co/llms.txt\n  x-probed: https://yubhub.co\n"
source_yaml_url: https://artifacts.apis.io/yubhub/ai-preferences/yubhub-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from YubHub's own page on 2026-11-10.
synthetic: false
tags:
- Job Feed
- Recruiting
- United Kingdom
- Data Enrichment
---
