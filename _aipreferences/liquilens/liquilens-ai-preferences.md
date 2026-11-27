---
api_specs:
- filename: liquilens-agent-query-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Agent Query API
  slug: liquilens-agent-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-agent-query-api-openapi.yml
- filename: liquilens-agent-review-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Agent Review API
  slug: liquilens-agent-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-agent-review-api-openapi.yml
- filename: liquilens-applications-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Applications API
  slug: liquilens-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-applications-api-openapi.yml
- filename: liquilens-datasets-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Datasets API
  slug: liquilens-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-datasets-api-openapi.yml
- filename: liquilens-financial-evidence-for-openbb-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Financial Evidence For OpenBB API
  slug: liquilens-financial-evidence-for-openbb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-financial-evidence-for-openbb-api-openapi.yml
- filename: liquilens-funding-review-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Funding Review API
  slug: liquilens-funding-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-funding-review-api-openapi.yml
- filename: liquilens-funding-review-csv-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Funding Review.csv API
  slug: liquilens-funding-review-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-funding-review-csv-api-openapi.yml
- filename: liquilens-guide-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Guide API
  slug: liquilens-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-guide-api-openapi.yml
- filename: liquilens-healthz-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Healthz API
  slug: liquilens-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-healthz-api-openapi.yml
- filename: liquilens-packet-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Packet API
  slug: liquilens-packet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-packet-api-openapi.yml
- filename: liquilens-query-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Query API
  slug: liquilens-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-query-api-openapi.yml
- filename: liquilens-release-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Release API
  slug: liquilens-release-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-release-api-openapi.yml
- filename: liquilens-sources-api-openapi.yml
  format: yaml
  label: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs Sources API
  slug: liquilens-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquilens/openapi/liquilens-sources-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: call the public endpoints for research and evaluation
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
    llms_txt_url: https://liquilens.in/llms.txt
    x-probed: https://liquilens.in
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
name: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs
provenance_date: '2026-11-09'
provider_name: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs
provider_slug: liquilens
slug: liquilens-ai-preferences
source_date: '2026-11-09'
source_filename: liquilens-ai-preferences.yml
source_heading: AI Preferences
source_page: https://liquilens.in/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs\naid: liquilens\nurl: https://liquilens.in/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: call the public endpoints for research and evaluation\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://liquilens.in/llms.txt\n  x-probed:\
  \ https://liquilens.in\n"
source_yaml_url: https://artifacts.apis.io/liquilens/ai-preferences/liquilens-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LIQUILENS PRIVATE LIMITED -- LiquiLens financial research APIs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Research
- Data
---
