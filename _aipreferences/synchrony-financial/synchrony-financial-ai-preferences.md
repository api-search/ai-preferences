---
api_specs:
- filename: synchrony-financial-applications-api-openapi.yml
  format: yaml
  label: Synchrony Financial Applications API
  slug: synchrony-financial-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchrony-financial/openapi/synchrony-financial-applications-api-openapi.yml
- filename: synchrony-financial-decisions-api-openapi.yml
  format: yaml
  label: Synchrony Financial Decisions API
  slug: synchrony-financial-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchrony-financial/openapi/synchrony-financial-decisions-api-openapi.yml
- filename: synchrony-financial-payments-api-openapi.yml
  format: yaml
  label: Synchrony Financial Payments API
  slug: synchrony-financial-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchrony-financial/openapi/synchrony-financial-payments-api-openapi.yml
- filename: synchrony-financial-preapprovals-api-openapi.yml
  format: yaml
  label: Synchrony Financial Preapprovals API
  slug: synchrony-financial-preapprovals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchrony-financial/openapi/synchrony-financial-preapprovals-api-openapi.yml
- filename: synchrony-financial-preauthorizations-api-openapi.yml
  format: yaml
  label: Synchrony Financial Preauthorizations API
  slug: synchrony-financial-preauthorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchrony-financial/openapi/synchrony-financial-preauthorizations-api-openapi.yml
- filename: synchrony-financial-purchases-api-openapi.yml
  format: yaml
  label: Synchrony Financial Purchases API
  slug: synchrony-financial-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchrony-financial/openapi/synchrony-financial-purchases-api-openapi.yml
- filename: synchrony-financial-refunds-api-openapi.yml
  format: yaml
  label: Synchrony Financial Refunds API
  slug: synchrony-financial-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchrony-financial/openapi/synchrony-financial-refunds-api-openapi.yml
- filename: synchrony-financial-reversals-api-openapi.yml
  format: yaml
  label: Synchrony Financial Reversals API
  slug: synchrony-financial-reversals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchrony-financial/openapi/synchrony-financial-reversals-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application or other device to retrieve or index any portion of the Materials, Developer Portal, or Platform
  agent_onboarding:
    stance: prohibited
    text: use any automated means to create any user accounts (including Sandbox accounts)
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
    x-probed: https://www.synchrony.com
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
name: Synchrony Financial
provenance_date: '2026-11-10'
provider_name: Synchrony Financial
provider_slug: synchrony-financial
slug: synchrony-financial-ai-preferences
source_date: '2026-11-10'
source_filename: synchrony-financial-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.syf.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Synchrony Financial\naid: synchrony-financial\nurl: https://developer.syf.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use any automated means to create any user accounts (including Sandbox accounts)\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application or other device to retrieve or index any portion\n    of the Materials, Developer Portal, or Platform\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.synchrony.com\n"
source_yaml_url: https://artifacts.apis.io/synchrony-financial/ai-preferences/synchrony-financial-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Synchrony Financial's own page on 2026-11-10.
synthetic: false
tags:
- Financial Services
- Credit
- Payments
- Consumer Finance
- Retail Finance
---
