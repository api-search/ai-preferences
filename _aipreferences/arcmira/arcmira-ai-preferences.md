---
api_specs:
- filename: arcmira-channels-api-openapi.yml
  format: yaml
  label: Arcmira Channels API
  slug: arcmira-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-channels-api-openapi.yml
- filename: arcmira-entities-api-openapi.yml
  format: yaml
  label: Arcmira Entities API
  slug: arcmira-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-entities-api-openapi.yml
- filename: arcmira-feedback-api-openapi.yml
  format: yaml
  label: Arcmira Feedback API
  slug: arcmira-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-feedback-api-openapi.yml
- filename: arcmira-mentions-api-openapi.yml
  format: yaml
  label: Arcmira Mentions API
  slug: arcmira-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-mentions-api-openapi.yml
- filename: arcmira-meta-api-openapi.yml
  format: yaml
  label: Arcmira Meta API
  slug: arcmira-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-meta-api-openapi.yml
- filename: arcmira-monitors-api-openapi.yml
  format: yaml
  label: Arcmira Monitors API
  slug: arcmira-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-monitors-api-openapi.yml
- filename: arcmira-recommendations-api-openapi.yml
  format: yaml
  label: Arcmira Recommendations API
  slug: arcmira-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-recommendations-api-openapi.yml
- filename: arcmira-search-api-openapi.yml
  format: yaml
  label: Arcmira Search API
  slug: arcmira-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-search-api-openapi.yml
- filename: arcmira-trackers-api-openapi.yml
  format: yaml
  label: Arcmira Trackers API
  slug: arcmira-trackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-trackers-api-openapi.yml
- filename: arcmira-transcriptions-api-openapi.yml
  format: yaml
  label: Arcmira Transcriptions API
  slug: arcmira-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-transcriptions-api-openapi.yml
- filename: arcmira-transcripts-api-openapi.yml
  format: yaml
  label: Arcmira Transcripts API
  slug: arcmira-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-transcripts-api-openapi.yml
- filename: arcmira-channels-api-openapi.yml
  format: yaml
  label: Arcmira Channels API
  slug: arcmira-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcmira/openapi/arcmira-channels-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated means to access the Services except through interfaces we provide and permit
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
    content_signals: true
    llms_txt_url: https://arcmira.com/llms.txt
    x-probed: https://arcmira.com
  train_ai:
    stance: conditional
    text: to train machine learning models on Services data or Output without our prior written consent
  train_genai:
    stance: conditional
    text: use Arcmira Data to train, fine-tune, test, benchmark, or evaluate any artificial intelligence or machine learning model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Arcmira
provenance_date: '2026-11-09'
provider_name: Arcmira
provider_slug: arcmira
slug: arcmira-ai-preferences
source_date: '2026-11-09'
source_filename: arcmira-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arcmira.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arcmira\naid: arcmira\nurl: https://arcmira.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to train machine learning models on Services data or Output without our prior written consent\ntrain_genai:\n  stance: conditional\n  text: use Arcmira Data to train, fine-tune, test, benchmark, or evaluate any artificial intelligence or machine\n    learning model\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated means to access the Services except through interfaces we provide\
  \ and permit\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://arcmira.com/llms.txt\n  x-probed: https://arcmira.com\n"
source_yaml_url: https://artifacts.apis.io/arcmira/ai-preferences/arcmira-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Arcmira's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Search
- YouTube
- Transcripts
- SDK
---
