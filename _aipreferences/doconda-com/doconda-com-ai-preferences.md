---
api_specs:
- filename: doconda-com-dashboard-api-openapi.yml
  format: yaml
  label: doconda-com Dashboard API
  slug: doconda-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconda-com/openapi/doconda-com-dashboard-api-openapi.yml
- filename: doconda-com-documents-api-openapi.yml
  format: yaml
  label: doconda-com Documents API
  slug: doconda-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconda-com/openapi/doconda-com-documents-api-openapi.yml
- filename: doconda-com-editor-api-openapi.yml
  format: yaml
  label: doconda-com Editor API
  slug: doconda-com-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconda-com/openapi/doconda-com-editor-api-openapi.yml
- filename: doconda-com-files-api-openapi.yml
  format: yaml
  label: doconda-com Files API
  slug: doconda-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconda-com/openapi/doconda-com-files-api-openapi.yml
- filename: doconda-com-webhooks-api-openapi.yml
  format: yaml
  label: doconda-com Webhooks API
  slug: doconda-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doconda-com/openapi/doconda-com-webhooks-api-openapi.yml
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
    text: If a user uses the AI assistant, the document text and their request are sent to Doconda only to make that change with AI models that run in the European Union, and are not stored;
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://doconda.com/llms.txt
    x-probed: https://doconda.com
  train_ai:
    stance: prohibited
    text: We do not use customer content to train artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: doconda-com
provenance_date: '2026-11-09'
provider_name: doconda-com
provider_slug: doconda-com
slug: doconda-com-ai-preferences
source_date: '2026-11-09'
source_filename: doconda-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://doconda.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: doconda-com\naid: doconda-com\nurl: https://doconda.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use customer content to train artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: If a user uses the AI assistant, the document text and their request are sent to Doconda only to make that\n    change with AI models that run in the European Union, and are not stored;\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://doconda.com/llms.txt\n  x-probed: https://doconda.com\n"
source_yaml_url: https://artifacts.apis.io/doconda-com/ai-preferences/doconda-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from doconda-com's own page on 2026-11-09.
synthetic: false
tags:
- Document Generation
- Conversion
- Automation
- Artificial Intelligence
---
