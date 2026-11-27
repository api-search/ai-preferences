---
api_specs:
- filename: posteahora-accounts-api-openapi.yml
  format: yaml
  label: PosteAhora Accounts API
  slug: posteahora-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteahora/openapi/posteahora-accounts-api-openapi.yml
- filename: posteahora-analytics-api-openapi.yml
  format: yaml
  label: PosteAhora Analytics API
  slug: posteahora-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteahora/openapi/posteahora-analytics-api-openapi.yml
- filename: posteahora-ideas-api-openapi.yml
  format: yaml
  label: PosteAhora Ideas API
  slug: posteahora-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteahora/openapi/posteahora-ideas-api-openapi.yml
- filename: posteahora-media-api-openapi.yml
  format: yaml
  label: PosteAhora Media API
  slug: posteahora-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteahora/openapi/posteahora-media-api-openapi.yml
- filename: posteahora-posts-api-openapi.yml
  format: yaml
  label: PosteAhora Posts API
  slug: posteahora-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteahora/openapi/posteahora-posts-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems (bots, scrapers) to access the Service without our written permission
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
    llms_txt_url: https://posteahora.com/llms.txt
    x-probed: https://posteahora.com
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
name: PosteAhora
provenance_date: '2026-11-10'
provider_name: PosteAhora
provider_slug: posteahora
slug: posteahora-ai-preferences
source_date: '2026-11-10'
source_filename: posteahora-ai-preferences.yml
source_heading: AI Preferences
source_page: https://posteahora.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PosteAhora\naid: posteahora\nurl: https://posteahora.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems (bots, scrapers) to access the Service without our written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://posteahora.com/llms.txt\n  x-probed: https://posteahora.com\n"
source_yaml_url: https://artifacts.apis.io/posteahora/ai-preferences/posteahora-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PosteAhora's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Media
- AI Automation
- Marketing
- Software-as-a-Service
---
