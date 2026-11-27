---
api_specs:
- filename: salesjobs-now-jobs-api-openapi.yml
  format: yaml
  label: SalesJobs.Now Jobs API
  slug: salesjobs-now-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesjobs-now/openapi/salesjobs-now-jobs-api-openapi.yml
- filename: salesjobs-now-pay-csv-api-openapi.yml
  format: yaml
  label: SalesJobs.Now Pay.csv API
  slug: salesjobs-now-pay-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesjobs-now/openapi/salesjobs-now-pay-csv-api-openapi.yml
- filename: salesjobs-now-pay-json-api-openapi.yml
  format: yaml
  label: SalesJobs.Now Pay.json API
  slug: salesjobs-now-pay-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesjobs-now/openapi/salesjobs-now-pay-json-api-openapi.yml
- filename: salesjobs-now-roles-json-api-openapi.yml
  format: yaml
  label: SalesJobs.Now Roles.json API
  slug: salesjobs-now-roles-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesjobs-now/openapi/salesjobs-now-roles-json-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: harvest openings, pay data or user information with bots, scrapers or crawlers beyond what we expressly offer (our public jobs API and feeds) or the law permits
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: or an AI model read your CV
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://salesjobs.now/llms.txt
    x-probed: https://salesjobs.now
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
name: SalesJobs.Now
provenance_date: '2026-11-10'
provider_name: SalesJobs.Now
provider_slug: salesjobs-now
slug: salesjobs-now-ai-preferences
source_date: '2026-11-10'
source_filename: salesjobs-now-ai-preferences.yml
source_heading: AI Preferences
source_page: https://salesjobs.now/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SalesJobs.Now\naid: salesjobs-now\nurl: https://salesjobs.now/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: or an AI model read your CV\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: harvest openings, pay data or user information with bots, scrapers or crawlers beyond what we expressly\n    offer (our public jobs API and feeds) or the law permits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://salesjobs.now/llms.txt\n  x-probed: https://salesjobs.now\n"
source_yaml_url: https://artifacts.apis.io/salesjobs-now/ai-preferences/salesjobs-now-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from SalesJobs.Now's own page on 2026-11-10.
synthetic: false
tags:
- Sales
- Job
- Recruiting
- Data
---
