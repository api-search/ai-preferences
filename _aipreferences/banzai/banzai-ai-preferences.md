---
api_specs:
- filename: banzai-events-api-openapi.yml
  format: yaml
  label: Banzai Events API
  slug: banzai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banzai/openapi/banzai-events-api-openapi.yml
- filename: banzai-intro-api-openapi.yml
  format: yaml
  label: Banzai Intro API
  slug: banzai-intro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banzai/openapi/banzai-intro-api-openapi.yml
- filename: banzai-reports-api-openapi.yml
  format: yaml
  label: Banzai Reports API
  slug: banzai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banzai/openapi/banzai-reports-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or create accounts for the Services by any means other than our publicly supported interfaces (for example, “scraping” or creating accounts in bulk);
  agent_onboarding:
    stance: prohibited
    text: access, search, or create accounts for the Services by any means other than our publicly supported interfaces (for example, “scraping” or creating accounts in bulk);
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
    llms_txt_url: null
    x-probed: https://www.banzai.io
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
name: Banzai
provenance_date: '2026-11-09'
provider_name: Banzai
provider_slug: banzai
slug: banzai-ai-preferences
source_date: '2026-11-09'
source_filename: banzai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.banzai.io/legal/acceptable-use-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Banzai\naid: banzai\nurl: https://www.banzai.io/legal/acceptable-use-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: access, search, or create accounts for the Services by any means other than our publicly supported interfaces\n    (for example, “scraping” or creating accounts in bulk);\nagent_actions:\n  stance: prohibited\n  text: access, search, or create accounts for the Services by any means other than our publicly supported interfaces\n\
  \    (for example, “scraping” or creating accounts in bulk);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.banzai.io\n"
source_yaml_url: https://artifacts.apis.io/banzai/ai-preferences/banzai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Banzai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketing
- Marketing Technology
- Event Management
- Webinars
- Video
- Engagement Marketing
- Demand Generation
- Software-as-a-Service
---
