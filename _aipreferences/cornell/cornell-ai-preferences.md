---
api_specs:
- filename: cornell-library-catalog-api-openapi.yml
  format: yaml
  label: Cornell University Library Catalog Search API
  slug: library-catalog
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cornell/openapi/cornell-library-catalog-api-openapi.yml
- filename: cornell-cugir-api-openapi.yml
  format: yaml
  label: Cornell University Cugir API
  slug: cornell-cugir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cornell/openapi/cornell-cugir-api-openapi.yml
- filename: cornell-config-api-openapi.yml
  format: yaml
  label: Cornell University Config API
  slug: cornell-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cornell/openapi/cornell-config-api-openapi.yml
- filename: cornell-search-api-openapi.yml
  format: yaml
  label: Cornell University Search API
  slug: cornell-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cornell/openapi/cornell-search-api-openapi.yml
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
    stance: conditional
    text: If you are using public generative AI tools, you cannot enter any Cornell information, or another person's information, that is confidential, proprietary, subject to federal or state regulations, or otherwise considered sensitive or restricted.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.cornell.edu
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
name: Cornell University
provenance_date: '2026-11-09'
provider_name: Cornell University
provider_slug: cornell
slug: cornell-ai-preferences
source_date: '2026-11-09'
source_filename: cornell-ai-preferences.yml
source_heading: AI Preferences
source_page: https://it.cornell.edu/ai-strategy/ai-guidelines
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cornell University\naid: cornell\nurl: https://it.cornell.edu/ai-strategy/ai-guidelines\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you are using public generative AI tools, you cannot enter any Cornell information, or another person's\n    information, that is confidential, proprietary, subject to federal or state regulations, or otherwise considered\n    sensitive or restricted.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cornell.edu\n"
source_yaml_url: https://artifacts.apis.io/cornell/ai-preferences/cornell-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Cornell University's own page on 2026-11-09.
synthetic: false
tags:
- University
- Higher Education
- Education
- Ivy League
- United States
- Course Catalog
- Library
- Research Data
- Geospatial
- Identity Federation
---
