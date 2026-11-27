---
api_specs:
- filename: compabase-companies-api-openapi.yml
  format: yaml
  label: Compabase Companies API
  slug: compabase-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-companies-api-openapi.yml
- filename: compabase-health-api-openapi.yml
  format: yaml
  label: Compabase Health API
  slug: compabase-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-health-api-openapi.yml
- filename: compabase-persons-api-openapi.yml
  format: yaml
  label: Compabase Persons API
  slug: compabase-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-persons-api-openapi.yml
- filename: compabase-usage-api-openapi.yml
  format: yaml
  label: Compabase Usage API
  slug: compabase-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-usage-api-openapi.yml
- filename: compabase-watchlist-api-openapi.yml
  format: yaml
  label: Compabase Watchlist API
  slug: compabase-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-watchlist-api-openapi.yml
- filename: compabase-financials-api-openapi.yml
  format: yaml
  label: Compabase Financials API
  slug: compabase-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-financials-api-openapi.yml
- filename: compabase-news-api-openapi.yml
  format: yaml
  label: Compabase News API
  slug: compabase-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-news-api-openapi.yml
- filename: compabase-registers-api-openapi.yml
  format: yaml
  label: Compabase Registers API
  slug: compabase-registers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-registers-api-openapi.yml
- filename: compabase-tenders-api-openapi.yml
  format: yaml
  label: Compabase Tenders API
  slug: compabase-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compabase/openapi/compabase-tenders-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use bots, scripts, or automated tools to access or extract data from the Platform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform provides an artificial intelligence (AI) assistant that answers questions about the economic data available in the service.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://compabase.com/llms.txt
    x-probed: https://compabase.com
  train_ai:
    stance: prohibited
    text: the Provider does not train, fine-tune, or build its own AI models based on User data, query content, or Platform data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Compabase
provenance_date: '2026-11-09'
provider_name: Compabase
provider_slug: compabase
slug: compabase-ai-preferences
source_date: '2026-11-09'
source_filename: compabase-ai-preferences.yml
source_heading: AI Preferences
source_page: https://compabase.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Compabase\naid: compabase\nurl: https://compabase.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: the Provider does not train, fine-tune, or build its own AI models based on User data, query content, or\n    Platform data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Platform provides an artificial intelligence (AI) assistant that answers questions about the economic\n    data available in the service.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use bots, scripts, or automated tools\
  \ to access or extract data from the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://compabase.com/llms.txt\n  x-probed: https://compabase.com\n"
source_yaml_url: https://artifacts.apis.io/compabase/ai-preferences/compabase-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Compabase's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Polish
- Business
- Finance
- Risk Management
- Artificial Intelligence
---
