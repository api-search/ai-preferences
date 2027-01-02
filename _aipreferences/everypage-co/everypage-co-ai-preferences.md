---
api_specs:
- filename: everypage-co-account-api-openapi.yml
  format: yaml
  label: EveryPage Account API
  slug: everypage-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everypage-co/openapi/everypage-co-account-api-openapi.yml
- filename: everypage-co-embedding-api-openapi.yml
  format: yaml
  label: EveryPage Embedding API
  slug: everypage-co-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everypage-co/openapi/everypage-co-embedding-api-openapi.yml
- filename: everypage-co-events-api-openapi.yml
  format: yaml
  label: EveryPage Events API
  slug: everypage-co-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everypage-co/openapi/everypage-co-events-api-openapi.yml
- filename: everypage-co-files-api-openapi.yml
  format: yaml
  label: EveryPage Files API
  slug: everypage-co-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everypage-co/openapi/everypage-co-files-api-openapi.yml
- filename: everypage-co-oauth-api-openapi.yml
  format: yaml
  label: EveryPage OAuth API
  slug: everypage-co-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everypage-co/openapi/everypage-co-oauth-api-openapi.yml
- filename: everypage-co-variants-api-openapi.yml
  format: yaml
  label: EveryPage Variants API
  slug: everypage-co-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everypage-co/openapi/everypage-co-variants-api-openapi.yml
- filename: everypage-co-webhooks-api-openapi.yml
  format: yaml
  label: EveryPage Webhooks API
  slug: everypage-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everypage-co/openapi/everypage-co-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Do not copy, resell, reverse engineer or scrape it beyond what the law allows or our API permits.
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
    llms_txt_url: https://everypage.co/llms.txt
    x-probed: https://everypage.co
  train_ai:
    stance: prohibited
    text: we do not use it to train models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: EveryPage
provenance_date: '2026-11-09'
provider_name: EveryPage
provider_slug: everypage-co
slug: everypage-co-ai-preferences
source_date: '2026-11-09'
source_filename: everypage-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://everypage.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EveryPage\naid: everypage-co\nurl: https://everypage.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not use it to train models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Do not copy, resell, reverse engineer or scrape it beyond what the law allows or our API permits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://everypage.co/llms.txt\n\
  \  x-probed: https://everypage.co\n"
source_yaml_url: https://artifacts.apis.io/everypage-co/ai-preferences/everypage-co-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from EveryPage's own page on 2026-11-09.
synthetic: false
tags:
- PDF
- Document Sharing
- Reader Analytics
- Privacy
- Software-as-a-Service
---
