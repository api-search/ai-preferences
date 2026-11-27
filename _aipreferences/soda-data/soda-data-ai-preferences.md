---
api_specs:
- filename: soda-data-attributes-api-openapi.yml
  format: yaml
  label: Soda Attributes API
  slug: soda-data-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-attributes-api-openapi.yml
- filename: soda-data-checks-api-openapi.yml
  format: yaml
  label: Soda Checks API
  slug: soda-data-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-checks-api-openapi.yml
- filename: soda-data-contracts-api-openapi.yml
  format: yaml
  label: Soda Contracts API
  slug: soda-data-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-contracts-api-openapi.yml
- filename: soda-data-data-standards-api-openapi.yml
  format: yaml
  label: Soda Data Standards API
  slug: soda-data-data-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-data-standards-api-openapi.yml
- filename: soda-data-datasets-api-openapi.yml
  format: yaml
  label: Soda Datasets API
  slug: soda-data-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-datasets-api-openapi.yml
- filename: soda-data-discovered-datasets-api-openapi.yml
  format: yaml
  label: Soda Discovered Datasets API
  slug: soda-data-discovered-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-discovered-datasets-api-openapi.yml
- filename: soda-data-incidents-api-openapi.yml
  format: yaml
  label: Soda Incidents API
  slug: soda-data-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-incidents-api-openapi.yml
- filename: soda-data-licensing-api-openapi.yml
  format: yaml
  label: Soda Licensing API
  slug: soda-data-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-licensing-api-openapi.yml
- filename: soda-data-notification-rules-api-openapi.yml
  format: yaml
  label: Soda Notification Rules API
  slug: soda-data-notification-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-notification-rules-api-openapi.yml
- filename: soda-data-runners-api-openapi.yml
  format: yaml
  label: Soda Runners API
  slug: soda-data-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-runners-api-openapi.yml
- filename: soda-data-scans-api-openapi.yml
  format: yaml
  label: Soda Scans API
  slug: soda-data-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-scans-api-openapi.yml
- filename: soda-data-secrets-api-openapi.yml
  format: yaml
  label: Soda Secrets API
  slug: soda-data-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-secrets-api-openapi.yml
- filename: soda-data-users-api-openapi.yml
  format: yaml
  label: Soda Users API
  slug: soda-data-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-users-api-openapi.yml
- filename: soda-data-utility-api-openapi.yml
  format: yaml
  label: Soda Utility API
  slug: soda-data-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-utility-api-openapi.yml
- filename: soda-data-data-sources-api-openapi.yml
  format: yaml
  label: Soda Data Sources API
  slug: soda-data-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soda-data/openapi/soda-data-data-sources-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Soda may offer features or tools as part of the Service that are powered by artificial intelligence, machine learning, or similar technologies (“AI Features”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://soda.io/llms.txt
    x-probed: https://www.soda.io
  train_ai:
    stance: allowed
    text: Customer acknowledges and agrees that Soda is entitled to use Customer’s and other customers’ Prompts in order to improve the machine learning model converting prompts into checks syntax
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Soda
provenance_date: '2026-11-10'
provider_name: Soda
provider_slug: soda-data
slug: soda-data-ai-preferences
source_date: '2026-11-10'
source_filename: soda-data-ai-preferences.yml
source_heading: AI Preferences
source_page: https://soda.io/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Soda\naid: soda-data\nurl: https://soda.io/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Customer acknowledges and agrees that Soda is entitled to use Customer’s and other customers’ Prompts in\n    order to improve the machine learning model converting prompts into checks syntax\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Soda may offer features or tools as part of the Service that are powered by artificial intelligence, machine\n    learning, or similar technologies (“AI Features”).\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://soda.io/llms.txt\n  x-probed: https://www.soda.io\n"
source_yaml_url: https://artifacts.apis.io/soda-data/ai-preferences/soda-data-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Soda's own page on 2026-11-10.
synthetic: false
tags:
- AIOps
- Data Quality
- Data Observability
- Data Contracts
- Data Governance
- Anomaly Detection
- Data Monitoring
- Data Testing
---
