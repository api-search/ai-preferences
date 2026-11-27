---
api_specs:
- filename: deepinquiry-facts-api-openapi.yml
  format: yaml
  label: DeepInquiry Verified Facts API (Machine Accountability Corp) Facts API
  slug: deepinquiry-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepinquiry/openapi/deepinquiry-facts-api-openapi.yml
- filename: deepinquiry-search-api-openapi.yml
  format: yaml
  label: DeepInquiry Verified Facts API (Machine Accountability Corp) Search API
  slug: deepinquiry-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepinquiry/openapi/deepinquiry-search-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: The Service is designed for automated use through the documented API endpoints under a valid API Key.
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
    llms_txt_url: https://www.deepinquiry.ai/llms.txt
    x-probed: https://www.deepinquiry.ai
  train_ai:
    stance: conditional
    text: Use the Service or the Content to build, train, fine-tune, or evaluate a competing fact-verification database, model, or API.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DeepInquiry Verified Facts API (Machine Accountability Corp)
provenance_date: '2026-11-09'
provider_name: DeepInquiry Verified Facts API (Machine Accountability Corp)
provider_slug: deepinquiry
slug: deepinquiry-ai-preferences
source_date: '2026-11-09'
source_filename: deepinquiry-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.deepinquiry.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeepInquiry Verified Facts API (Machine Accountability Corp)\naid: deepinquiry\nurl: https://www.deepinquiry.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Service or the Content to build, train, fine-tune, or evaluate a competing fact-verification database,\n    model, or API.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: The Service is designed for automated use through the documented API endpoints under a valid API Key.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.deepinquiry.ai/llms.txt\n  x-probed: https://www.deepinquiry.ai\n"
source_yaml_url: https://artifacts.apis.io/deepinquiry/ai-preferences/deepinquiry-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from DeepInquiry Verified Facts API (Machine Accountability Corp)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Facts
- Verification
- Data
---
