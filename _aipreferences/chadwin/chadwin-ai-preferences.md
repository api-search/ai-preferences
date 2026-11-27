---
api_specs:
- filename: chadwin-companies-api-openapi.yml
  format: yaml
  label: Chadwin Companies API
  slug: chadwin-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-companies-api-openapi.yml
- filename: chadwin-company-kpis-api-openapi.yml
  format: yaml
  label: Chadwin Company KPIs API
  slug: chadwin-company-kpis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-company-kpis-api-openapi.yml
- filename: chadwin-company-reports-api-openapi.yml
  format: yaml
  label: Chadwin Company reports API
  slug: chadwin-company-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-company-reports-api-openapi.yml
- filename: chadwin-current-reports-api-openapi.yml
  format: yaml
  label: Chadwin Current reports API
  slug: chadwin-current-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-current-reports-api-openapi.yml
- filename: chadwin-insider-activity-api-openapi.yml
  format: yaml
  label: Chadwin Insider activity API
  slug: chadwin-insider-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-insider-activity-api-openapi.yml
- filename: chadwin-institutional-holdings-api-openapi.yml
  format: yaml
  label: Chadwin Institutional holdings API
  slug: chadwin-institutional-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-institutional-holdings-api-openapi.yml
- filename: chadwin-normalized-financial-statements-api-openapi.yml
  format: yaml
  label: Chadwin Normalized financial statements API
  slug: chadwin-normalized-financial-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chadwin/openapi/chadwin-normalized-financial-statements-api-openapi.yml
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
    stance: allowed
    text: A Business plan permits internal business use and use of API results in customer-facing websites, applications, and agents operated as part of your business.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.chadwin.co/llms.txt
    x-probed: https://chadwin.co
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
name: Chadwin
provenance_date: '2026-11-09'
provider_name: Chadwin
provider_slug: chadwin
slug: chadwin-ai-preferences
source_date: '2026-11-09'
source_filename: chadwin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chadwin.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chadwin\naid: chadwin\nurl: https://www.chadwin.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: A Business plan permits internal business use and use of API results in customer-facing websites, applications,\n    and agents operated as part of your business.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.chadwin.co/llms.txt\n  x-probed: https://chadwin.co\n"
source_yaml_url: https://artifacts.apis.io/chadwin/ai-preferences/chadwin-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Chadwin's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Analytics
- Integration
- Enterprise
---
