---
api_specs:
- filename: vettly-moderation-api-openapi.yml
  format: yaml
  label: Vettly Moderation API
  slug: vettly-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vettly/openapi/vettly-moderation-api-openapi.yml
- filename: vettly-system-api-openapi.yml
  format: yaml
  label: Vettly System API
  slug: vettly-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vettly/openapi/vettly-system-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or harvest data from the Services using automated means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Share Customer Data with third-party AI providers as necessary for moderation
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://vettly.dev/llms.txt
    x-probed: https://vettly.dev
  train_ai:
    stance: conditional
    text: Use the Services to develop, train, or improve competing products or services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vettly
provenance_date: '2026-11-10'
provider_name: Vettly
provider_slug: vettly
slug: vettly-ai-preferences
source_date: '2026-11-10'
source_filename: vettly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vettly.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vettly\naid: vettly\nurl: https://vettly.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Services to develop, train, or improve competing products or services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Share Customer Data with third-party AI providers as necessary for moderation\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or harvest data from the Services using automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://vettly.dev/llms.txt\n  x-probed: https://vettly.dev\n"
source_yaml_url: https://artifacts.apis.io/vettly/ai-preferences/vettly-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Vettly's own page on 2026-11-10.
synthetic: false
tags:
- Content Moderation
- Trust and Safety
- Security
- Text Analysis
- Image Moderation
- video-moderation
- UGC
- Compliance
- agent-guardrails
- MCP
---
