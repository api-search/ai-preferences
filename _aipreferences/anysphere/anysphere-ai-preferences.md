---
api_specs:
- filename: anysphere-agents-api-openapi.yml
  format: yaml
  label: Anysphere Agents API
  slug: anysphere-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anysphere/openapi/anysphere-agents-api-openapi.yml
- filename: anysphere-me-api-openapi.yml
  format: yaml
  label: Anysphere Me API
  slug: anysphere-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anysphere/openapi/anysphere-me-api-openapi.yml
- filename: anysphere-models-api-openapi.yml
  format: yaml
  label: Anysphere Models API
  slug: anysphere-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anysphere/openapi/anysphere-models-api-openapi.yml
- filename: anysphere-repositories-api-openapi.yml
  format: yaml
  label: Anysphere Repositories API
  slug: anysphere-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anysphere/openapi/anysphere-repositories-api-openapi.yml
- filename: anysphere-sub-tokens-api-openapi.yml
  format: yaml
  label: Anysphere Sub Tokens API
  slug: anysphere-sub-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anysphere/openapi/anysphere-sub-tokens-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (viii) harvest, scrape, or extract data from the Service;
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
    x-probed: https://anysphere.inc
  train_ai:
    stance: conditional
    text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.
  train_genai:
    stance: conditional
    text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anysphere
provenance_date: '2026-11-09'
provider_name: Anysphere
provider_slug: anysphere
slug: anysphere-ai-preferences
source_date: '2026-11-09'
source_filename: anysphere-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cursor.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anysphere\naid: anysphere\nurl: https://cursor.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE\n    EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.\ntrain_genai:\n  stance: conditional\n  text: ANYSPHERE WILL NOT USE CONTENT TO TRAIN, OR ALLOW ANY THIRD PARTY TO TRAIN, ANY AI MODELS, UNLESS YOU’VE\n    EXPLICITLY AGREED TO THE USE OF CONTENT FOR TRAINING.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: (viii) harvest, scrape, or extract data from the Service;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://anysphere.inc\n"
source_yaml_url: https://artifacts.apis.io/anysphere/ai-preferences/anysphere-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Anysphere's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- Artificial Intelligence
- Code Editor
- Coding Agents
- Cloud Agents
- Developer Productivity
- IDE
---
