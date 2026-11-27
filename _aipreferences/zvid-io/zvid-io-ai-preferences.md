---
api_specs:
- filename: zvid-io-api-keys-api-openapi.yml
  format: yaml
  label: zvid-io API Keys API
  slug: zvid-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-api-keys-api-openapi.yml
- filename: zvid-io-authoring-api-openapi.yml
  format: yaml
  label: zvid-io Authoring API
  slug: zvid-io-authoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-authoring-api-openapi.yml
- filename: zvid-io-bulk-render-api-openapi.yml
  format: yaml
  label: zvid-io Bulk Render API
  slug: zvid-io-bulk-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-bulk-render-api-openapi.yml
- filename: zvid-io-credits-api-openapi.yml
  format: yaml
  label: zvid-io Credits API
  slug: zvid-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-credits-api-openapi.yml
- filename: zvid-io-library-api-openapi.yml
  format: yaml
  label: zvid-io Library API
  slug: zvid-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-library-api-openapi.yml
- filename: zvid-io-projects-api-openapi.yml
  format: yaml
  label: zvid-io Projects API
  slug: zvid-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-projects-api-openapi.yml
- filename: zvid-io-render-api-openapi.yml
  format: yaml
  label: zvid-io Render API
  slug: zvid-io-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-render-api-openapi.yml
- filename: zvid-io-stock-api-openapi.yml
  format: yaml
  label: zvid-io Stock API
  slug: zvid-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-stock-api-openapi.yml
- filename: zvid-io-templates-api-openapi.yml
  format: yaml
  label: zvid-io Templates API
  slug: zvid-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-templates-api-openapi.yml
- filename: zvid-io-uploads-api-openapi.yml
  format: yaml
  label: zvid-io Uploads API
  slug: zvid-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-uploads-api-openapi.yml
- filename: zvid-io-user-api-openapi.yml
  format: yaml
  label: zvid-io User API
  slug: zvid-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-user-api-openapi.yml
- filename: zvid-io-webhooks-api-openapi.yml
  format: yaml
  label: zvid-io Webhooks API
  slug: zvid-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-webhooks-api-openapi.yml
- filename: zvid-io-zvid-api-api-openapi.yml
  format: yaml
  label: zvid-io Zvid API
  slug: zvid-io-zvid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zvid-io/openapi/zvid-io-zvid-api-api-openapi.yml
claim_count: 1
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
    llms_txt_url: https://zvid.io/llms.txt
    x-probed: https://zvid.io
  train_ai:
    stance: conditional
    text: We do not use Your Content to train generic models for third parties, including in de-identified or aggregated form.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: zvid-io
provenance_date: '2026-11-10'
provider_name: zvid-io
provider_slug: zvid-io
slug: zvid-io-ai-preferences
source_date: '2026-11-10'
source_filename: zvid-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zvid.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: zvid-io\naid: zvid-io\nurl: https://zvid.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use Your Content to train generic models for third parties, including in de-identified or aggregated\n    form.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://zvid.io/llms.txt\n \
  \ x-probed: https://zvid.io\n"
source_yaml_url: https://artifacts.apis.io/zvid-io/ai-preferences/zvid-io-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from zvid-io's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Video
- Automation
- Media
---
