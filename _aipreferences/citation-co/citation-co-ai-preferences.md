---
api_specs:
- filename: citation-co-balance-api-openapi.yml
  format: yaml
  label: Citation Balance API
  slug: citation-co-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-balance-api-openapi.yml
- filename: citation-co-checks-api-openapi.yml
  format: yaml
  label: Citation Checks API
  slug: citation-co-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-checks-api-openapi.yml
- filename: citation-co-documents-api-openapi.yml
  format: yaml
  label: Citation Documents API
  slug: citation-co-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-documents-api-openapi.yml
- filename: citation-co-events-api-openapi.yml
  format: yaml
  label: Citation Events API
  slug: citation-co-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-events-api-openapi.yml
- filename: citation-co-exports-api-openapi.yml
  format: yaml
  label: Citation Exports API
  slug: citation-co-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-exports-api-openapi.yml
- filename: citation-co-files-api-openapi.yml
  format: yaml
  label: Citation Files API
  slug: citation-co-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-files-api-openapi.yml
- filename: citation-co-imports-api-openapi.yml
  format: yaml
  label: Citation Imports API
  slug: citation-co-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-imports-api-openapi.yml
- filename: citation-co-jobs-api-openapi.yml
  format: yaml
  label: Citation Jobs API
  slug: citation-co-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-jobs-api-openapi.yml
- filename: citation-co-ledger-api-openapi.yml
  format: yaml
  label: Citation Ledger API
  slug: citation-co-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-ledger-api-openapi.yml
- filename: citation-co-me-api-openapi.yml
  format: yaml
  label: Citation Me API
  slug: citation-co-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-me-api-openapi.yml
- filename: citation-co-pricing-api-openapi.yml
  format: yaml
  label: Citation Pricing API
  slug: citation-co-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-pricing-api-openapi.yml
- filename: citation-co-sources-api-openapi.yml
  format: yaml
  label: Citation Sources API
  slug: citation-co-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-sources-api-openapi.yml
- filename: citation-co-webhooks-api-openapi.yml
  format: yaml
  label: Citation Webhooks API
  slug: citation-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-webhooks-api-openapi.yml
- filename: citation-co-write-api-openapi.yml
  format: yaml
  label: Citation Write API
  slug: citation-co-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citation-co/openapi/citation-co-write-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: run unauthorised automated extraction.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When you use a feature that sends data to a provider, the processing described in our Privacy policy applies.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://citation.co/llms.txt
    x-probed: https://citation.co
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
name: Citation
provenance_date: '2026-11-09'
provider_name: Citation
provider_slug: citation-co
slug: citation-co-ai-preferences
source_date: '2026-11-09'
source_filename: citation-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://citation.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Citation\naid: citation-co\nurl: https://citation.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When you use a feature that sends data to a provider, the processing described in our Privacy policy applies.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: run unauthorised automated extraction.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://citation.co/llms.txt\n  x-probed: https://citation.co\n"
source_yaml_url: https://artifacts.apis.io/citation-co/ai-preferences/citation-co-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Citation's own page on 2026-11-09.
synthetic: false
tags:
- Citations
- Bibliography
- Writing Tool
- Academic
- Productivity
---
