---
api_specs:
- filename: gengo-account-api-openapi.yml
  format: yaml
  label: Gengo Account API
  slug: gengo-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-account-api-openapi.yml
- filename: gengo-glossary-api-openapi.yml
  format: yaml
  label: Gengo Glossary API
  slug: gengo-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-glossary-api-openapi.yml
- filename: gengo-job-api-openapi.yml
  format: yaml
  label: Gengo Job API
  slug: gengo-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-job-api-openapi.yml
- filename: gengo-jobs-api-openapi.yml
  format: yaml
  label: Gengo Jobs API
  slug: gengo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-jobs-api-openapi.yml
- filename: gengo-order-api-openapi.yml
  format: yaml
  label: Gengo Order API
  slug: gengo-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-order-api-openapi.yml
- filename: gengo-service-api-openapi.yml
  format: yaml
  label: Gengo Service API
  slug: gengo-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gengo/openapi/gengo-service-api-openapi.yml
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
    llms_txt_url: null
    x-probed: https://gengo.com
  train_ai:
    stance: allowed
    text: we (and those we work with) may use your Client Materials and Translated Works to generally improve the Services (for example, fine tune our turn around time estimates, or improve machine translation and machine learning systems)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gengo
provenance_date: '2026-11-09'
provider_name: Gengo
provider_slug: gengo
slug: gengo-ai-preferences
source_date: '2026-11-09'
source_filename: gengo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gengo.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gengo\naid: gengo\nurl: https://gengo.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: we (and those we work with) may use your Client Materials and Translated Works to generally improve the\n    Services (for example, fine tune our turn around time estimates, or improve machine translation and machine\n    learning systems)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gengo.com\n"
source_yaml_url: https://artifacts.apis.io/gengo/ai-preferences/gengo-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Gengo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Translation
- Localization
- Human Translation
- Language Services
- Internationalization
- Content
- Text
---
