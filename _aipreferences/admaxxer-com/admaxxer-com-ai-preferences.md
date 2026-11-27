---
api_specs:
- filename: admaxxer-com-openapi-generated.yml
  format: yaml
  label: Admaxxer API
  slug: admaxxer-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/admaxxer-com/openapi/_ae-authored/admaxxer-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Connect any AI agent over MCP to read your analytics and run confirmation-gated ad ops — nothing moves without your sign-off.
  agent_onboarding:
    stance: conditional
    text: Connect your own AI agent over MCP — with a token you generate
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
    llms_txt_url: https://admaxxer.com/llms.txt
    x-probed: https://admaxxer.com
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
name: Admaxxer
provenance_date: '2026-11-09'
provider_name: Admaxxer
provider_slug: admaxxer-com
slug: admaxxer-com-ai-preferences
source_date: '2026-11-09'
source_filename: admaxxer-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://admaxxer.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Admaxxer\naid: admaxxer-com\nurl: https://admaxxer.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Connect your own AI agent over MCP — with a token you generate\nagent_actions:\n  stance: conditional\n  text: Connect any AI agent over MCP to read your analytics and run confirmation-gated ad ops — nothing moves without\n    your sign-off.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://admaxxer.com/llms.txt\n  x-probed: https://admaxxer.com\n"
source_yaml_url: https://artifacts.apis.io/admaxxer-com/ai-preferences/admaxxer-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Admaxxer's own page on 2026-11-09.
synthetic: false
tags:
- Analytics
- Attribution
- Artificial Intelligence
- Server-side-tracking
- Ad-ops
- Direct to Consumer
---
