---
api_specs:
- filename: bauplan-bauplanlabs-api-openapi.yml
  format: yaml
  label: Bauplan Bauplanlabs API
  slug: bauplan-bauplanlabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bauplan/openapi/bauplan-bauplanlabs-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You will not, and will not permit any third party to: (i) reverse engineer, copy, scrape, decompile, disassemble'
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
    llms_txt_url: https://bauplanlabs.com/llms.txt
    x-probed: https://bauplanlabs.com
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
name: Bauplan
provenance_date: '2026-11-09'
provider_name: Bauplan
provider_slug: bauplan
slug: bauplan-ai-preferences
source_date: '2026-11-09'
source_filename: bauplan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bauplanlabs.com/terms-and-conditions-sandbox
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bauplan\naid: bauplan\nurl: https://bauplanlabs.com/terms-and-conditions-sandbox\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You will not, and will not permit any third party to: (i) reverse engineer, copy, scrape, decompile, disassemble'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bauplanlabs.com/llms.txt\n\
  \  x-probed: https://bauplanlabs.com\n"
source_yaml_url: https://artifacts.apis.io/bauplan/ai-preferences/bauplan-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bauplan's own page on 2026-11-09.
synthetic: false
tags:
- Data Engineering
- AI Agents
- Serverless Platform
- Data Pipeline
- Data Integration
- Isolation and Rollback
---
