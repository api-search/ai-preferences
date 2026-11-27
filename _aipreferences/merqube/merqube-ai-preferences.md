---
api_specs:
- filename: merqube-helper-api-openapi.yml
  format: yaml
  label: MerQube Helper API
  slug: merqube-helper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-helper-api-openapi.yml
- filename: merqube-identifier-api-openapi.yml
  format: yaml
  label: MerQube Identifier API
  slug: merqube-identifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-identifier-api-openapi.yml
- filename: merqube-index-api-openapi.yml
  format: yaml
  label: MerQube Index API
  slug: merqube-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-index-api-openapi.yml
- filename: merqube-legacy-equity-security-api-openapi.yml
  format: yaml
  label: MerQube Legacy Equity Security API
  slug: merqube-legacy-equity-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-legacy-equity-security-api-openapi.yml
- filename: merqube-options-api-openapi.yml
  format: yaml
  label: MerQube Options API
  slug: merqube-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-options-api-openapi.yml
- filename: merqube-portfolio-handler-api-openapi.yml
  format: yaml
  label: MerQube Portfolio Handler API
  slug: merqube-portfolio-handler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-portfolio-handler-api-openapi.yml
- filename: merqube-security-api-openapi.yml
  format: yaml
  label: MerQube Security API
  slug: merqube-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-security-api-openapi.yml
- filename: merqube-security-list-api-openapi.yml
  format: yaml
  label: MerQube Security List API
  slug: merqube-security-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-security-list-api-openapi.yml
- filename: merqube-merqube-api-api-openapi.yml
  format: yaml
  label: MerQube MerQube API
  slug: merqube-merqube-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-merqube-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Involves scraping, data mining, or unauthorized extraction of Website data.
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
    llms_txt_url: null
    x-probed: https://merqube.com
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
name: MerQube
provenance_date: '2026-11-10'
provider_name: MerQube
provider_slug: merqube
slug: merqube-ai-preferences
source_date: '2026-11-10'
source_filename: merqube-ai-preferences.yml
source_heading: AI Preferences
source_page: https://merqube.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MerQube\naid: merqube\nurl: https://merqube.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Involves scraping, data mining, or unauthorized extraction of Website data.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://merqube.com\n"
source_yaml_url: https://artifacts.apis.io/merqube/ai-preferences/merqube-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from MerQube's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Financial Services
- Index Data
- Market Data
- Capital Markets
- investment-strategies
- Asset Management
- ETFs
- Structured Products
- Quantitative Finance
- OpenAPI
---
