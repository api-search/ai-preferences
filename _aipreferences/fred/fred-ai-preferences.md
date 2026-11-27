---
api_specs:
- filename: fred-categories-api-openapi.yml
  format: yaml
  label: FRED Categories API
  slug: fred-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-categories-api-openapi.yml
- filename: fred-observations-api-openapi.yml
  format: yaml
  label: FRED Observations API
  slug: fred-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-observations-api-openapi.yml
- filename: fred-regional-data-api-openapi.yml
  format: yaml
  label: FRED Regional Data API
  slug: fred-regional-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-regional-data-api-openapi.yml
- filename: fred-releases-api-openapi.yml
  format: yaml
  label: FRED Releases API
  slug: fred-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-releases-api-openapi.yml
- filename: fred-series-api-openapi.yml
  format: yaml
  label: FRED Series API
  slug: fred-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-series-api-openapi.yml
- filename: fred-series-data-api-openapi.yml
  format: yaml
  label: FRED Series Data API
  slug: fred-series-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-series-data-api-openapi.yml
- filename: fred-series-group-api-openapi.yml
  format: yaml
  label: FRED Series Group API
  slug: fred-series-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-series-group-api-openapi.yml
- filename: fred-shapes-api-openapi.yml
  format: yaml
  label: FRED Shapes API
  slug: fred-shapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-shapes-api-openapi.yml
- filename: fred-sources-api-openapi.yml
  format: yaml
  label: FRED Sources API
  slug: fred-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-sources-api-openapi.yml
- filename: fred-tags-api-openapi.yml
  format: yaml
  label: FRED Tags API
  slug: fred-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fred/openapi/fred-tags-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use scripts, spiders, scrapers, bots, or any manual or automatic technology, tool, software, process, or device to access or collect information from the FRED® Services in any manner that is excessive, disruptive, or adversely impacts the stability, performance, or availability of the FRED® Services.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://fred.stlouisfed.org
  train_ai:
    stance: prohibited
    text: Use the FRED® Services or FRED® Content in connection with the development or training of any software program or system or machine learning
  train_genai:
    stance: prohibited
    text: including, but not limited to, large language models, deep learning, generative artificial intelligence
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: FRED
provenance_date: '2026-11-09'
provider_name: FRED
provider_slug: fred
slug: fred-ai-preferences
source_date: '2026-11-09'
source_filename: fred-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fred.stlouisfed.org/legal/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FRED\naid: fred\nurl: https://fred.stlouisfed.org/legal/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Use the FRED® Services or FRED® Content in connection with the development or training of any software program\n    or system or machine learning\ntrain_genai:\n  stance: prohibited\n  text: including, but not limited to, large language models, deep learning, generative artificial intelligence\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use scripts, spiders, scrapers,\
  \ bots, or any manual or automatic technology, tool, software, process, or\n    device to access or collect information from the FRED® Services in any manner that is excessive, disruptive,\n    or adversely impacts the stability, performance, or availability of the FRED® Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fred.stlouisfed.org\n"
source_yaml_url: https://artifacts.apis.io/fred/ai-preferences/fred-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from FRED's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Government
- Economic Data
- Federal Reserve
- Time Series
- Open Data
- Public APIs
- Government Data
---
