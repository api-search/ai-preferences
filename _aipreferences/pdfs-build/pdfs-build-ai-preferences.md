---
api_specs:
- filename: pdfs-build-delegated-agents-api-openapi.yml
  format: yaml
  label: pdfs-build Delegated agents API
  slug: pdfs-build-delegated-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-delegated-agents-api-openapi.yml
- filename: pdfs-build-embedded-editor-api-openapi.yml
  format: yaml
  label: pdfs-build Embedded editor API
  slug: pdfs-build-embedded-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-embedded-editor-api-openapi.yml
- filename: pdfs-build-legacy-v1-api-openapi.yml
  format: yaml
  label: pdfs-build Legacy v1 API
  slug: pdfs-build-legacy-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-legacy-v1-api-openapi.yml
- filename: pdfs-build-render-jobs-api-openapi.yml
  format: yaml
  label: pdfs-build Render jobs API
  slug: pdfs-build-render-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-render-jobs-api-openapi.yml
- filename: pdfs-build-render-logs-api-openapi.yml
  format: yaml
  label: pdfs-build Render logs API
  slug: pdfs-build-render-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-render-logs-api-openapi.yml
- filename: pdfs-build-rendering-api-openapi.yml
  format: yaml
  label: pdfs-build Rendering API
  slug: pdfs-build-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-rendering-api-openapi.yml
- filename: pdfs-build-template-gallery-api-openapi.yml
  format: yaml
  label: pdfs-build Template gallery API
  slug: pdfs-build-template-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-template-gallery-api-openapi.yml
- filename: pdfs-build-templates-api-openapi.yml
  format: yaml
  label: pdfs-build Templates API
  slug: pdfs-build-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-templates-api-openapi.yml
- filename: pdfs-build-webhooks-api-openapi.yml
  format: yaml
  label: pdfs-build Webhooks API
  slug: pdfs-build-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfs-build/openapi/pdfs-build-webhooks-api-openapi.yml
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
    text: AI gateways and model providers receive request content as described in the Privacy Policy and Subprocessor List ; their processing depends on the selected feature, route, and our applicable provider terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://pdfs.build/llms.txt
    x-probed: https://pdfs.build
  train_ai:
    stance: prohibited
    text: We do not use Customer Content to train AI models developed by us.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: pdfs-build
provenance_date: '2026-11-10'
provider_name: pdfs-build
provider_slug: pdfs-build
slug: pdfs-build-ai-preferences
source_date: '2026-11-10'
source_filename: pdfs-build-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pdfs.build/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: pdfs-build\naid: pdfs-build\nurl: https://pdfs.build/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Content to train AI models developed by us.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI gateways and model providers receive request content as described in the Privacy Policy and Subprocessor\n    List ; their processing depends on the selected feature, route, and our applicable provider terms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://pdfs.build/llms.txt\n  x-probed: https://pdfs.build\n"
source_yaml_url: https://artifacts.apis.io/pdfs-build/ai-preferences/pdfs-build-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from pdfs-build's own page on 2026-11-10.
synthetic: false
tags:
- PDF
- Template Engine
- Rendering
- Software-as-a-Service
- Document Generation
---
