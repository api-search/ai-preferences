---
api_specs:
- filename: gadget-actions-openapi-generated.yml
  format: yaml
  label: Gadget actions API
  slug: actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadget/openapi/_ae-authored/gadget-actions-openapi-generated.yml
- filename: gadget-core-openapi-generated.yml
  format: yaml
  label: Gadget core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadget/openapi/_ae-authored/gadget-core-openapi-generated.yml
- filename: gadget-http-routes-openapi-generated.yml
  format: yaml
  label: Gadget http routes API
  slug: http-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadget/openapi/_ae-authored/gadget-http-routes-openapi-generated.yml
- filename: gadget-plugins-openapi-generated.yml
  format: yaml
  label: Gadget plugins API
  slug: plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadget/openapi/_ae-authored/gadget-plugins-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Services for any purpose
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
    llms_txt_url: https://app.gadget.dev/llms.txt
    x-probed: https://gadget.dev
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
name: Gadget
provenance_date: '2026-11-09'
provider_name: Gadget
provider_slug: gadget
slug: gadget-ai-preferences
source_date: '2026-11-09'
source_filename: gadget-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gadget.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gadget\naid: gadget\nurl: https://gadget.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Services for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://app.gadget.dev/llms.txt\n  x-probed:\
  \ https://gadget.dev\n"
source_yaml_url: https://artifacts.apis.io/gadget/ai-preferences/gadget-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Gadget's own page on 2026-11-09.
synthetic: false
tags:
- Platform
- Software-as-a-Service
- Development
- Full-Stack
---
