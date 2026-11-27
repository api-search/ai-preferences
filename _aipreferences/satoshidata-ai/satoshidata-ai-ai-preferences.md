---
api_specs:
- filename: satoshidata-ai-batch-api-openapi.yml
  format: yaml
  label: satoshidata-ai Batch API
  slug: satoshidata-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-batch-api-openapi.yml
- filename: satoshidata-ai-billing-api-openapi.yml
  format: yaml
  label: satoshidata-ai Billing API
  slug: satoshidata-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-billing-api-openapi.yml
- filename: satoshidata-ai-chain-api-openapi.yml
  format: yaml
  label: satoshidata-ai Chain API
  slug: satoshidata-ai-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-chain-api-openapi.yml
- filename: satoshidata-ai-community-api-openapi.yml
  format: yaml
  label: satoshidata-ai Community API
  slug: satoshidata-ai-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-community-api-openapi.yml
- filename: satoshidata-ai-discovery-api-openapi.yml
  format: yaml
  label: satoshidata-ai Discovery API
  slug: satoshidata-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-discovery-api-openapi.yml
- filename: satoshidata-ai-entities-api-openapi.yml
  format: yaml
  label: satoshidata-ai Entities API
  slug: satoshidata-ai-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-entities-api-openapi.yml
- filename: satoshidata-ai-feedback-api-openapi.yml
  format: yaml
  label: satoshidata-ai Feedback API
  slug: satoshidata-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-feedback-api-openapi.yml
- filename: satoshidata-ai-health-api-openapi.yml
  format: yaml
  label: satoshidata-ai Health API
  slug: satoshidata-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-health-api-openapi.yml
- filename: satoshidata-ai-labels-api-openapi.yml
  format: yaml
  label: satoshidata-ai Labels API
  slug: satoshidata-ai-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-labels-api-openapi.yml
- filename: satoshidata-ai-market-api-openapi.yml
  format: yaml
  label: satoshidata-ai Market API
  slug: satoshidata-ai-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-market-api-openapi.yml
- filename: satoshidata-ai-metrics-api-openapi.yml
  format: yaml
  label: satoshidata-ai Metrics API
  slug: satoshidata-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-metrics-api-openapi.yml
- filename: satoshidata-ai-risk-api-openapi.yml
  format: yaml
  label: satoshidata-ai Risk API
  slug: satoshidata-ai-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-risk-api-openapi.yml
- filename: satoshidata-ai-sanctions-api-openapi.yml
  format: yaml
  label: satoshidata-ai Sanctions API
  slug: satoshidata-ai-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-sanctions-api-openapi.yml
- filename: satoshidata-ai-timestamping-api-openapi.yml
  format: yaml
  label: satoshidata-ai Timestamping API
  slug: satoshidata-ai-timestamping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-timestamping-api-openapi.yml
- filename: satoshidata-ai-wallets-api-openapi.yml
  format: yaml
  label: satoshidata-ai Wallets API
  slug: satoshidata-ai-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satoshidata-ai/openapi/satoshidata-ai-wallets-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use the Service to build a competing labeling/verdict product by systematic extraction.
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
    llms_txt_url: https://satoshidata.ai/llms.txt
    x-probed: https://satoshidata.ai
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
name: satoshidata-ai
provenance_date: '2026-11-10'
provider_name: satoshidata-ai
provider_slug: satoshidata-ai
slug: satoshidata-ai-ai-preferences
source_date: '2026-11-10'
source_filename: satoshidata-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://satoshidata.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: satoshidata-ai\naid: satoshidata-ai\nurl: https://satoshidata.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use the Service to build a competing labeling/verdict product by systematic extraction.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://satoshidata.ai/llms.txt\n\
  \  x-probed: https://satoshidata.ai\n"
source_yaml_url: https://artifacts.apis.io/satoshidata-ai/ai-preferences/satoshidata-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from satoshidata-ai's own page on 2026-11-10.
synthetic: false
tags:
- Bitcoin
- Artificial Intelligence
- Finance
- Chain-Intelligence
- Company
---
