---
api_specs:
- filename: anteproof-com-account-api-openapi.yml
  format: yaml
  label: Anteproof Account API
  slug: anteproof-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-account-api-openapi.yml
- filename: anteproof-com-anchor-api-openapi.yml
  format: yaml
  label: Anteproof Anchor API
  slug: anteproof-com-anchor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-anchor-api-openapi.yml
- filename: anteproof-com-billing-api-openapi.yml
  format: yaml
  label: Anteproof Billing API
  slug: anteproof-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-billing-api-openapi.yml
- filename: anteproof-com-calibration-api-openapi.yml
  format: yaml
  label: Anteproof Calibration API
  slug: anteproof-com-calibration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-calibration-api-openapi.yml
- filename: anteproof-com-chain-api-openapi.yml
  format: yaml
  label: Anteproof Chain API
  slug: anteproof-com-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-chain-api-openapi.yml
- filename: anteproof-com-coverage-preview-api-openapi.yml
  format: yaml
  label: Anteproof Coverage Preview API
  slug: anteproof-com-coverage-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-coverage-preview-api-openapi.yml
- filename: anteproof-com-digest-api-openapi.yml
  format: yaml
  label: Anteproof Digest API
  slug: anteproof-com-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-digest-api-openapi.yml
- filename: anteproof-com-entities-api-openapi.yml
  format: yaml
  label: Anteproof Entities API
  slug: anteproof-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-entities-api-openapi.yml
- filename: anteproof-com-forecasts-api-openapi.yml
  format: yaml
  label: Anteproof Forecasts API
  slug: anteproof-com-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-forecasts-api-openapi.yml
- filename: anteproof-com-freshness-api-openapi.yml
  format: yaml
  label: Anteproof Freshness API
  slug: anteproof-com-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-freshness-api-openapi.yml
- filename: anteproof-com-me-api-openapi.yml
  format: yaml
  label: Anteproof Me API
  slug: anteproof-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-me-api-openapi.yml
- filename: anteproof-com-proof-api-openapi.yml
  format: yaml
  label: Anteproof Proof API
  slug: anteproof-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-proof-api-openapi.yml
- filename: anteproof-com-questions-api-openapi.yml
  format: yaml
  label: Anteproof Questions API
  slug: anteproof-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-questions-api-openapi.yml
- filename: anteproof-com-risk-api-openapi.yml
  format: yaml
  label: Anteproof Risk API
  slug: anteproof-com-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-risk-api-openapi.yml
- filename: anteproof-com-stats-api-openapi.yml
  format: yaml
  label: Anteproof Stats API
  slug: anteproof-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-stats-api-openapi.yml
- filename: anteproof-com-support-api-openapi.yml
  format: yaml
  label: Anteproof Support API
  slug: anteproof-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anteproof-com/openapi/anteproof-com-support-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may use the Service for your own information, research, engineering and internal business purposes, including inside tools and agents you run.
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
    x-probed: https://anteproof.com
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
name: Anteproof
provenance_date: '2026-11-09'
provider_name: Anteproof
provider_slug: anteproof-com
slug: anteproof-com-ai-preferences
source_date: '2026-11-09'
source_filename: anteproof-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anteproof.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anteproof\naid: anteproof-com\nurl: https://anteproof.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may use the Service for your own information, research, engineering and internal business purposes,\n    including inside tools and agents you run.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://anteproof.com\n"
source_yaml_url: https://artifacts.apis.io/anteproof-com/ai-preferences/anteproof-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Anteproof's own page on 2026-11-09.
synthetic: false
tags:
- Dependency
- Risk Management
- Analytics
- Open Source
- Software
---
