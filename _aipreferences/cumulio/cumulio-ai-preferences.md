---
api_specs:
- filename: cumulio-authorize-api-openapi.yml
  format: yaml
  label: Cumulio Authorize API
  slug: cumulio-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumulio/openapi/cumulio-authorize-api-openapi.yml
- filename: cumulio-datasets-api-openapi.yml
  format: yaml
  label: Cumulio Datasets API
  slug: cumulio-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumulio/openapi/cumulio-datasets-api-openapi.yml
- filename: cumulio-exchange-api-openapi.yml
  format: yaml
  label: Cumulio Exchange API
  slug: cumulio-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumulio/openapi/cumulio-exchange-api-openapi.yml
- filename: cumulio-query-api-openapi.yml
  format: yaml
  label: Cumulio Query API
  slug: cumulio-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cumulio/openapi/cumulio-query-api-openapi.yml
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
    llms_txt_url: https://www.luzmo.com/llms.txt
    x-probed: https://www.luzmo.com
  train_ai:
    stance: prohibited
    text: Luzmo will not use the Customer Data for any purpose other than to ensure performance of this Agreement.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cumulio
provenance_date: '2026-11-09'
provider_name: Cumulio
provider_slug: cumulio
slug: cumulio-ai-preferences
source_date: '2026-11-09'
source_filename: cumulio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.luzmo.com/information-pages/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cumulio\naid: cumulio\nurl: https://www.luzmo.com/information-pages/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Luzmo will not use the Customer Data for any purpose other than to ensure performance of this Agreement.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.luzmo.com/llms.txt\n  x-probed: https://www.luzmo.com\n"
source_yaml_url: https://artifacts.apis.io/cumulio/ai-preferences/cumulio-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Cumulio's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
