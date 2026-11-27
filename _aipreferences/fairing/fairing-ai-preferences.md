---
api_specs:
- filename: fairing-questions-api-openapi.yml
  format: yaml
  label: Fairing Questions API
  slug: fairing-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairing/openapi/fairing-questions-api-openapi.yml
- filename: fairing-responses-api-openapi.yml
  format: yaml
  label: Fairing Responses API
  slug: fairing-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairing/openapi/fairing-responses-api-openapi.yml
- filename: fairing-sources-api-openapi.yml
  format: yaml
  label: Fairing Sources API
  slug: fairing-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairing/openapi/fairing-sources-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, bot, spider, crawler, scraper, site search/retrieval application, proxy or other manual or automatic device, method or process to access, retrieve, index, “data mine,” or in any way reproduce or circumvent the navigational structure or presentation of the Services or its contents.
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
    llms_txt_url: https://fairing.co/llms.txt
    x-probed: https://fairing.co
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
name: Fairing
provenance_date: '2026-11-09'
provider_name: Fairing
provider_slug: fairing
slug: fairing-ai-preferences
source_date: '2026-11-09'
source_filename: fairing-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fairing.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fairing\naid: fairing\nurl: https://fairing.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, bot, spider, crawler, scraper, site search/retrieval application, proxy or other manual or\n    automatic device, method or process to access, retrieve, index, “data mine,” or in any way reproduce or circumvent\n    the navigational structure or presentation of the\
  \ Services or its contents.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://fairing.co/llms.txt\n  x-probed: https://fairing.co\n"
source_yaml_url: https://artifacts.apis.io/fairing/ai-preferences/fairing-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Fairing's own page on 2026-11-09.
synthetic: false
tags:
- Post-Purchase
- Surveys
- Marketing
- Attribution
- E-Commerce
---
