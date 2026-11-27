---
api_specs:
- filename: apinizer-endpoints-api-openapi.yml
  format: yaml
  label: Apinizer Endpoints API
  slug: apinizer-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apinizer/openapi/apinizer-endpoints-api-openapi.yml
- filename: apinizer-gateways-api-openapi.yml
  format: yaml
  label: Apinizer Gateways API
  slug: apinizer-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apinizer/openapi/apinizer-gateways-api-openapi.yml
- filename: apinizer-monitoring-api-openapi.yml
  format: yaml
  label: Apinizer Monitoring API
  slug: apinizer-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apinizer/openapi/apinizer-monitoring-api-openapi.yml
- filename: apinizer-policies-api-openapi.yml
  format: yaml
  label: Apinizer Policies API
  slug: apinizer-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apinizer/openapi/apinizer-policies-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, reverse-engineer, or systematically copy the website without written permission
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
    llms_txt_url: https://apinizer.com/llms.txt
    x-probed: https://apinizer.com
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
name: Apinizer
provenance_date: '2026-11-09'
provider_name: Apinizer
provider_slug: apinizer
slug: apinizer-ai-preferences
source_date: '2026-11-09'
source_filename: apinizer-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apinizer.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Apinizer\naid: apinizer\nurl: https://apinizer.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, reverse-engineer, or systematically copy the website without written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://apinizer.com/llms.txt\n  x-probed: https://apinizer.com\n"
source_yaml_url: https://artifacts.apis.io/apinizer/ai-preferences/apinizer-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Apinizer's own page on 2026-11-09.
synthetic: false
tags:
- API Gateway
- API Management
- API Monitoring
- API Security
- Policies
---
