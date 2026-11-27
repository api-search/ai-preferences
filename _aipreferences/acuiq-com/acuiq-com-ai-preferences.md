---
api_specs:
- filename: acuiq-com-checkout-api-openapi.yml
  format: yaml
  label: AcuiQ Checkout API
  slug: acuiq-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-checkout-api-openapi.yml
- filename: acuiq-com-corpus-api-openapi.yml
  format: yaml
  label: AcuiQ Corpus API
  slug: acuiq-com-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-corpus-api-openapi.yml
- filename: acuiq-com-llms-txt-api-openapi.yml
  format: yaml
  label: AcuiQ Llms.txt API
  slug: acuiq-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-llms-txt-api-openapi.yml
- filename: acuiq-com-mcp-api-openapi.yml
  format: yaml
  label: AcuiQ MCP API
  slug: acuiq-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-mcp-api-openapi.yml
- filename: acuiq-com-meridians-api-openapi.yml
  format: yaml
  label: AcuiQ Meridians API
  slug: acuiq-com-meridians-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-meridians-api-openapi.yml
- filename: acuiq-com-protocols-api-openapi.yml
  format: yaml
  label: AcuiQ Protocols API
  slug: acuiq-com-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-protocols-api-openapi.yml
- filename: acuiq-com-reviews-api-openapi.yml
  format: yaml
  label: AcuiQ Reviews API
  slug: acuiq-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-reviews-api-openapi.yml
- filename: acuiq-com-symptoms-api-openapi.yml
  format: yaml
  label: AcuiQ Symptoms API
  slug: acuiq-com-symptoms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-symptoms-api-openapi.yml
- filename: acuiq-com-wiki-api-openapi.yml
  format: yaml
  label: AcuiQ Wiki API
  slug: acuiq-com-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acuiq-com/openapi/acuiq-com-wiki-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To collect the corpus in bulk by automated means – scraping the pages or looping the free per-query endpoints to reassemble what the bulk exports and the corpus licence provide
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: in AI retrieval systems
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://acuiq.com/llms.txt
    x-probed: https://acuiq.com
  train_ai:
    stance: allowed
    text: You may copy, adapt, and redistribute it, including commercially and in AI retrieval systems, fine-tuning datasets, and other derivative works, with attribution.
  train_genai:
    stance: allowed
    text: fine-tuning datasets, and other derivative works, with attribution.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AcuiQ
provenance_date: '2026-11-09'
provider_name: AcuiQ
provider_slug: acuiq-com
slug: acuiq-com-ai-preferences
source_date: '2026-11-09'
source_filename: acuiq-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://acuiq.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AcuiQ\naid: acuiq-com\nurl: https://acuiq.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: You may copy, adapt, and redistribute it, including commercially and in AI retrieval systems, fine-tuning\n    datasets, and other derivative works, with attribution.\ntrain_genai:\n  stance: allowed\n  text: fine-tuning datasets, and other derivative works, with attribution.\nai_use:\n  stance: allowed\n  text: in AI retrieval systems\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: To collect the corpus in bulk by automated means – scraping\
  \ the pages or looping the free per-query endpoints\n    to reassemble what the bulk exports and the corpus licence provide\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://acuiq.com/llms.txt\n  x-probed: https://acuiq.com\n"
source_yaml_url: https://artifacts.apis.io/acuiq-com/ai-preferences/acuiq-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from AcuiQ's own page on 2026-11-09.
synthetic: false
tags:
- Health
- Acupuncture
- Data
- Research
- Wellness
---
