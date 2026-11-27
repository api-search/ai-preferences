---
api_specs:
- filename: usestring-ai-browser-api-openapi.yml
  format: yaml
  label: usestring-ai Browser API
  slug: usestring-ai-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-browser-api-openapi.yml
- filename: usestring-ai-builds-api-openapi.yml
  format: yaml
  label: usestring-ai Builds API
  slug: usestring-ai-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-builds-api-openapi.yml
- filename: usestring-ai-contexts-api-openapi.yml
  format: yaml
  label: usestring-ai Contexts API
  slug: usestring-ai-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-contexts-api-openapi.yml
- filename: usestring-ai-documentation-api-openapi.yml
  format: yaml
  label: usestring-ai Documentation API
  slug: usestring-ai-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-documentation-api-openapi.yml
- filename: usestring-ai-feeds-api-openapi.yml
  format: yaml
  label: usestring-ai Feeds API
  slug: usestring-ai-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-feeds-api-openapi.yml
- filename: usestring-ai-fetch-api-openapi.yml
  format: yaml
  label: usestring-ai Fetch API
  slug: usestring-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-fetch-api-openapi.yml
- filename: usestring-ai-search-api-openapi.yml
  format: yaml
  label: usestring-ai Search API
  slug: usestring-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-search-api-openapi.yml
- filename: usestring-ai-sessions-api-openapi.yml
  format: yaml
  label: usestring-ai Sessions API
  slug: usestring-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-sessions-api-openapi.yml
- filename: usestring-ai-sitemap-api-openapi.yml
  format: yaml
  label: usestring-ai Sitemap API
  slug: usestring-ai-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestring-ai/openapi/usestring-ai-sitemap-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: use the Services for credential stuffing, brute-force login attempts, or unauthorized automated account creation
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
    llms_txt_url: https://usestring.ai/llms.txt
    x-probed: https://usestring.ai
  train_ai:
    stance: prohibited
    text: We do not use the request URLs you direct or the content returned to you to train machine-learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: String
provenance_date: '2026-11-10'
provider_name: String
provider_slug: usestring-ai
slug: usestring-ai-ai-preferences
source_date: '2026-11-10'
source_filename: usestring-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usestring.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: String\naid: usestring-ai\nurl: https://usestring.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use the request URLs you direct or the content returned to you to train machine-learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use the Services for credential stuffing, brute-force login attempts, or unauthorized automated account\n    creation\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://usestring.ai/llms.txt\n  x-probed: https://usestring.ai\n"
source_yaml_url: https://artifacts.apis.io/usestring-ai/ai-preferences/usestring-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
summary_line: 2 quoted statements, read from String's own page on 2026-11-10.
synthetic: false
tags:
- Web Scraping
- Data Extraction
- Markdown
- JSON
---
