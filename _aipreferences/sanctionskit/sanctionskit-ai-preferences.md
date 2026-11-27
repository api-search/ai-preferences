---
api_specs:
- filename: sanctionskit-batches-and-files-api-openapi.yml
  format: yaml
  label: SanctionsKit Batches and files API
  slug: sanctionskit-batches-and-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-batches-and-files-api-openapi.yml
- filename: sanctionskit-counterparties-api-openapi.yml
  format: yaml
  label: SanctionsKit Counterparties API
  slug: sanctionskit-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-counterparties-api-openapi.yml
- filename: sanctionskit-monitoring-api-openapi.yml
  format: yaml
  label: SanctionsKit Monitoring API
  slug: sanctionskit-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-monitoring-api-openapi.yml
- filename: sanctionskit-reports-api-openapi.yml
  format: yaml
  label: SanctionsKit Reports API
  slug: sanctionskit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-reports-api-openapi.yml
- filename: sanctionskit-review-evidence-api-openapi.yml
  format: yaml
  label: SanctionsKit Review evidence API
  slug: sanctionskit-review-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-review-evidence-api-openapi.yml
- filename: sanctionskit-screening-and-evidence-api-openapi.yml
  format: yaml
  label: SanctionsKit Screening and evidence API
  slug: sanctionskit-screening-and-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-screening-and-evidence-api-openapi.yml
- filename: sanctionskit-screening-policies-api-openapi.yml
  format: yaml
  label: SanctionsKit Screening policies API
  slug: sanctionskit-screening-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-screening-policies-api-openapi.yml
- filename: sanctionskit-source-discovery-api-openapi.yml
  format: yaml
  label: SanctionsKit Source discovery API
  slug: sanctionskit-source-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-source-discovery-api-openapi.yml
- filename: sanctionskit-usage-api-openapi.yml
  format: yaml
  label: SanctionsKit Usage API
  slug: sanctionskit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-usage-api-openapi.yml
- filename: sanctionskit-webhooks-api-openapi.yml
  format: yaml
  label: SanctionsKit Webhooks API
  slug: sanctionskit-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sanctionskit/openapi/sanctionskit-webhooks-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.sanctionskit.com/llms.txt
    x-probed: https://www.sanctionskit.com
  train_ai:
    stance: prohibited
    text: It does not authorize us to sell Customer Data, publish your private screening activity, or use Customer Data to train general-purpose AI models.
  train_genai:
    stance: prohibited
    text: It does not authorize us to sell Customer Data, publish your private screening activity, or use Customer Data to train general-purpose AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SanctionsKit
provenance_date: '2026-11-10'
provider_name: SanctionsKit
provider_slug: sanctionskit
slug: sanctionskit-ai-preferences
source_date: '2026-11-10'
source_filename: sanctionskit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sanctionskit.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SanctionsKit\naid: sanctionskit\nurl: https://www.sanctionskit.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: It does not authorize us to sell Customer Data, publish your private screening activity, or use Customer\n    Data to train general-purpose AI models.\ntrain_genai:\n  stance: prohibited\n  text: It does not authorize us to sell Customer Data, publish your private screening activity, or use Customer\n    Data to train general-purpose AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sanctionskit.com/llms.txt\n  x-probed: https://www.sanctionskit.com\n"
source_yaml_url: https://artifacts.apis.io/sanctionskit/ai-preferences/sanctionskit-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from SanctionsKit's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Sanctions
- Compliance
- Screening
- Fintech
---
