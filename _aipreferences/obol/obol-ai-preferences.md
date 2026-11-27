---
api_specs:
- filename: obol-address-api-openapi.yml
  format: yaml
  label: Obol Address API
  slug: obol-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-address-api-openapi.yml
- filename: obol-cluster-definition-api-openapi.yml
  format: yaml
  label: Obol Cluster Definition API
  slug: obol-cluster-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-cluster-definition-api-openapi.yml
- filename: obol-cluster-effectiveness-api-openapi.yml
  format: yaml
  label: Obol Cluster Effectiveness API
  slug: obol-cluster-effectiveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-cluster-effectiveness-api-openapi.yml
- filename: obol-cluster-lock-api-openapi.yml
  format: yaml
  label: Obol Cluster Lock API
  slug: obol-cluster-lock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-cluster-lock-api-openapi.yml
- filename: obol-deposit-data-api-openapi.yml
  format: yaml
  label: Obol Deposit Data API
  slug: obol-deposit-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-deposit-data-api-openapi.yml
- filename: obol-dv-exit-api-openapi.yml
  format: yaml
  label: Obol DV Exit API
  slug: obol-dv-exit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-dv-exit-api-openapi.yml
- filename: obol-dv-migrate-api-openapi.yml
  format: yaml
  label: Obol DV Migrate API
  slug: obol-dv-migrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-dv-migrate-api-openapi.yml
- filename: obol-fee-recipient-api-openapi.yml
  format: yaml
  label: Obol Fee Recipient API
  slug: obol-fee-recipient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-fee-recipient-api-openapi.yml
- filename: obol-metrics-api-openapi.yml
  format: yaml
  label: Obol Metrics API
  slug: obol-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-metrics-api-openapi.yml
- filename: obol-owr-information-api-openapi.yml
  format: yaml
  label: Obol OWR Information API
  slug: obol-owr-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-owr-information-api-openapi.yml
- filename: obol-positions-api-openapi.yml
  format: yaml
  label: Obol Positions API
  slug: obol-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-positions-api-openapi.yml
- filename: obol-state-api-openapi.yml
  format: yaml
  label: Obol State API
  slug: obol-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-state-api-openapi.yml
- filename: obol-system-api-openapi.yml
  format: yaml
  label: Obol System API
  slug: obol-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-system-api-openapi.yml
- filename: obol-techne-credentials-api-openapi.yml
  format: yaml
  label: Obol Techne Credentials API
  slug: obol-techne-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-techne-credentials-api-openapi.yml
- filename: obol-terms-and-conditions-api-openapi.yml
  format: yaml
  label: Obol Terms And Conditions API
  slug: obol-terms-and-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-terms-and-conditions-api-openapi.yml
- filename: obol-test-api-openapi.yml
  format: yaml
  label: Obol Test API
  slug: obol-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-test-api-openapi.yml
- filename: obol-tvs-api-openapi.yml
  format: yaml
  label: Obol Tvs API
  slug: obol-tvs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obol/openapi/obol-tvs-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawler, scraper, script, browser extension, offline reader, or otherautomated means or interface not authorized by us toaccess the Service or the Obol Protocol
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
    llms_txt_url: https://obol.org/llms.txt
    x-probed: https://obol.org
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
name: Obol
provenance_date: '2026-11-10'
provider_name: Obol
provider_slug: obol
slug: obol-ai-preferences
source_date: '2026-11-10'
source_filename: obol-ai-preferences.yml
source_heading: AI Preferences
source_page: https://obol.org/terms.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Obol\naid: obol\nurl: https://obol.org/terms.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawler, scraper, script, browser extension, offline reader, or otherautomated means\n    or interface not authorized by us toaccess the Service or the Obol Protocol\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://obol.org/llms.txt\n  x-probed: https://obol.org\n"
source_yaml_url: https://artifacts.apis.io/obol/ai-preferences/obol-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Obol's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cryptocurrency
- Ethereum
- Staking
- Distributed Validators
- Blockchain Infrastructure
- Web3
---
