---
api_specs:
- filename: disban-io-auth-api-openapi.yml
  format: yaml
  label: disban-io Auth API
  slug: disban-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-auth-api-openapi.yml
- filename: disban-io-batch-api-openapi.yml
  format: yaml
  label: disban-io Batch API
  slug: disban-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-batch-api-openapi.yml
- filename: disban-io-check-api-openapi.yml
  format: yaml
  label: disban-io Check API
  slug: disban-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-check-api-openapi.yml
- filename: disban-io-features-api-openapi.yml
  format: yaml
  label: disban-io Features API
  slug: disban-io-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-features-api-openapi.yml
- filename: disban-io-keys-api-openapi.yml
  format: yaml
  label: disban-io Keys API
  slug: disban-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-keys-api-openapi.yml
- filename: disban-io-plans-api-openapi.yml
  format: yaml
  label: disban-io Plans API
  slug: disban-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-plans-api-openapi.yml
- filename: disban-io-referrals-api-openapi.yml
  format: yaml
  label: disban-io Referrals API
  slug: disban-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-referrals-api-openapi.yml
- filename: disban-io-subscription-api-openapi.yml
  format: yaml
  label: disban-io Subscription API
  slug: disban-io-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-subscription-api-openapi.yml
- filename: disban-io-webhooks-api-openapi.yml
  format: yaml
  label: disban-io Webhooks API
  slug: disban-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disban-io/openapi/disban-io-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: conditional
    text: Agent-driven activation requires the account owner’s authorization and email verification.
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
    llms_txt_url: https://disban.io/llms.txt
    x-probed: https://disban.io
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
name: disban-io
provenance_date: '2026-11-09'
provider_name: disban-io
provider_slug: disban-io
slug: disban-io-ai-preferences
source_date: '2026-11-09'
source_filename: disban-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://disban.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: disban-io\naid: disban-io\nurl: https://disban.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Agent-driven activation requires the account owner’s authorization and email verification.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://disban.io/llms.txt\n  x-probed: https://disban.io\n"
source_yaml_url: https://artifacts.apis.io/disban-io/ai-preferences/disban-io-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from disban-io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Email
- Disposable Email
- Security
- Fraud Prevention
---
